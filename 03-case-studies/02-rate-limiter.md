# Distributed rate limiter

> A rate limiter caps how many requests a client can make in a period, for example 100 requests per minute per API key, and rejects the rest with HTTP 429. Doing it on one server is a counter in memory; doing it across hundreds of gateway servers means sharing state in a fast store, updating it atomically, and deciding what to do when that store is unavailable.

## Requirements

### Functional

- Limit requests per **client key**: an API key, a user ID, an IP address, or a combination such as "user ID + endpoint".
- Support several rules at once, for example 100/minute per API key on all endpoints and 5/minute per user on `POST /login`.
- Rejected requests get `429 Too Many Requests` with headers that tell the client when to retry.
- Rules can be changed without redeploying the gateways.
- Optional: different limits per pricing tier, and "cost" per request (an expensive search costs 10 units, a cheap read costs 1).

### Non-functional

- **Low added latency**: the check sits in front of every request. Target (estimate) under 1-2 ms p99.
- **Highly available**: the limiter must never be the reason the API is down.
- **Accurate enough**: across the fleet, a client should not exceed its limit by more than a few percent. Perfect accuracy is not worth extra latency.
- **Scales** to around a million checks per second.

## Capacity estimate

All numbers are estimates.

| Quantity | Arithmetic | Result |
|---|---|---|
| Peak API traffic | assumption | 1,000,000 req/s |
| Gateway servers | 1M / ~5,000 req/s per gateway | ~200 |
| Limiter checks | 1 per rule per request, ~1.5 rules on average | ~1.5M checks/s |
| Check latency budget | one same-datacenter round trip ~0.5 ms + script time | ~1 ms |
| Redis throughput per shard | small Lua scripts, conservatively | ~50,000-100,000 ops/s |
| Redis shards needed | 1.5M / ~75,000 | ~20 shards, plus replicas |
| Active client keys | assumption | 10 million |
| Memory, token bucket | 10M keys x ~100 B (two fields + key + overhead) | ~1 GB |
| Memory, sliding window log | 10M keys x 100 entries x ~50 B | ~50 GB |

The last two rows are the reason most production limiters use counters or token buckets, not per-request logs.

## API

Inside the gateway, the limiter is a function call:

```text
check(rule_id, client_key, cost=1) -> Decision(allowed, limit, remaining, reset_after_s, retry_after_s)
```

To clients, it shows up as HTTP headers:

```text
HTTP/1.1 429 Too Many Requests
Retry-After: 12
RateLimit-Limit: 100
RateLimit-Remaining: 0
RateLimit-Reset: 12
Content-Type: application/json

{"error": "rate_limited", "message": "Limit of 100 requests per minute exceeded"}
```

- `Retry-After` is the standard header (seconds, or an HTTP date). Well-behaved clients wait that long.
- The `RateLimit-*` headers come from an IETF draft; many APIs still use `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`. Send them on successful responses too, so clients can slow down before they hit the wall.
- Use 429 for rate limits. Do not use 503, which tells clients and load balancers the server is unhealthy.

## Data model

**Rules** (stored in a config database, pushed to every gateway and cached in memory):

| rule_id | match | key | limit | window or refill | algorithm | on store failure |
|---|---|---|---|---|---|---|
| `api-default` | all `/v1/*` | API key | 100 | 100 tokens/min | token bucket | fail open |
| `login` | `POST /login` | user ID + IP | 5 | 5/min | sliding window | fail closed |
| `search-cost` | `GET /v1/search` | API key | 1,000 units | 1,000/min, cost 10 | token bucket | fail open |

**State** (in Redis):

- Token bucket: a hash at `rl:{rule_id}:{client_key}` with fields `tokens` and `ts` (last refill time). It has a TTL, so idle clients disappear on their own.
- Fixed or sliding window counter: an integer at `rl:{rule_id}:{client_key}:{window_start}` with a TTL of two windows.

## High-level design

