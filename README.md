An API gateway built with NestJS, Redis, and Envoy. Envoy spreads requests across 3 servers, checks their health, reroutes traffic away from slow or dead ones, and rejects requests when every server is overwhelmed. Each server rate limits users before letting their requests through, sharing token counts across 3 Redis instances. I built and compared two ways to do the rate limiting: checking Redis on every request, and Databricks's design, which checks in batches.

## The Two Designs

**Per-request** checks Redis on every request. Each user's API key has a token bucket that holds up to 100 tokens and refills 100 tokens per second, and every request uses one. Nothing extra slips through, but every request waits on a trip to Redis. This is the usual way rate limiters are built.

**Batched (Databricks's design)** lets each server count requests on its own, without asking Redis. Every 100 ms, each server reports its count to Redis, which subtracts the tokens used. If a user has gone over, Redis tells the servers to block them until the bucket refills. Requests never wait on Redis, but a user can briefly go over the limit between reports. The block that follows makes up for it, so the average still works out to 100 per second.

API keys are spread across the 3 Redis instances by hash in both designs.

## Results

3 servers behind Envoy, 3 Redis instances, and a simulated 2 ms round trip to Redis, about what servers see between data centers in the same cloud region.

At 1,000 requests per second, across 6 runs:

| Design | Response Time p99 |
|---|---|
| Batched | 1.0–1.3 ms |
| Per-request | 4.3–8.6 ms |

Both designs handled about 20,000 requests per second before slowing down. The servers ran out first: each one maxed out its CPU core. Redis was barely working. Even with per-request checks, each Redis instance was only about 9% busy, so each could take roughly 80,000 requests per second, and adding another instance is cheap.

So I kept the per-request design. Batching saves a few milliseconds, which users can't notice, and the extra Redis work is cheap to scale. Databricks had different problems: each check made two network trips, on a cloud network where the slowest 1% took 10 to 20 ms, and everything ran on a single Redis.

## To Setup and Run

Requires Node.js, Redis, and Envoy installed on Linux or WSL.

From the project folder, run `npm install && npm run build`. Then `bash start.sh` starts Redis, the 3 servers, and Envoy using the batched design, or `MODE=dumpsterfire bash start.sh` uses the per-request design. `bash stop.sh` shuts everything down.
