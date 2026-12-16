# URL shortener

> A URL shortener maps a short code like `sho.rt/aZ3kQ9x` to a long URL and redirects anyone who visits it. The interesting parts are not the redirect itself but how you generate codes that never collide, how you keep redirects fast under a 100:1 read-to-write ratio, and how you count clicks without slowing anything down.

## Requirements

### Functional

- Create a short URL from a long URL. Optionally accept a custom alias (`sho.rt/summer-sale`) and an expiry time.
- Visiting the short URL redirects to the long URL.
- Owners can disable or delete their links.
- Owners can see click analytics: total clicks, clicks per day, top countries and referrers.

### Non-functional

- **Redirects must be fast and always up.** A broken short link breaks every place it was pasted. Target (estimate) 99.99% availability and under 20 ms p99 server-side latency for redirects.
- **Codes are never reused.** Once `aZ3kQ9x` points somewhere, it must not later point somewhere else, even after expiry. Old links live forever in emails and PDFs.
- **Read heavy.** Assume 100 redirects for every link created.
- **Codes should not be trivially enumerable.** A scraper should not be able to walk `aaaaaa1`, `aaaaaa2`, ... and harvest every private link.
- Analytics can lag by a minute or so. Exact-to-the-click accuracy is nice, not required.

## Capacity estimate

All numbers are estimates for a large public service.

| Quantity | Arithmetic | Result |
|---|---|---|
| New links per month | assumption | 100 million |
| Writes per second (avg) | 100M / (30 x 86,400 s ≈ 2.6M s) | ~40/s |
| Writes per second (peak, 3x) | 40 x 3 | ~120/s |
| Redirects per second (avg) | 40 x 100 | ~4,000/s |
| Redirects per second (peak) | 4,000 x 3 | ~12,000/s |
| Links stored over 5 years | 100M x 12 x 5 | 6 billion |
| Bytes per row | ~200 B long URL + ~100 B metadata + index overhead | ~500 B |
| Total storage over 5 years | 6B x 500 B | ~3 TB |
| Click events per day | 4,000/s x 86,400 | ~350 million |
| Raw analytics per day | 350M x ~100 B | ~35 GB |

How long must the code be? With an alphabet of 62 characters (`0-9`, `a-z`, `A-Z`):

- 6 characters: 62^6 ≈ 56.8 billion codes.
- 7 characters: 62^7 ≈ 3.5 trillion codes.

Six characters would hold 6 billion links, but random or hashed codes collide more often as the space fills (see below). Seven characters keeps the space less than 0.2% full after five years, so collisions stay rare.

Cache sizing: link popularity follows a power law, so a small set of links gets most clicks. Caching the 10 million hottest links at ~500 B each needs about 5 GB, which fits on a single cache node with room to spare.

The takeaway: the write rate is tiny, storage is modest, and the whole design is about serving reads.

## API

```text
POST   /v1/urls                  create a short link (auth: API key)
       body: {"long_url": "...", "custom_alias": "summer-sale", "expires_at": "2027-01-01T00:00:00Z"}
       201:  {"code": "aZ3kQ9x", "short_url": "sho.rt/aZ3kQ9x"}
       409:  custom alias already taken

GET    /{code}                   redirect
       302 Location: <long_url>      (or 301, see deep dive)
       404 if unknown, 410 Gone if expired or disabled

GET    /v1/urls/{code}/stats?from=2026-12-01&to=2026-12-15
DELETE /v1/urls/{code}           soft delete: status = disabled, code stays reserved
```

Creation is rate limited per API key and per IP (see the rate limiter case study). The redirect endpoint lives on the bare domain with no version prefix, because the short URL itself is the public contract.

## Data model

The core is a key-value lookup by code. Any store that does fast point reads by primary key works.

**`urls`** (the source of truth)

| Column | Type | Notes |
|---|---|---|
| `code` | varchar(16), primary key | the short code or custom alias |
| `long_url` | text | validated, normalised URL |
| `owner_id` | bigint | indexed, for "my links" pages |
| `created_at` | timestamp | |
| `expires_at` | timestamp, nullable | |
| `status` | enum | `active`, `disabled`, `flagged` |

**`click_counts`** (built by the analytics pipeline, in a columnar store)

| Column | Notes |
|---|---|
| `code`, `day`, `country`, `referrer_domain` | grouping keys |
| `clicks` | count |
| `unique_visitors_sketch` | a HyperLogLog sketch, a small structure that estimates distinct counts |