```mermaid
flowchart LR
    C["Clients"] --> LB["Load balancer"]
    LB --> G1["API gateway 1"]
    LB --> G2["API gateway N"]
    G1 -->|"check, 1 round trip"| R[("Redis cluster, sharded by key")]
    G2 -->|"check, 1 round trip"| R
    G1 -->|"allowed"| S["Backend services"]
    G2 -->|"allowed"| S
    G1 -.->|"denied: 429"| C
    CFG["Rules service"] -->|"push rule updates"| G1
    CFG -->|"push rule updates"| G2
    G1 -.->|"metrics"| M["Metrics and alerts"]
```

Every gateway runs the same limiter code and shares state through Redis, so a client spreading requests across gateways still sees one limit. Rules are pushed to gateways and held in memory, so a check never needs a config lookup.

## Deep dives

### 1. Choosing an algorithm

| Algorithm | How it works | Memory per key | Bursts | Accuracy |
|---|---|---|---|---|
| Fixed window counter | Count requests in the current minute; reset at the boundary | 1 integer | Up to 2x limit across a boundary | Low at edges |
| Sliding window log | Store a timestamp per request; count those in the last 60 s | 1 entry per request | None | Exact |
| Sliding window counter | Weighted blend of current and previous window counts | 2 integers | Small | Close, assumes even spread |
| Token bucket | Bucket holds up to N tokens, refills at rate r; each request takes one | 2 numbers | Allows bursts up to N | Exact for its model |
| Leaky bucket | Requests queue and drain at a fixed rate | Queue | Smooths bursts into a steady stream | Exact, adds delay |

**The fixed window boundary problem.** With 100/minute, a client sends 100 requests at 00:59 and 100 more at 01:00. Both windows are within limits, but the server took 200 requests in two seconds.

**Sliding window counter** fixes most of this cheaply. If you are 25% into the current minute, the estimate is `current_count + previous_count x 0.75`. It assumes the previous window's requests were evenly spread, which is close enough in practice.

**Token bucket** is the usual default for APIs because it matches what clients want: a steady rate with permission to burst. A bucket of capacity 100 refilling at 100/minute lets a client send 100 requests at once after a quiet period, then about 1.67 per second. It also handles request cost naturally: an expensive call takes 10 tokens.

**Leaky bucket** is a queue rather than a limiter. It fits outbound traffic (calling a partner API that allows exactly 10 calls/s) more than inbound API protection.

### 2. Making the check atomic in Redis

A token bucket check is read-modify-write: read the tokens, compute the refill, subtract, write back. If two gateways do this at the same time for the same client, both can read `tokens = 1`, both allow the request, and both write `0`. Under load this race lets clients exceed their limit.

There are two ways to make it atomic:

- **Use a single atomic command.** For a fixed window, `INCR` is atomic on its own: whichever request makes the count exceed the limit is rejected. Set the TTL in the same pipeline (`INCR` then `EXPIRE ... NX`) so the key cannot live forever.
- **Use a Lua script.** Redis runs a script to completion before running any other command, so the whole read-compute-write happens as one step. This is how you implement token buckets and sliding windows.

The client sketch below embeds the script. It needs a running Redis server and the `redis` package (redis-py), so treat it as a sketch rather than a self-contained program.

