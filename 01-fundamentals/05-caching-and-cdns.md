# Caching and CDNs

> A cache keeps a copy of data in a faster or closer place so most requests never reach the slow source. A CDN is a cache spread across many cities, close to users. Caching is the cheapest big performance win in system design, and also a common source of stale data and outages.

## Why it matters

Reading from memory takes about 100 ns; an SSD random read about 100 us; a database query a few milliseconds; a cross-continent round trip 100 ms or more. If 95% of reads hit a cache, the database sees one twentieth of the load and most users get sub-millisecond answers.

The catch is that a cache is a second copy of the data. Every caching decision is a decision about how stale that copy may be, what happens when it is missing, and what happens when many requests miss at once.

Vocabulary:

- **Hit:** the value was in the cache. **Miss:** it was not, so we went to the source.
- **Hit ratio:** hits divided by total lookups. The number that tells you whether a cache is working.
- **TTL (time to live):** how long an entry may be served before it expires.
- **Origin:** the source of truth behind a cache (a database, or for a CDN, your web servers or object storage).

## Where caches live

From closest to the user to closest to the data:

| Layer | Example | Typical contents |
|---|---|---|
| Client | Browser cache, mobile app storage | Static assets, API responses with cache headers |
| CDN edge | Points of presence in many cities | Images, video, scripts, some API responses |
| Reverse proxy | L7 proxy in front of the app | Whole HTTP responses |
| Application in-process | A dictionary or LRU inside each server | Config, hot small objects, short TTL |
| Distributed cache | In-memory key-value cluster | Sessions, query results, computed objects |
| Database | Buffer pool, page cache | Recently used disk pages |

## Caching patterns

### Cache-aside (lazy loading)

The application owns the logic. On a read, check the cache; on a miss, read the database and put the result in the cache. On a write, update the database and then delete the cache entry.

```mermaid
sequenceDiagram
    participant A as App
    participant C as Cache
    participant D as Database
    A->>C: GET user:42
    C-->>A: miss
    A->>D: SELECT the user with id 42
    D-->>A: row
    A->>C: SET user:42 with TTL 600s
    Note over A,D: Later, on a write
    A->>D: UPDATE user 42
    A->>C: DELETE user:42
```

Why delete rather than update the cache on writes? If two writers update the cache concurrently, the cache can end up holding the older value permanently. Deleting means the next reader loads the fresh value. A small race remains (a slow reader can put a stale value back just after the delete), which is why TTLs are still needed as a safety net.

Cache-aside is the default choice: simple, only caches what is actually read, and the system still works (slowly) if the cache is down.

### Read-through

Like cache-aside, but the cache itself (or a library in front of it) loads from the database on a miss. Application code only talks to the cache. Cleaner code, but the cache layer must know how to query your data.

### Write-through

Every write goes to the cache and the database synchronously before the write is acknowledged. Reads after writes are always fresh in the cache. The cost is slower writes and caching data that may never be read.

### Write-back (write-behind)

Writes go to the cache and are acknowledged immediately; the cache flushes them to the database later, often in batches. Very fast writes and fewer database writes (ten updates to one counter become one). The risk: if the cache node dies before flushing, acknowledged writes are lost. Use it for data you can afford to lose or reconstruct, such as view counters, or back the cache with replication and a durable log.

### Write-around

Writes go straight to the database and skip the cache; the cache is populated only on reads. Good when data is written once and rarely read soon after (logs, archives), so it does not push useful entries out of the cache.

| Pattern | Read latency | Write latency | Staleness risk | Data loss risk | Best for |
|---|---|---|---|---|---|
| Cache-aside | Miss pays database read | Database write plus delete | Small window | None | General read-heavy workloads |
| Read-through | Same as cache-aside | Same as cache-aside | Small window | None | Teams wanting simpler app code |
| Write-through | Fast | Slower (two writes) | Low | None | Read-after-write heavy data |
| Write-back | Fast | Fastest | Low in cache, database lags | Yes, on cache failure | Counters, high write rates |
| Write-around | Miss after every write | Database only | Low | None | Write-once, read-rarely data |