Choice of database: at 3 TB and 12k reads/s, a relational database with read replicas works, sharded by `code` once it outgrows one primary. A wide-column or managed key-value store (Cassandra-style, DynamoDB-style) also fits well, because every query is "get by primary key". Pick what your team operates well. There are no joins on the hot path, so the relational features buy you little here.

## High-level design

```mermaid
flowchart LR
    U["Browser or app"] --> EDGE["CDN edge"]
    EDGE --> LB["Load balancer"]
    LB --> RS["Redirect service"]
    LB --> WS["Write API"]
    RS --> LC["In-process LRU cache"]
    RS --> RC["Redis cache"]
    RC -.->|"miss"| DB[("URL store, sharded by code")]
    WS --> IDG["ID range allocator"]
    WS --> DB
    WS --> SAFE["URL safety checker"]
    RS -->|"click event, async"| Q["Event stream"]
    Q --> AGG["Stream aggregator"]
    AGG --> OLAP[("Columnar analytics store")]
```

Two paths, deliberately separate:

- **Write path**: validate the URL, check it against safety lists, get a code, insert the row. Low volume, can afford a few extra milliseconds.
- **Redirect path**: look up the code in an in-process cache, then Redis, then the database; return the redirect; emit a click event without waiting for it. This path must never block on analytics or on the write path.

Splitting them into separate services means a burst of link creation (or a bug in creation) cannot starve redirects, and you can scale them independently.

## Deep dives

### 1. Generating the code

This is the question interviewers push on hardest. There are four common approaches.

| Approach | How it works | Pros | Cons |
|---|---|---|---|
| Hash the long URL | `base62(sha256(url))[:7]`, retry with a salt on collision | No coordination; same URL can map to same code | Collisions need a check-and-retry; truncating a hash loses its uniqueness |
| Random code | Generate 7 random base62 chars, insert if absent | Simple, unpredictable | Same collision check as hashing; more retries as space fills |
| Counter + base62 | A global counter, each value encoded in base62 | No collisions ever, short codes | Counter is a coordination point; sequential codes are enumerable |
| Pre-generated key service | Offline job creates unused random codes; servers claim batches | No collisions at request time, unpredictable | Extra service and storage; must not hand out a key twice |

**Hash plus collision handling.** Truncating a 256-bit hash to 7 base62 characters keeps about 41 bits, so different URLs can and will produce the same code. The fix is an atomic conditional insert: `INSERT ... ON CONFLICT (code) DO NOTHING`. If the insert did nothing and the existing row holds a different long URL, append a salt (`url + "#1"`) and try again. How often does that happen? When the table holds 6 billion codes in a space of 3.5 trillion, a new code collides with probability about 6B / 3.5T ≈ 0.17%. One retry fixes almost all of them. Never do "SELECT to check, then INSERT": two servers can both see the code as free and both insert.

A side effect of hashing is deduplication: the same long URL always produces the same code. That sounds good, but it is usually wrong for a product. Two users shortening the same URL each expect their own link and their own analytics. If you want dedup, include `owner_id` in the hash input.

**Counter plus base62.** A single counter guarantees uniqueness. The problem is that one database sequence becomes a bottleneck and a single point of failure. The standard fix is **range allocation**: each write server asks a small coordination store for a block of IDs (say 10,000 at a time, via an atomic `UPDATE id_ranges SET next = next + 10000 RETURNING next`) and hands them out locally from memory. At 120 writes/s, a server asks for a new block every couple of minutes at most. If a server crashes, the rest of its block is simply never used, which wastes a few thousand IDs out of trillions.

Sequential codes leak information: anyone can enumerate links and estimate your volume. You can fix this without losing the no-collision guarantee by passing the counter through a **bijection** (a one-to-one mapping) on the code space before encoding. Multiplying by a large constant that shares no factors with 62^7 (here: odd and not divisible by 31, since 62^7 = 2^7 x 31^7), modulo 62^7, is the simplest one. It is obfuscation, not security, but it stops casual scraping.

