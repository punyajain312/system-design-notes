# Back-of-the-envelope estimation

> Back-of-the-envelope estimation is quick, rounded arithmetic that tells you the order of magnitude of a system's load, storage and bandwidth. Its job is to decide the shape of the design: one machine or many, cache or no cache, gigabytes or petabytes.

## Why it matters

Most design decisions flip at an order-of-magnitude boundary. 50 writes per second fit on a single database with room to spare; 50,000 do not. 200 GB fits in memory across a few machines; 200 TB does not. If you skip the arithmetic you either over-engineer a small system or under-build a large one.

In interviews, estimation shows you can reason about scale. At work, it is how you size a cluster, set a budget, and spot a bad idea before writing code.

The rules of the game:

- Round to one or two significant figures. 86,400 seconds in a day becomes ~100,000 when you want speed, or ~86,000 when you want a bit more accuracy.
- State every assumption out loud.
- End every calculation with a conclusion: "so we need sharding", "so this fits in one Redis node".

## Numbers to know

### Powers of two and data sizes

| Power | Exact value | Approximation | Unit |
|---|---|---|---|
| 2^10 | 1,024 | one thousand | 1 KB |
| 2^16 | 65,536 | 65 thousand | max 16-bit value, TCP port range |
| 2^20 | 1,048,576 | one million | 1 MB |
| 2^30 | ~1.07 billion | one billion | 1 GB |
| 2^32 | ~4.3 billion | four billion | IPv4 address space, max 32-bit unsigned int |
| 2^40 | ~1.1 trillion | one trillion | 1 TB |
| 2^50 | ~1.13 quadrillion | one quadrillion | 1 PB |
| 2^64 | ~1.8 x 10^19 | eighteen quintillion | max 64-bit unsigned int |

For estimation, treat 1 KB = 1,000 bytes and 1 GB = 10^9 bytes. The 2.4% to 13% error between binary and decimal units does not matter at this level of precision.

Typical sizes worth remembering (rough):

| Item | Approximate size |
|---|---|
| An integer ID (64-bit) | 8 bytes |
| A UUID | 16 bytes binary, 36 bytes as text |
| A timestamp | 8 bytes |
| A short text post with metadata | ~1 KB |
| A compressed photo from a phone | ~200 KB to a few MB |
| One minute of compressed HD video | tens of MB |

### Latency numbers (orders of magnitude)

These are rough figures for modern hardware. Exact values vary with the device and generation; what matters is the ratio between rows.

| Operation | Approximate latency |
|---|---|
| L1 cache reference | ~1 ns |
| L2 cache reference | ~4 ns |
| Uncontended mutex lock and unlock | ~20 ns |
| Main memory reference | ~100 ns |
| Send 1 KB over a 1 Gbps link | ~10 us |
| Read 1 MB sequentially from memory | tens of us |
| SSD random read (4 KB) | ~100 us |
| Read 1 MB sequentially from SSD | ~0.3 to 1 ms |
| Round trip inside one datacenter | ~0.5 ms |
| Round trip between availability zones in one region | ~1 ms |
| Spinning disk seek | ~5 to 10 ms |
| Read 1 MB sequentially from spinning disk | ~5 to 10 ms |
| Round trip across a continent | ~50 to 80 ms |
| Round trip between continents | ~100 to 200 ms |

Lessons hidden in that table:

- Memory is about 1,000 times faster than an SSD random read, which is why caches exist.
- A network hop in the same datacenter (~0.5 ms) is cheap compared with a cross-continent hop (~100 ms), which is why CDNs and regional deployments exist.
- Sequential reads beat random reads on every medium, which is why log-structured storage and batching work.

### Time conversions

| Period | Seconds | Shortcut |
|---|---|---|
| 1 day | 86,400 | ~10^5 |
| 1 month | ~2.6 million | ~2.5 x 10^6 |
| 1 year | ~31.5 million | ~3 x 10^7 |

Handy result: **1 million requests per day is about 12 requests per second.** Memorize it and scale: 100 million per day is ~1,200 per second, 1 billion per day is ~12,000 per second.

### Availability in nines