```python
# Sketch: requires a Redis server and the redis-py library (pip install redis).
import math
from dataclasses import dataclass

import redis

TOKEN_BUCKET_LUA = """
local capacity = tonumber(ARGV[1])
local rate     = tonumber(ARGV[2])   -- tokens per second
local cost     = tonumber(ARGV[3])

-- Use the Redis server clock, so gateways with skewed clocks agree.
local t   = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

local state  = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(state[1]) or capacity
local ts     = tonumber(state[2]) or now

tokens = math.min(capacity, tokens + math.max(0, now - ts) / 1000 * rate)

local allowed, retry_ms = 0, 0
if tokens >= cost then
  tokens  = tokens - cost
  allowed = 1
else
  retry_ms = math.ceil((cost - tokens) / rate * 1000)
end

redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(capacity / rate * 1000) + 1000)
-- Lua numbers become integers when returned, so send tokens as a string.
return {allowed, tostring(tokens), retry_ms}
"""


@dataclass
class Decision:
    allowed: bool
    limit: int
    remaining: int
    retry_after_s: int


class RedisTokenBucket:
    def __init__(self, client: redis.Redis, fail_open: bool = True):
        self.client = client
        self.script = client.register_script(TOKEN_BUCKET_LUA)  # runs via EVALSHA
        self.fail_open = fail_open

    def check(self, rule_id: str, client_key: str, capacity: int,
              rate_per_s: float, cost: int = 1) -> Decision:
        key = f"rl:{rule_id}:{client_key}"
        try:
            allowed, tokens, retry_ms = self.script(
                keys=[key], args=[capacity, rate_per_s, cost])
        except redis.RedisError:
            # Store unavailable: apply the rule's failure policy (deep dive 4).
            return Decision(self.fail_open, capacity, 0, 0 if self.fail_open else 1)
        return Decision(
            allowed=bool(allowed),
            limit=capacity,
            remaining=int(float(tokens)),
            retry_after_s=math.ceil(int(retry_ms) / 1000),
        )


def rate_limit_headers(d: Decision) -> dict[str, str]:
    headers = {"RateLimit-Limit": str(d.limit), "RateLimit-Remaining": str(d.remaining)}
    if not d.allowed:
        headers["Retry-After"] = str(max(1, d.retry_after_s))
    return headers
```

Points worth calling out in an interview:

- **One round trip.** The script does everything in a single call, so the check costs about one network round trip (~0.5 ms in the same datacenter).
- **Server time.** Reading the clock inside the script avoids disagreement between gateway clocks. Since Redis 5, scripts replicate their effects rather than the script itself, so calling `TIME` is safe for replication.
- **Single key per script.** In Redis Cluster, every key a script touches must live in the same hash slot. A token bucket uses one key, so this is automatic. If a script needs two keys (current and previous window), put the shared part in braces, such as `rl:{login:user42}:w1`, so both hash to the same slot.
- **Keep scripts short.** Redis is single-threaded per shard, so a slow script blocks every other client on that shard.

### 3. Where the limiter lives

| Placement | Description | Pros | Cons |
|---|---|---|---|
| API gateway or edge | Central filter in front of all services | One place to enforce and observe; protects everything behind it | Only sees request metadata, not business context |
| Sidecar proxy | A proxy next to each service instance (service mesh) | Per-service limits without code changes | Many instances to coordinate; still needs a shared store for global limits |
| Library in the service | Code inside the application | Has full context (user tier, cost of the operation) | Every service and language needs it; easy to forget |
| Dedicated limiter service | Gateways call a limiter over gRPC, which owns the store | Language-agnostic, central policy | Extra network hop and a critical dependency |

A common layered answer: coarse per-IP limits at the edge or CDN to absorb floods, per-API-key limits at the gateway, and a few business limits (for example "3 OTP SMS per phone number per hour") inside the service that knows the business rule.

**Choosing the client key** matters as much as the algorithm. API keys and user IDs are the best keys because they identify the real customer. IP addresses are weaker: thousands of users can share one corporate or mobile carrier IP, and an attacker with IPv6 can rotate through billions of addresses in one allocated block (limit by the /64 prefix rather than the full address).

### 4. Failure modes, multi-region, and failing open or closed

**When Redis is slow or down**, every request waits on it. Wrap the call in a tight timeout (a few milliseconds) and a circuit breaker, then apply the rule's policy:

- **Fail open** (allow the request): the API stays up, and you temporarily lose protection. Right for most general API limits, because the limiter exists to protect availability.
- **Fail closed** (reject): protects the backend or a costly resource, at the price of an outage for clients. Right for security limits such as login attempts, OTP sends, or calls that cost real money per request.

A good compromise is to fail open to a **local fallback limit**: each gateway enforces `limit / number_of_gateways` in memory while Redis is unavailable. It is imprecise, but it still stops a single client from flooding you.

**Multi-region.** A global limit enforced by a single Redis in one region adds a cross-region round trip (often 50-150 ms) to every request, which is unacceptable. The options:

