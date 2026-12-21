Distributed API rate limiter across 3 servers, built with NestJS and Redis, comparing Databricks's design with the standard design. Envoy sits in front as the load balancer, checking server health, rerouting traffic away from slow or dead servers, and rejecting requests when every server is overwhelmed.

## The Two Designs

**The standard design** checks Redis on every request. Each user's API key has a token bucket that holds up to 100 tokens and refills 100 tokens per second, and every request uses one. Nothing extra slips through, but every request waits on a trip to Redis.

**Databricks's design** lets each server count requests on its own, without asking Redis. Every 100 ms, each server reports its count to Redis, which subtracts the tokens used. If a user has gone over, Redis tells the servers to block them until the bucket refills. Requests never wait on Redis, but a user can briefly go over the limit between reports. The block that follows makes up for it, so the average still works out to 100 per second.

API keys are spread across 3 Redis instances by hash in both designs.

## Results

3 servers behind Envoy, 3 Redis instances, and a simulated 2 ms round trip to Redis, about what servers see between data centers in the same cloud region.

At 1,000 requests per second, across 6 runs:

| Design | Response Time p99 |
|---|---|
| Databricks's (batched) | 1.0–1.3 ms |
| Standard (per-request) | 4.3–8.6 ms |

Both designs handled about 20,000 requests per second before slowing down. The servers ran out first: each one maxed out its CPU core. Redis was barely working. Even in the standard design, each Redis instance was only about 9% busy, so each could take roughly 80,000 requests per second, and adding another instance is cheap.

So I kept the standard design. Batching saves a few milliseconds, which users can't notice, and the extra Redis work is cheap to scale. Databricks had different problems: each check made two network trips, on a cloud network where the slowest 1% took 10 to 20 ms, and everything ran on a single Redis.

## To Setup and Run

Requires Node.js, Redis, and Envoy installed on Linux or WSL.

From the project folder, run `npm install && npm run build`. Then `bash start.sh` starts Redis, the 3 servers, and Envoy using Databricks's design, or `MODE=dumpsterfire bash start.sh` uses the standard design. `bash stop.sh` shuts everything down.