| Availability | Downtime per year | Downtime per month |
|---|---|---|
| 99% | ~3.65 days | ~7.3 hours |
| 99.9% | ~8.8 hours | ~44 minutes |
| 99.99% | ~53 minutes | ~4.4 minutes |
| 99.999% | ~5.3 minutes | ~26 seconds |

If a request depends on three services in series, each 99.9% available, the combined availability is about 0.999^3 = 99.7%. Serial dependencies multiply, so they lower availability.

### Rough per-machine throughput (estimates only)

These depend heavily on query shape, hardware and configuration. Use them as starting assumptions and say they are assumptions.

| Component | Rough capacity per node |
|---|---|
| Stateless web/API server | hundreds to a few thousand requests per second |
| Relational database, simple indexed queries | thousands to tens of thousands of queries per second |
| In-memory key-value store, simple gets and sets | ~100,000 operations per second |
| Durable log broker | hundreds of MB per second of writes |

## The method

Each estimate feeds the next. The chain looks like this:

```mermaid
flowchart LR
    DAU["Daily active users"] --> QPS["Average QPS"]
    ACT["Actions per user per day"] --> QPS
    QPS --> PEAK["Peak QPS"]
    PEAK --> SRV["Server count"]
    QPS --> STO["Storage per day"]
    SIZE["Bytes per item"] --> STO
    STO --> TOT["Total storage with replicas"]
    QPS --> BW["Bandwidth in and out"]
    SIZE --> BW
    QPS --> CACHE["Cache size"]
```

### Step 1: QPS from daily active users

Queries per second (QPS) is the request rate.

```text
average QPS = DAU x actions per user per day / 86,400
```

Compute reads and writes separately; their ratio decides whether you optimize the read path (caches, replicas) or the write path (batching, log-structured storage, sharding).

### Step 2: Peak factor

Traffic is not flat. People use apps in the evening, shoppers arrive at a sale, sports fans arrive at kickoff.

```text
peak QPS = average QPS x peak factor
```

A peak factor of 2 to 3 is a common assumption for consumer apps with daily cycles. Event-driven systems (ticket sales, flash sales) can see 10x or more for minutes. Capacity must be planned for the peak, not the average.

### Step 3: Storage

```text
storage per day = writes per day x bytes per write
total storage   = storage per day x retention days x replication factor
```

Remember indexes and metadata. A common fudge is to add 20 to 50% on top of raw data for indexes, plus whatever your replication factor is (often 3).

### Step 4: Bandwidth

```text
ingress (bytes/s) = write QPS x request size
egress  (bytes/s) = read QPS x response size
```

Convert to bits for network capacity: multiply bytes per second by 8. 1 GB/s is 8 Gbps.

### Step 5: Cache sizing

Two common approaches:

- **80/20 rule.** If 20% of items get 80% of reads, cache 20% of the daily read volume. This is an upper bound because repeated reads of the same item are counted multiple times.
- **Recency window.** If reads cluster on recent items (feeds, news), cache everything created in the last N hours or days.

Add overhead for the cache's own data structures; in-memory stores often use 1.5 to 2 times the raw payload size.

### Step 6: Server count

```text
servers = peak QPS / (QPS per server x target utilization)
```

Target utilization of 50 to 70% leaves headroom for spikes, deploys and losing a node. Then add redundancy: at least N+1 so one failure does not overload the rest, and spread across availability zones.

## Worked example 1: a social posting app (read-heavy)

**Assumptions.** 100 million DAU. Each user creates 2 posts a day and views 50 posts a day. A post with metadata is ~1 KB. 10% of posts include a photo of ~500 KB after compression. Peak factor 3. Replication factor 3. Keep data 5 years.

**QPS.**

- Writes: 100M x 2 = 200M posts per day. 200M / 86,400 = **~2,300 writes/s** average, ~7,000 at peak.
- Reads: 100M x 50 = 5B views per day. 5B / 86,400 = **~58,000 reads/s** average, ~175,000 at peak.
- Read to write ratio is 25:1. Conclusion: optimize the read path with caching and read replicas.

**Storage (text and metadata).**

- 200M x 1 KB = **200 GB per day**.
- 200 GB x 365 = 73 TB per year; with 3 replicas, ~220 TB per year; over 5 years, ~1.1 PB.
- Conclusion: this does not fit on one database server. Shard by post ID or user ID.