## Eviction policies

Memory is finite, so a full cache must pick a victim.

- **LRU (least recently used):** evict the entry not accessed for the longest time. Good general default because recent use predicts future use.
- **LFU (least frequently used):** evict the entry with the fewest accesses. Better when some items are steadily popular; plain LFU needs aging so yesterday's hit does not stay forever.
- **FIFO:** evict the oldest inserted. Simple, usually worse than LRU.
- **TTL-based expiry:** entries expire after a fixed time regardless of space. This is about freshness, not space, and is used together with LRU or LFU.

Popular in-memory stores approximate LRU and LFU by sampling a few keys instead of keeping a perfect ordering, which saves memory and CPU.

### A Python LRU cache with TTL

This runs as-is. `OrderedDict` keeps keys in access order, so both `get` and `put` are O(1).

```python
from __future__ import annotations
import time
from collections import OrderedDict
from typing import Any, Hashable


class LRUCache:
    """Least recently used cache with an optional per-entry TTL. Not thread-safe."""

    def __init__(self, capacity: int, ttl_seconds: float | None = None) -> None:
        self.capacity = capacity
        self.ttl = ttl_seconds
        self._data: OrderedDict[Hashable, tuple[Any, float]] = OrderedDict()

    def get(self, key: Hashable) -> Any | None:
        item = self._data.get(key)
        if item is None:
            return None
        value, expires_at = item
        if expires_at < time.monotonic():          # expired: treat as a miss
            del self._data[key]
            return None
        self._data.move_to_end(key)                # mark as most recently used
        return value

    def put(self, key: Hashable, value: Any) -> None:
        expires_at = time.monotonic() + self.ttl if self.ttl else float("inf")
        self._data[key] = (value, expires_at)
        self._data.move_to_end(key)
        if len(self._data) > self.capacity:
            self._data.popitem(last=False)         # evict least recently used


cache = LRUCache(capacity=2)
cache.put("a", 1)
cache.put("b", 2)
cache.get("a")          # "a" is now most recent
cache.put("c", 3)       # evicts "b"
print(cache.get("b"), cache.get("a"), cache.get("c"))   # None 1 3
```

## Invalidation

Keeping the cache consistent with the source is the hard part. Options, roughly from simplest to most precise:

- **TTL only:** accept staleness up to the TTL. Fine for data where a minute of staleness is harmless.
- **Delete on write:** the code path that writes the database also deletes the key. Easy to forget in one of many write paths.
- **Event-driven:** a change data capture (CDC) stream from the database's replication log triggers invalidations, so no write path can forget. See [queues, streams and async processing](10-queues-streams-and-async-processing.md).
- **Versioned keys:** include a version in the key (`user:42:v7`). Bumping the version makes old entries unreachable; they age out by TTL. Common for CDN assets.

Always set a TTL even when you invalidate explicitly. It bounds the damage of any missed invalidation.

## Thundering herd and cache stampede

A **cache stampede** happens when a popular key expires (or the cache restarts) and hundreds of concurrent requests all miss at once and all query the database for the same value. The database slows down, requests time out, clients retry, and load grows further. A **thundering herd** is the general version: many waiters woken at once for one resource.

Fixes:

- **Request coalescing (single flight):** within one process, the first request for a key does the load and the rest wait for its result. Across servers, use a short-lived lock or lease in the cache so only one server recomputes.
- **Serve stale while refreshing:** keep the old value past its soft expiry and return it while one background task refreshes it.
- **Probabilistic early refresh:** each reader refreshes slightly before expiry with a probability that grows as expiry approaches, so one request usually refreshes early before the herd arrives.
- **Jittered TTL:** if you warm 1 million keys at once with a 1-hour TTL, they all expire in the same second. Add random jitter (for example plus or minus 10%) to spread expirations out.
- **Pre-warm** the cache before shifting traffic to a new cluster or after a deploy.