```python
ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
BASE = len(ALPHABET)                      # 62
INDEX = {ch: i for i, ch in enumerate(ALPHABET)}
CODE_LEN = 7
SPACE = BASE ** CODE_LEN                  # 62^7, about 3.5 trillion
MULT = 2_265_408_711_239                  # odd and not divisible by 31, so coprime with 62^7
MULT_INV = pow(MULT, -1, SPACE)           # modular inverse (Python 3.8+)


def encode(n: int) -> str:
    """Encode a non-negative integer in base62."""
    if n < 0:
        raise ValueError("n must be non-negative")
    if n == 0:
        return ALPHABET[0]
    digits = []
    while n:
        n, rem = divmod(n, BASE)
        digits.append(ALPHABET[rem])
    return "".join(reversed(digits))


def decode(s: str) -> int:
    n = 0
    for ch in s:
        n = n * BASE + INDEX[ch]
    return n


def counter_to_code(counter: int) -> str:
    """Scramble a counter into a fixed-length, non-sequential code."""
    if not 0 <= counter < SPACE:
        raise ValueError("counter out of range")
    scrambled = (counter * MULT) % SPACE
    return encode(scrambled).rjust(CODE_LEN, ALPHABET[0])


def code_to_counter(code: str) -> int:
    return (decode(code) * MULT_INV) % SPACE


if __name__ == "__main__":
    for c in (1, 2, 3, 1_000_000):
        code = counter_to_code(c)
        assert code_to_counter(code) == c
        print(c, "->", code)
```

Consecutive counters 1, 2, 3 produce codes that look unrelated, and decoding recovers the counter, which proves no two counters share a code.

**Pre-generated key service (KGS).** An offline job fills a table with random unused codes. Each write server claims a batch (for example by moving 1,000 rows from `unused_keys` to `used_keys` in one transaction) and keeps them in memory. This moves the collision check off the request path entirely. The cost is a separate service, and you must ensure a batch is never handed to two servers (the transactional move does this).

**What to say in an interview:** counter with range allocation plus a scrambling bijection is the cleanest answer. It never collides, needs no read-before-write, and the coordination cost is one tiny write per 10,000 links. Mention hashing and KGS as alternatives and why you did not pick them.

**Custom aliases** bypass the generator. Insert them with the same conditional insert and return 409 on conflict. Keep a reserved-words list (`api`, `admin`, `login`) and make sure generated codes cannot collide with aliases, for example by requiring aliases to contain a character such as `-` that the generator never produces, or a minimum length the generator never uses.

### 2. Redirect status codes: 301 vs 302

The status code you return decides who remembers the mapping.

| Code | Meaning | Browser behaviour | Effect on you |
|---|---|---|---|
| 301 Moved Permanently | Mapping never changes | Browser caches it, often indefinitely; repeat clicks never reach you | Lower load, but you lose repeat-click analytics and cannot change or disable the link for that browser |
| 302 Found | Temporary | Browser asks you every time | Every click is counted, links can be disabled instantly, more load |
| 307 / 308 | Like 302 / 301 but the HTTP method is preserved | Same caching behaviour as their pair | Only matters for non-GET requests, rare for short links |

If analytics, link editing or abuse takedowns matter (they do for almost any commercial shortener), use 302, optionally with a short `Cache-Control: max-age` so CDNs can absorb hot links for a few seconds. A 301 is defensible only when links are immutable and you do not care about counting repeat visits. Say this trade-off out loud; it is a classic follow-up.

### 3. Caching the redirect path

Three layers, each catching what the previous misses:

1. **In-process LRU cache** in each redirect server, holding a few hundred thousand entries for a few seconds. This absorbs a single viral link (a "hot key") without every request hitting the same Redis shard.
2. **Redis**, read-through: on a miss, read the database and populate Redis with a TTL of hours. With a power-law workload, a 5 GB cache typically serves the large majority of lookups.
3. **CDN edge**, if you return 302 with `Cache-Control: max-age=60`. The CDN serves repeat clicks for that minute. You then count clicks from CDN logs rather than your servers.

Two details matter:

- **Negative caching.** Cache "code not found" for a short time (say 60 s). Otherwise anyone requesting random codes sends every request to the database, which is an easy way to take you down.
- **Invalidation.** When a link is disabled, delete the Redis key, and purge the CDN path if you cache there. The in-process caches expire on their own within seconds. This bounded staleness is why those caches have short TTLs.

### 4. Analytics and abuse

**Analytics pipeline.** The redirect server writes a click event (`code`, timestamp, country from IP, referrer, user agent) to a local buffer and returns the redirect immediately. A background thread ships batches to an event stream such as Kafka. A stream processor aggregates per code per minute and writes to a columnar store built for "group by day and country" queries. Bots are filtered by user agent and behaviour, and unique visitors are estimated with HyperLogLog rather than storing every IP.