**Storage (photos).**

- 10% of 200M = 20M photos per day x 500 KB = **10 TB per day**, ~3.65 PB per year.
- Conclusion: photos go to object storage, not the database. The database stores only a reference to each photo.

**Bandwidth.**

- Text egress: 58,000 reads/s x 1 KB = 58 MB/s, about 0.5 Gbps. Modest.
- Photo egress: assume 10% of viewed posts have a photo: 5B x 10% = 500M photo views per day x 500 KB = 250 TB per day. 250 TB / 86,400 = ~2.9 GB/s, about **23 Gbps on average** and ~70 Gbps at peak.
- Conclusion: serve photos from a CDN. See [caching and CDNs](05-caching-and-cdns.md).

**Cache.**

- Recency window: if most views are of posts from the last 2 days, that is 400M posts x 1 KB = 400 GB of payload, ~600 GB to 800 GB with overhead. About ten to fifteen cache nodes with 64 GB of RAM each.
- 80/20 upper bound: 20% x 5B x 1 KB = 1 TB. The recency estimate is the better fit for a feed, but both say "a modest cache cluster", not "one box".

**Servers.**

- Assume one API server handles ~2,000 simple requests/s (an assumption to verify with load tests) and run at 60% utilization: 1,200 effective QPS per server.
- ~180,000 peak QPS / 1,200 = **~150 API servers**, spread across at least three availability zones.

## Worked example 2: a metrics ingestion pipeline (write-heavy)

**Assumptions.** 10,000 hosts each report 200 metrics every 10 seconds. Each data point on the wire is ~100 bytes (name, tags, timestamp, value). A time-series database compresses stored points to ~2 bytes each (an assumption; specialized encodings of timestamps and floats get into this range). Keep full-resolution data 30 days. Peak factor 1.5 because traffic is machine-driven and steady.

**Write rate.**

- 10,000 x 200 / 10 s = **200,000 points/s**, ~300,000 at peak.
- Points per day: 200,000 x 86,400 = ~17 billion.
- Conclusion: one database node cannot absorb this alone; ingest through a partitioned log and batch writes.

**Ingress bandwidth.**

- 200,000 x 100 bytes = 20 MB/s = 160 Mbps. Comfortable for a small cluster.

**Storage.**

- 17B points x 2 bytes = ~35 GB per day after compression.
- 30 days x 35 GB = ~1 TB; with 3 replicas, ~3 TB. Small.
- Long-term rollups: 5-minute resolution is 30 times fewer points. Storing 4 aggregates (min, max, sum, count) per rollup: 17B / 30 x 4 x 2 bytes = ~4.6 GB per day, ~1.7 TB per year.
- Conclusion: storage is not the hard part. Compression turned a 1.7 TB per day raw stream (17B x 100 bytes) into tens of GB.

**The real constraint: series cardinality.**

- Active series = hosts x metrics = 10,000 x 200 = 2 million.
- If the index needs a few KB of memory per series (an assumption), that is several GB of RAM just for the index. If someone adds a tag with a user ID, cardinality can explode by orders of magnitude.
- Conclusion: limit high-cardinality tags. Estimation pointed at the true risk, which was not bytes on disk.

## A Python helper

The snippet below runs as-is with Python 3.9 or later. It encodes the formulas above so you can try different assumptions quickly.