A sketch of single flight plus jittered TTL. It runs as-is and shows 50 concurrent callers causing one database call:

```python
import random
import threading
import time
from concurrent.futures import Future, ThreadPoolExecutor


class SingleFlight:
    """Collapse concurrent loads of the same key into one call."""

    def __init__(self) -> None:
        self._lock = threading.Lock()
        self._inflight: dict[str, Future] = {}

    def do(self, key: str, loader) -> object:
        with self._lock:
            fut = self._inflight.get(key)
            leader = fut is None
            if leader:
                fut = Future()
                self._inflight[key] = fut
        if not leader:
            return fut.result()                    # wait for the leader's result
        try:
            fut.set_result(loader())
        except Exception as exc:
            fut.set_exception(exc)
        finally:
            with self._lock:
                del self._inflight[key]
        return fut.result()


def jittered_ttl(base_seconds: int, spread: float = 0.1) -> int:
    """Spread expiry times so keys written together do not expire together."""
    return int(base_seconds * random.uniform(1 - spread, 1 + spread))


db_calls = 0


def load_from_db() -> str:
    global db_calls
    db_calls += 1
    time.sleep(0.2)                                # slow query
    return "profile-42"


sf = SingleFlight()
with ThreadPoolExecutor(max_workers=50) as pool:
    results = list(pool.map(lambda _: sf.do("user:42", load_from_db), range(50)))
print(len(results), "callers,", db_calls, "database call")   # 50 callers, 1 database call
print(jittered_ttl(3600))                                  # somewhere in 3240 to 3960
```

Two related failure modes:

- **Cache penetration:** requests for keys that do not exist (often from bots) always miss and always hit the database. Cache the "not found" result with a short TTL, or check a Bloom filter of existing keys first. See [data structures for scale](14-data-structures-for-scale.md).
- **Cache avalanche:** a large part of the cache disappears at once (mass expiry or a cache cluster outage). Jitter, replication of the cache tier, and rate limiting or circuit breakers in front of the database limit the blast radius.

## Hot keys

A **hot key** is one key read so often that the single cache node holding it saturates (a celebrity profile, a flash-sale product). Sharding does not help because one key lives on one shard.

- **Local L1 cache:** keep the hot value in each app server's memory for a few seconds. Thousands of reads per server become one read per server per few seconds.
- **Key replication:** store copies under `product:99#0` to `product:99#7` on different nodes and read a random copy. Writes must update all copies.
- **Read replicas** of the cache shard holding the key.
- **Detect it:** track per-key request rates (sampled) so you know which keys are hot before they cause an outage.

## CDNs

A **content delivery network (CDN)** is a fleet of caching servers in many **points of presence (PoPs)** around the world. Users connect to a nearby edge, which serves cached content or fetches it from your origin.

```mermaid
flowchart LR
    U1["User in Mumbai"] --> E1["Edge PoP Mumbai"]
    U2["User in Frankfurt"] --> E2["Edge PoP Frankfurt"]
    E1 -->|"miss"| S["Origin shield (regional mid-tier cache)"]
    E2 -->|"miss"| S
    S -->|"miss"| O["Origin: object storage or web servers"]
```

Benefits: lower latency (short round trips, TLS terminated nearby), much less origin load and egress, and absorption of traffic spikes and some denial-of-service attacks. An **origin shield** is a middle cache layer so that a miss in fifty edges becomes one request to the origin, not fifty.

### Pull vs push

| | Pull CDN | Push CDN |
|---|---|---|
| How content arrives | Edge fetches from origin on first request, then caches | You upload content to the CDN ahead of time |
| First request | Slow (origin fetch) | Fast |
| Effort | Low, just point DNS at the CDN | You manage uploads and deletions |
| Best for | Websites, APIs, long-tail content | Large files, known releases (game patches, video libraries) |

Most web traffic uses pull CDNs.

### Cache keys

The **cache key** decides which requests share a cached object. By default it is roughly the scheme, host, path and query string. Get it wrong and you either serve one user's content to another or get a terrible hit ratio.