| Approach | Latency | Accuracy |
|---|---|---|
| Independent limit per region (split the global limit by expected traffic share) | Local | Clients routed unevenly get a lower effective limit |
| Local counters, synchronised asynchronously every second or so | Local | Can overshoot by roughly regions x sync interval x rate |
| Single global store | Cross-region on every request | Exact |

Most systems pick per-region limits or asynchronously synchronised counters. Overshooting a rate limit by a few percent for a second is rarely a real problem.

**Reducing Redis load.** Clients that are already throttled keep sending requests. Cache "denied until T" in gateway memory, so a rejected client costs no Redis call until T. For very high-volume keys, a gateway can also take a small local allowance from Redis (say 10 tokens at a time) and spend it locally.

## Scaling and failure handling

- **Shard Redis by key.** Client keys spread evenly across hash slots. Add shards as check volume grows.
- **Replicas for failover, not reads.** Reading from replicas would see stale counts. Use replicas so a failed primary is replaced quickly; a failover can lose the last few writes, which means a few extra requests are allowed. That is acceptable.
- **Hot keys.** One huge customer can overload one shard. Give such keys local allowances (above), or split their bucket into several sub-buckets with `limit / k` each.
- **Rule distribution.** Rules are pushed to gateways and versioned. If the rules service is down, gateways keep the last known rules.
- **Observability.** Track allowed and denied counts per rule, Redis latency, and fail-open events. A sudden jump in 429s often means a client bug or a misconfigured rule rather than an attack.

## Trade-offs

| Decision | Option A | Option B | Guidance |
|---|---|---|---|
| Algorithm | Token bucket (bursts allowed, 2 fields) | Sliding window log (exact, heavy memory) | Token bucket or sliding window counter for most APIs |
| State | Shared Redis (accurate, one round trip) | Local memory (zero latency, inaccurate) | Shared, with local fallback |
| On store failure | Fail open (available) | Fail closed (protected) | Per rule: open for general limits, closed for security limits |
| Multi-region | Per-region limits (fast) | Global store (exact, slow) | Per-region or async-synced |
| Placement | Gateway (central) | In service (business context) | Both, for different rules |

## Common mistakes

- Doing `GET` then `SET` from the gateway, which races under concurrency. Use `INCR` or a Lua script.
- Using fixed windows and being surprised by double bursts at window boundaries.
- Forgetting TTLs on limiter keys, so Redis fills with keys for clients seen once.
- Making every request wait on Redis with no timeout, so a Redis hiccup becomes a full API outage.
- Limiting only by IP, which punishes users behind shared IPs and barely slows an attacker.
- Returning 429 without `Retry-After`, so clients retry immediately and make things worse.
- Reading counters from replicas, which lets clients exceed limits during replication lag.

## Interview angle

Clarify first: what is the client key, what are the limits, is it per service or global, and what should happen when the limiter itself fails. Then pick token bucket, place it at the gateway, and spend your time on atomicity and failure handling.

- **Why not keep counters in each gateway's memory?** The load balancer spreads a client across many gateways, so each sees a fraction of the traffic and the effective limit becomes `limit x number_of_gateways`.
- **How do you avoid race conditions?** Make the update atomic in the store: `INCR` for counters or a Lua script for buckets, both executed as one step by Redis.
- **What happens if Redis goes down?** A timeout and circuit breaker trip, and each rule fails open or closed by policy, ideally falling back to a local approximate limit.
- **How would you limit globally across regions?** Usually you do not enforce it exactly: per-region budgets or asynchronously synchronised counters, accepting brief overshoot instead of cross-region latency.
- **How do clients know when to retry?** `429` with `Retry-After`, plus remaining-quota headers on every response so they can slow down early.

## Related notes

- [Networking, APIs and protocols](../01-fundamentals/03-networking-apis-and-protocols.md)
- [Load balancing and scaling](../01-fundamentals/04-load-balancing-and-scaling.md)
- [Sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md)
- [Reliability patterns](../01-fundamentals/11-reliability-patterns.md)
- [Security, authentication and authorization](../01-fundamentals/13-security-authn-and-authz.md)
- [Distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md)
- [URL shortener](01-url-shortener.md)