```python
from dataclasses import dataclass

SECONDS_PER_DAY = 86_400


def human_bytes(n: float) -> str:
    """Format bytes with decimal units (1 KB = 1000 B), fine for estimates."""
    for unit in ["B", "KB", "MB", "GB", "TB", "PB"]:
        if n < 1000:
            return f"{n:,.1f} {unit}"
        n /= 1000
    return f"{n:,.1f} EB"


@dataclass
class Workload:
    dau: int                       # daily active users
    reads_per_user: float          # reads per user per day
    writes_per_user: float         # writes per user per day
    bytes_per_write: int           # stored size of one write
    bytes_per_read: int            # response size of one read
    peak_factor: float = 3.0       # peak QPS / average QPS
    replication: int = 3           # copies of each stored byte
    retention_days: int = 365
    hot_fraction: float = 0.2      # share of daily reads worth caching
    qps_per_server: int = 1_000    # what one server handles (measure this!)
    target_utilization: float = 0.6


def estimate(w: Workload) -> dict[str, str]:
    reads_day = w.dau * w.reads_per_user
    writes_day = w.dau * w.writes_per_user
    read_qps = reads_day / SECONDS_PER_DAY
    write_qps = writes_day / SECONDS_PER_DAY
    peak_qps = (read_qps + write_qps) * w.peak_factor

    storage_day = writes_day * w.bytes_per_write
    storage_total = storage_day * w.retention_days * w.replication

    ingress = write_qps * w.bytes_per_write          # bytes per second
    egress = read_qps * w.bytes_per_read

    cache = reads_day * w.bytes_per_read * w.hot_fraction   # upper bound
    servers = peak_qps / (w.qps_per_server * w.target_utilization)

    return {
        "read QPS (avg)": f"{read_qps:,.0f}",
        "write QPS (avg)": f"{write_qps:,.0f}",
        "total QPS (peak)": f"{peak_qps:,.0f}",
        "new storage per day": human_bytes(storage_day),
        "storage incl. replicas": human_bytes(storage_total),
        "ingress (avg)": human_bytes(ingress) + "/s",
        "egress (avg)": human_bytes(egress) + "/s",
        "cache (upper bound)": human_bytes(cache),
        "app servers (peak)": f"{servers:,.0f}",
    }


if __name__ == "__main__":
    posts = Workload(
        dau=100_000_000, reads_per_user=50, writes_per_user=2,
        bytes_per_write=1_000, bytes_per_read=1_000,
        qps_per_server=2_000,
    )
    for name, value in estimate(posts).items():
        print(f"{name:>24}: {value}")
```

Running it with the posting-app numbers prints ~57,870 average read QPS, ~180,556 peak QPS, 200 GB of new data per day, ~219 TB per year with replicas, a 1 TB cache upper bound and ~150 servers, matching the hand calculation (photos excluded).

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Round to 10^5 seconds per day | Mental math is instant | ~15% optimistic on QPS |
| High peak factor | Safe capacity | Idle machines most of the day unless you autoscale |
| 80/20 cache sizing | Quick, familiar | Overestimates when reads repeat the same items |
| Recency-window cache sizing | Matches feed-like access | Wrong if old items stay popular |
| Low target utilization | Headroom for spikes and failures | Higher cost |

## Common mistakes

- Spending five minutes on arithmetic precision that changes nothing. One significant figure is usually enough.
- Forgetting the peak factor and sizing for the average.
- Forgetting replication and indexes when sizing storage.
- Mixing bits and bytes. Network links are quoted in bits per second; storage in bytes.
- Putting large binary objects (images, video) in the database estimate instead of object storage.
- Computing numbers and never saying what they imply for the design.
- Quoting per-server throughput as fact. Say "assume" and note that load tests decide the real number.

## Interview angle

Say: "Let me do a quick estimate to see whether this needs to be distributed." Write the assumptions in a column, then the results, then one line of conclusions. Keep it under five minutes.

Likely follow-ups:

- **"How did you get the peak factor?"** Daily usage curves for consumer apps commonly peak at 2 to 3 times the average; for event-driven traffic I would look at past events or plan for 10x with load shedding.
- **"Does it fit in memory?"** Compare the hot set with typical RAM per node (tens to hundreds of GB). If it does not fit on one node, shard the cache.
- **"How many database shards?"** Divide total storage (with growth headroom) by a comfortable per-node size, and divide peak write QPS by per-node write capacity; take the larger answer.
- **"What dominates the cost?"** Usually media storage and egress bandwidth, which is why CDNs, compression and tiered storage matter.
- **"What if your assumption is off by 10x?"** Show which component breaks first and that the design can scale horizontally there.

## Related notes

- [How to approach system design](01-how-to-approach-system-design.md)
- [Load balancing and scaling](04-load-balancing-and-scaling.md)
- [Caching and CDNs](05-caching-and-cdns.md)
- [Sharding and consistent hashing](08-sharding-and-consistent-hashing.md)
- [Interview cheatsheet](../05-cheatsheets/interview-cheatsheet.md)
