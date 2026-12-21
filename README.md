An API gateway built with NestJS, Redis, and Envoy. Envoy spreads requests across 3 servers, checks their health, reroutes traffic away from slow or dead ones, and rejects requests when every server is overwhelmed. Each server rate limits users before letting their requests through, sharing token counts across 3 Redis instances. I built and compared two ways to do the rate limiting: checking Redis on every request, and Databricks's design, which checks in batches.

## The Two Designs

**Per-request** checks Redis on every request. Each user's API key has a token bucket that holds up to 100 tokens and refills 100 tokens per second, and every request uses one. Nothing extra slips through, but every request waits on a trip to Redis. This is the usual way rate limiters are built.

**Batched (Databricks's style)** lets each server count requests on its own, without asking Redis. Every 100 ms, each server reports its count to Redis, which subtracts the tokens used. If a user has gone over, which can happen because Redis is visited only periodically, the token bucket goes into debt, and Redis tells the servers to block them until the bucket refills. Essentially, compensating for small bursts with longer cooldowns. So the average still works out to 100 tokens per second.

API keys are spread across the 3 Redis instances by hash in both designs.

## Results

I simulated 2 ms round trip time to Redis, about what servers see between data centers in the same cloud region.

At 1,000 requests per second, across 6 runs:

| Design | Response Time p99 |
|---|---|
| Batched | 1.0–1.3 ms |
| Per-request | 4.3–8.6 ms |

Both designs handled about 20,000 requests per second before slowing down. The Node servers ran out first. I had 3 Redis shards, and even with per-request checks, each shard was only about 9% busy, which computes to 80,000 requests per second at max capacity per shard. This checks out with the common 100,000 requests per second Redis metric. It's probably a little bit lower here due to a longer Lua script. Lua is used for atomicity.

I kept the per-request design because batching saves a few milliseconds, which users can't notice, and extra Redis shards aren't an expensive investment, given the big capacity increases.

## To Setup and Run

Requires Node.js, Redis, and Envoy installed on Linux or WSL.

From the project folder, run `npm install && npm run build`. Then `bash start.sh` starts Redis, the 3 servers, and Envoy using the batched design, or `MODE=dumpsterfire bash start.sh` uses the per-request design. `bash stop.sh` shuts everything down.