- Normalize or drop query parameters that do not change the response (tracking parameters).
- The `Vary` response header adds request headers to the key. `Vary: Accept-Encoding` is fine (a few variants); `Vary: User-Agent` or `Vary: Cookie` fragments the cache into near-uselessness.
- Never cache personalized responses in a shared cache unless the key includes the user identity.

### HTTP caching headers

| Header | Meaning |
|---|---|
| `Cache-Control: max-age=600` | Fresh for 600 s in browsers and shared caches |
| `Cache-Control: s-maxage=600` | Overrides `max-age` for shared caches (CDN, proxies) only |
| `Cache-Control: public` / `private` | Shared caches may / may not store it |
| `Cache-Control: no-cache` | May store, but must revalidate with origin before each use |
| `Cache-Control: no-store` | Do not store anywhere (sensitive data) |
| `Cache-Control: immutable` | Content at this URL never changes, skip revalidation |
| `stale-while-revalidate=60` | May serve stale for 60 s while refreshing in the background |
| `ETag` and `If-None-Match` | Validator; origin replies `304 Not Modified` with no body if unchanged |

A battle-tested pattern for web assets: put a content hash in the file name (`app.3f9a1c.js`), serve it with `max-age=31536000, immutable`, and serve the HTML that references it with `no-cache`. Deploys change the file names, so there is nothing to purge.

When you must remove content early, CDNs offer **purge** by URL or by tag. Purges take time to propagate across PoPs, so design for versioned URLs first and use purge as the exception.

## Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Longer TTL | Higher hit ratio, less origin load | Staler data |
| Cache-aside | Simple, resilient to cache failure | First read after a write is a miss |
| Write-back | Fast writes, write coalescing | Possible data loss |
| In-process cache | Fastest, no network hop | Inconsistent across servers, uses app memory |
| Distributed cache | Shared, large | Network hop, another system to run |
| CDN for API responses | Huge offload | Invalidation complexity, risk of leaking private data |

## Common mistakes

- Caching without a TTL, so a missed invalidation means stale data forever.
- Updating the cache on write instead of deleting, creating races between writers.
- Treating the cache as the source of truth; it can be flushed at any moment.
- Ignoring stampedes until a popular key expires during peak traffic.
- Setting the same TTL on millions of keys loaded together.
- Putting personalized responses behind a shared cache key.
- Measuring nothing. Without hit ratio, eviction rate and latency metrics, you cannot tell whether the cache helps.

## Interview angle

Introduce caching right after estimation shows a read-heavy workload: "Reads outnumber writes 25 to 1, so I will put a cache-aside layer in front of the database and serve media from a CDN."

Likely follow-ups:

- **"How do you keep cache and database consistent?"** Delete on write plus a TTL as a safety net; for stronger guarantees, invalidate from the database's change stream. Accept a small staleness window or do not cache that data.
- **"What happens when the cache goes down?"** Cache-aside falls back to the database, which may not survive full load. Protect it with rate limiting, circuit breakers, and a replicated cache tier.
- **"A key gets a million reads per second. What now?"** Local in-process caching with a short TTL, key replication across nodes, and the CDN if the content is public.
- **"How do you prevent a stampede?"** Single flight or a lock per key, serve stale while revalidating, early probabilistic refresh, and jittered TTLs.
- **"Pull or push CDN?"** Pull for most websites; push for large, known content released on a schedule.

## Related notes

- [Back-of-the-envelope estimation](02-back-of-the-envelope-estimation.md)
- [Networking, APIs and protocols](03-networking-apis-and-protocols.md)
- [Databases and indexes](06-databases-and-indexes.md)
- [Data structures for scale](14-data-structures-for-scale.md)
- [Cost, latency and caching for LLM systems](../04-llm-systems/09-cost-latency-and-caching.md)
- [News feed](../03-case-studies/04-news-feed.md)
- [URL shortener](../03-case-studies/01-url-shortener.md)