If the event stream is down, the buffer fills and then drops events. Losing some analytics is acceptable; failing redirects is not. Because delivery is at-least-once, a retried batch can double count. Give each event an ID and dedupe in the aggregator if exact counts matter.

**Abuse handling.** Shorteners are a favourite tool for hiding phishing and malware links, so abuse controls are part of the design, not an afterthought:

- Check every new long URL against malware and phishing blocklists at creation, and re-scan asynchronously later, because a clean domain can turn malicious after the link is created.
- Rate limit creation per API key, per account and per IP. Require sign-up for high volumes.
- Reject links that point back to the shortener itself, which can create redirect loops.
- Support reports and takedowns: set `status = flagged`, invalidate caches, and serve a warning or 410 page.
- Make codes non-sequential (deep dive 1) so private links cannot be harvested.

## Scaling and failure handling

- **Stateless redirect servers** scale horizontally behind the load balancer. Add more when CPU or connection counts rise.
- **Database**: read replicas serve cache misses. Shard by `hash(code)` when the primary runs out of room; the access pattern is always by code, so cross-shard queries never happen on the hot path. The "my links" page needs `owner_id` lookups, served by a secondary index or a separate owner-to-codes table.
- **Multi-region**: replicate the URL store to every region and serve redirects locally. Writes can go to one home region. A link created a few hundred milliseconds ago may 404 in a far region until replication catches up; a common fix is to fall back to the home region on a miss for very recent codes.
- **Cache failure**: if Redis is down, the database sees the full read load. Protect it with a concurrency limit on the redirect servers and serve the in-process cache longer than normal.
- **ID allocator failure**: servers keep their current range in memory, so they continue creating links for minutes. Allocate the next range before the current one runs out.
- **Expired links**: a background job marks them expired. Do not delete the row; the code must stay reserved.

## Trade-offs

| Decision | Option A | Option B | Usual choice |
|---|---|---|---|
| Code generation | Counter + base62 (no collisions, needs coordination) | Hash or random (no coordination, needs collision retries) | Counter with range allocation and scrambling |
| Redirect status | 301 (cheap, loses analytics) | 302 (every click counted) | 302 |
| Dedup same long URL | One code per URL (saves space) | One code per request (per-user analytics) | Per request, or per owner |
| Analytics write | Synchronous (exact) | Async via stream (fast, may lose a little) | Async |
| Storage | Relational with replicas | Key-value store | Either; access is by primary key only |

## Common mistakes

- Checking whether a code exists and then inserting it in a separate step. Two requests race. Use an atomic conditional insert.
- Using a 6-character random code without doing the collision math, then discovering retries climbing as the table fills.
- Writing analytics synchronously on the redirect path, so an analytics outage becomes a redirect outage.
- Choosing 301 and then promising accurate click counts and instant takedowns.
- Forgetting negative caching, leaving the database exposed to random-code scans.
- Deleting expired rows and letting the code be reissued, so old links silently point somewhere new.
- Exposing sequential codes, which lets anyone enumerate every link.

## Interview angle

Start with the read-heavy ratio and the capacity numbers, then go straight to code generation, because that is where the depth is. Draw the read and write paths separately.

- **How do you guarantee two servers never produce the same code?** Either the generator cannot collide (counter with range allocation), or every insert is atomic and conditional with a retry on conflict. Never check-then-insert.
- **What if the counter service goes down?** Servers hold pre-allocated ranges in memory, so creation keeps working for minutes; the allocator itself is a tiny replicated table, and redirects never touch it.
- **301 or 302?** 302 if you want analytics and the ability to disable links; 301 only if mappings are immutable and you want browsers to absorb repeat traffic.
- **A link goes viral at 50,000 clicks per second. What breaks?** One Redis shard gets all of it. The in-process LRU and CDN caching with a short TTL spread the load across every server and edge.
- **How would you stop people using you for phishing?** Blocklist checks at creation and periodic re-scans, rate limits on creation, takedown with cache invalidation, and non-enumerable codes.

## Related notes

- [Back-of-the-envelope estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md)
- [Caching and CDNs](../01-fundamentals/05-caching-and-cdns.md)
- [Databases and indexes](../01-fundamentals/06-databases-and-indexes.md)
- [Sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md)
- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Data structures for scale](../01-fundamentals/14-data-structures-for-scale.md)
- [Rate limiter](02-rate-limiter.md)
