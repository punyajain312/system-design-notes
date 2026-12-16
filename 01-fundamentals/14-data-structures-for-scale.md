# Data structures for scale

> A handful of data structures show up again and again inside databases, caches and search engines. Most of them trade a little accuracy or a little extra work on writes for huge savings in memory, disk reads or network traffic.

## Why it matters

When you say "the cache evicts with LRU", "Cassandra uses Bloom filters to skip SSTables" or "we find nearby drivers with geohashes", you show you know how the building blocks work, not just their product names. These structures are also the honest answer to many scale questions: you cannot count unique visitors exactly across billions of events cheaply, but HyperLogLog can estimate it in 12 KB.

Four ideas recur. **Probabilistic structures** (Bloom filter, count-min sketch, HyperLogLog) accept a small, bounded error for tiny, fixed memory. **Logs** (write-ahead log, LSM tree) turn random writes into sequential appends. **Hierarchical hashing** (Merkle trees) lets two machines find differences without sending all their data. **Spatial and text indexes** (geohash, quadtree, inverted index) turn "near me" or "contains this word" into fast lookups.

## Bloom filters

**Problem:** "Is this item in the set?" when the set is too large to keep in memory, and a fast "definitely not" saves an expensive lookup.

A **Bloom filter** is a bit array of m bits plus k hash functions. To add an item, set the k bits it hashes to. To query, check those k bits: if any is 0, the item is **definitely not** present. If all are 1, it is **probably** present, because other items may have set those bits. False positives are possible, false negatives are not. Plain Bloom filters do not support deletion.

**False-positive rate.** After inserting n items, the probability of a false positive is approximately:

```text
p ≈ (1 - e^(-k·n/m))^k
optimal k = (m/n) · ln 2
bits needed m = -n · ln(p) / (ln 2)^2
```

Rule of thumb: about **9.6 bits per item for 1%** false positives (k = 7), and about 4.8 more bits per item for each further factor of 10.

```python
import hashlib
import math


class BloomFilter:
    def __init__(self, capacity: int, fp_rate: float) -> None:
        self.m = math.ceil(-capacity * math.log(fp_rate) / math.log(2) ** 2)
        self.k = max(1, round(self.m / capacity * math.log(2)))
        self.bits = bytearray((self.m + 7) // 8)

    def _positions(self, item: str):
        digest = hashlib.sha256(item.encode()).digest()
        h1 = int.from_bytes(digest[:8], "big")
        h2 = int.from_bytes(digest[8:16], "big") | 1
        return [(h1 + i * h2) % self.m for i in range(self.k)]  # double hashing

    def add(self, item: str) -> None:
        for p in self._positions(item):
            self.bits[p // 8] |= 1 << (p % 8)

    def __contains__(self, item: str) -> bool:
        return all(self.bits[p // 8] & (1 << (p % 8)) for p in self._positions(item))


bf = BloomFilter(capacity=100_000, fp_rate=0.01)
for i in range(100_000):
    bf.add(f"user:{i}")
assert all(f"user:{i}" in bf for i in range(100_000))  # never a false negative
fp = sum(f"other:{i}" in bf for i in range(100_000)) / 100_000
print(f"{bf.m / 8 / 1024:.0f} KiB, k={bf.k}, measured false positives {fp:.2%}")
```

A run printed about 117 KiB, k=7 and a measured rate close to 1%. Storing the 100,000 strings themselves in a hash set would take several megabytes.

**Where it is used:** LSM-tree databases (Cassandra, HBase, RocksDB) keep a Bloom filter per on-disk file so a read skips files that cannot contain the key. CDNs use them to avoid caching "one-hit wonders" (objects requested only once). Systems check "has this username or URL been seen?" before hitting a database. **Complexity:** O(k) per add and query, m bits of memory. **Variants:** counting Bloom filters and cuckoo filters support deletion.

## Count-min sketch

**Problem:** "How many times has each item appeared?" over a huge stream with millions of distinct items, such as requests per IP or plays per song.

A **count-min sketch** is a small 2D array of counters: d rows of w columns, with one hash function per row. To count an item, increment one counter in each row. To estimate its count, take the **minimum** of its d counters. Collisions only ever add, so the estimate never undercounts, and the minimum is the row with the fewest collisions.

With w = e/ε and d = ln(1/δ), the overestimate is at most ε times the total count, with probability 1 - δ. For example, 2,000 columns by 5 rows (10,000 counters) gives errors within about 0.14% of the total count with probability above 99%.

**Where it is used:** heavy-hitter and top-K detection (trending hashtags, abusive IPs), often paired with a small heap of current leaders. Network monitoring. **Complexity:** O(d) per update and query, fixed memory regardless of distinct items.

## HyperLogLog

**Problem:** "How many *distinct* items?" (unique visitors, unique search queries) without storing every item.

The intuition: hash each item to a random-looking bit string. In random bits, a run of 10 leading zeros happens about once in 1,024 tries. So if the longest run of leading zeros you have seen is 10, you have probably seen around a thousand distinct items. Duplicates hash identically, so they do not change the answer.

One such estimate is very noisy. **HyperLogLog** splits items into m buckets (registers) using the first bits of the hash, tracks the longest zero-run in each bucket, and combines them with a harmonic mean plus corrections. The standard error is about 1.04 / √m.

- Redis implements it as `PFADD` and `PFCOUNT`: 16,384 registers in about 12 KB, a standard error of about 0.81%, for any number of distinct items.
- Two HLLs **merge** by taking the maximum of each register, so you can count uniques per hour and combine them into per-day uniques without double counting.

**Where it is used:** analytics databases (approximate distinct counts in BigQuery, Presto/Trino, Druid), Redis. **Complexity:** O(1) per add, fixed kilobytes of memory.

## LRU cache

**Problem:** keep the most useful items in limited memory. **Least recently used (LRU)** eviction assumes that items used recently will be used again soon, and evicts the one unused for longest.

The classic implementation is a hash map (for O(1) lookup) plus a doubly linked list ordered by recency (for O(1) move-to-front and evict-from-back). Python's `OrderedDict` is exactly that combination:

```python
from collections import OrderedDict


class LRUCache:
    def __init__(self, capacity: int) -> None:
        self.capacity = capacity
        self.data: OrderedDict = OrderedDict()

    def get(self, key):
        if key not in self.data:
            return None
        self.data.move_to_end(key)  # mark as most recently used
        return self.data[key]

    def put(self, key, value) -> None:
        if key in self.data:
            self.data.move_to_end(key)
        self.data[key] = value
        if len(self.data) > self.capacity:
            self.data.popitem(last=False)  # evict least recently used


cache = LRUCache(2)
cache.put("a", 1); cache.put("b", 2); cache.get("a"); cache.put("c", 3)
print(list(cache.data))  # ['a', 'c']: 'b' was evicted
```

**Where it is used:** almost every cache. Redis approximates LRU by sampling a few keys and evicting the oldest among them, which saves the memory of a full linked list. A single large scan can flush an LRU cache of useful items, so modern caches such as Caffeine use smarter policies (W-TinyLFU, which also considers frequency). See [caching and CDNs](05-caching-and-cdns.md). **Complexity:** O(1) get and put.

## Write-ahead log

**Problem:** survive a crash without losing acknowledged writes or leaving data half updated.

A **write-ahead log (WAL)** is an append-only file. Before changing the real data structures (B-tree pages, in-memory tables), the database appends a record describing the change and forces it to disk with `fsync`. Only then does it acknowledge the write. After a crash, it **replays** the log to redo changes that had not reached the main data files.

Why it is fast: appending sequentially is far cheaper than updating random pages, and many transactions can share one fsync (**group commit**). Periodic **checkpoints** flush data pages so old log segments can be deleted.

```python
import json
import os


class WriteAheadLog:  # minimal sketch: one JSON record per line
    def __init__(self, path: str) -> None:
        self.path = path

    def append(self, record: dict) -> None:
        with open(self.path, "a") as f:
            f.write(json.dumps(record) + "\n")
            f.flush()
            os.fsync(f.fileno())  # durable before we acknowledge

    def replay(self) -> dict:
        state: dict = {}
        if os.path.exists(self.path):
            with open(self.path) as f:
                for line in f:
                    try:
                        rec = json.loads(line)
                    except json.JSONDecodeError:
                        break  # torn final write from a crash, ignore it
                    state[rec["key"]] = rec["value"]
        return state
```

**Where it is used:** PostgreSQL's WAL (which also feeds replication), MySQL InnoDB's redo log, RocksDB and Cassandra commit logs, etcd and every Raft implementation (the Raft log is a WAL). Kafka is, in effect, a WAL offered as a service. **Complexity:** O(1) append, recovery time proportional to the log since the last checkpoint.

## LSM trees versus B-trees, briefly

| Aspect | B-tree (PostgreSQL, MySQL InnoDB) | LSM tree (RocksDB, Cassandra, ScyllaDB) |
| --- | --- | --- |
| Write path | Update pages in place, plus WAL | Append to WAL and an in-memory table, flush sorted files, merge them later (compaction) |
| Writes | Random I/O, more expensive | Sequential I/O, high throughput |
| Reads | One tree walk, predictable | May check several files, helped by Bloom filters |
| Space and background work | Some fragmentation | Compaction uses CPU and I/O, temporary extra space |
| Fits | Read-heavy, transactional workloads | Write-heavy workloads, time series, event logs |

The details are in [databases and indexes](06-databases-and-indexes.md).

## Merkle trees

**Problem:** two replicas each hold millions of keys. Which keys differ? Sending everything to compare is far too expensive.

A **Merkle tree** hashes data in blocks (leaves), then hashes pairs of hashes upward until one **root hash** summarises everything. If two roots match, the data is identical. If not, compare the children and descend only into subtrees whose hashes differ. Finding one changed block out of N takes about log N rounds of comparison.

```mermaid
flowchart TD
    R["Root: hash(H01 + H23)"] --> H01["H01: hash(H0 + H1)"]
    R --> H23["H23: hash(H2 + H3)"]
    H01 --> H0["H0: hash of keys in range 0"]
    H01 --> H1["H1: hash of keys in range 1"]
    H23 --> H2["H2: hash of keys in range 2"]
    H23 --> H3["H3: hash of keys in range 3"]
```

```python
import hashlib
from typing import List


def sha(data: bytes) -> bytes:
    return hashlib.sha256(data).digest()


def build(blocks: List[bytes]) -> List[List[bytes]]:
    level = [sha(b) for b in blocks]
    levels = [level]
    while len(level) > 1:
        if len(level) % 2:
            level = level + [level[-1]]  # duplicate the last node on odd levels
        level = [sha(level[i] + level[i + 1]) for i in range(0, len(level), 2)]
        levels.append(level)
    return levels  # levels[-1][0] is the root


def diff(a, b, lvl: int = None, i: int = 0) -> List[int]:
    """Leaf indexes that differ, descending only into mismatched subtrees."""
    lvl = len(a) - 1 if lvl is None else lvl
    if a[lvl][i] == b[lvl][i]:
        return []
    if lvl == 0:
        return [i]
    kids = [c for c in (2 * i, 2 * i + 1) if c < len(a[lvl - 1])]
    return [leaf for c in kids for leaf in diff(a, b, lvl - 1, c)]


replica_a = [f"keys in range {r}".encode() for r in range(8)]
replica_b = list(replica_a)
replica_b[5] = b"keys in range 5, with one updated value"
print(diff(build(replica_a), build(replica_b)))  # [5]
```

**Where it is used:** anti-entropy repair in Dynamo-style stores (Cassandra, Riak) between replicas, Git (every commit hash covers the whole tree), blockchains, Certificate Transparency logs, ZFS and IPFS for data integrity. **Complexity:** O(N) to build, O(log N) comparisons to locate one difference, O(log N) proof size that a block is included.

## Geohash and quadtrees

**Problem:** "Find drivers within 2 km" over millions of moving points. A plain index on latitude and longitude handles one dimension well, not two.

### Geohash

A **geohash** interleaves bits of longitude and latitude, repeatedly halving each range, and encodes the bits in base 32. Each extra character makes the cell about 32 times smaller. Nearby points usually share a **prefix**, so a proximity search becomes a prefix lookup in an ordinary sorted index.

| Length | Approximate cell size |
| --- | --- |
| 5 | 4.9 km x 4.9 km |
| 6 | 1.2 km x 0.6 km |
| 7 | 153 m x 153 m |
| 8 | 38 m x 19 m |

```python
BASE32 = "0123456789bcdefghjkmnpqrstuvwxyz"


def geohash(lat: float, lon: float, precision: int = 7) -> str:
    lat_rng, lon_rng = [-90.0, 90.0], [-180.0, 180.0]
    out, bits, nbits, use_lon = [], 0, 0, True
    while len(out) < precision:
        rng, val = (lon_rng, lon) if use_lon else (lat_rng, lat)
        mid = (rng[0] + rng[1]) / 2
        bits = bits * 2 + (val >= mid)
        rng[0 if val >= mid else 1] = mid
        use_lon, nbits = not use_lon, nbits + 1
        if nbits == 5:
            out.append(BASE32[bits])
            bits, nbits = 0, 0
    return "".join(out)


print(geohash(12.9716, 77.5946))   # a point in central Bengaluru
print(geohash(12.9750, 77.5990))   # a few hundred metres away: same first 5 characters
```

The catch: two points a metre apart can sit on either side of a cell boundary and share no long prefix. So a search covers the target cell **plus its 8 neighbours**, then filters by exact distance. Redis `GEOADD` and `GEOSEARCH` store 52-bit geohash-style scores in a sorted set.

### Quadtrees

A **quadtree** recursively splits a square region into four quadrants, but only where needed: a quadrant splits when it holds more than some number of points (say 100). Dense cities get small cells, oceans stay one big cell. To search, walk down to the cells overlapping your search circle.

Quadtrees adapt to density, which geohash's fixed grid does not, but they are in-memory trees that must be rebuilt or updated as points move. Google's **S2** (cells on a sphere along a space-filling curve) and Uber's **H3** (hexagons, so every neighbour is the same distance away) are production-grade alternatives. See the [ride-sharing case study](../03-case-studies/10-ride-sharing-and-location.md). **Complexity:** geohash encode O(precision), prefix lookup O(log n) in a sorted index. Quadtree search O(log n) on average for balanced data.

## Inverted index

**Problem:** find documents containing given words among millions, ranked by relevance. Scanning every document per query is hopeless.

An **inverted index** maps each **term** to its **posting list**: the documents containing it, often with term frequency and positions. A query looks up each term's posting list and intersects them (for AND) or unions them (for OR), then ranks the matches.

```python
import math
import re
from collections import Counter, defaultdict


class SearchIndex:
    def __init__(self) -> None:
        self.postings = defaultdict(dict)  # term -> {doc_id: term frequency}
        self.docs: dict = {}

    @staticmethod
    def tokenize(text: str):
        return re.findall(r"[a-z0-9]+", text.lower())

    def add(self, doc_id: str, text: str) -> None:
        self.docs[doc_id] = text
        for term, tf in Counter(self.tokenize(text)).items():
            self.postings[term][doc_id] = tf

    def search(self, query: str, k: int = 3):
        terms = [t for t in self.tokenize(query) if t in self.postings]
        if not terms:
            return []
        matches = set.intersection(*(set(self.postings[t]) for t in terms))
        n = len(self.docs)

        def score(doc_id: str) -> float:  # TF-IDF: frequent here, rare elsewhere
            return sum(self.postings[t][doc_id] * math.log(1 + n / len(self.postings[t]))
                       for t in terms)

        return sorted(((round(score(d), 2), d) for d in matches), reverse=True)[:k]


index = SearchIndex()
index.add("d1", "Consistent hashing spreads keys across cache nodes")
index.add("d2", "A cache in front of the database cuts read latency")
index.add("d3", "Cache invalidation and cache stampedes in a busy cache")
index.add("d4", "Raft elects a leader and replicates a log")
print(index.search("cache"))           # d3 ranks first: 'cache' appears 3 times
print(index.search("cache hashing"))   # only d1 has both terms
```

Real engines (Lucene, which powers Elasticsearch and OpenSearch) add analysis (stemming, stop words), BM25 ranking instead of plain TF-IDF, compressed posting lists with skip pointers for fast intersection, and immutable index segments merged in the background, much like an LSM tree. See the [search autocomplete case study](../03-case-studies/08-search-autocomplete.md). **Complexity:** query time proportional to the posting list lengths of its terms, not the number of documents.

## Skip lists, briefly

A **skip list** is a sorted linked list with extra "express lane" levels: each node is promoted to the next level with probability 1/2, so higher levels skip over many nodes. Search, insert and delete run in O(log n) expected time, and the structure is simpler than a balanced tree to implement, especially for concurrent access.

**Where it is used:** Redis sorted sets (a skip list plus a hash map, giving O(log n) rank and range queries for leaderboards), and the in-memory table (memtable) of LevelDB and RocksDB.

## Trade-offs

| Structure | Solves | Accuracy | Memory | Typical home |
| --- | --- | --- | --- | --- |
| Bloom filter | Set membership | False positives only | About 10 bits per item at 1% | LSM stores, CDNs |
| Count-min sketch | Frequency per item | Overestimates only | Fixed, chosen by error target | Heavy hitters, rate abuse |
| HyperLogLog | Distinct count | About 1% error | About 12 KB | Analytics, Redis |
| LRU cache | Keep hot items | Exact | Proportional to capacity | Every cache |
| Write-ahead log | Durability, crash recovery | Exact | Grows until checkpoint | Databases, consensus |
| Merkle tree | Find differences | Exact | One hash per node | Replica repair, Git |
| Geohash or quadtree | Proximity search | Exact after filtering | Index per point | Location services |
| Inverted index | Full-text search | Exact matching, ranked | Posting lists | Search engines |
| Skip list | Ordered set operations | Exact | About 2 pointers per item on average | Redis sorted sets, memtables |

## Common mistakes

- Expecting a Bloom filter to support deletes, or treating a "probably yes" as a definite yes.
- Sizing a Bloom filter for today's item count, then inserting ten times more and watching the false-positive rate climb.
- Averaging or adding HyperLogLog estimates instead of merging the registers.
- Searching only the target geohash cell and missing points just across the boundary.
- Acknowledging writes before the WAL record is fsynced, then losing them in a crash.

## Interview angle

Reach for these when a requirement has scale in it: "unique visitors per day" (HyperLogLog), "has this URL been crawled" (Bloom filter), "trending topics" (count-min sketch plus a heap), "nearby drivers" (geohash or H3), "keep replicas in sync" (Merkle trees), "search documents" (inverted index).

Likely follow-ups:

- **Can a Bloom filter return a false negative?** No. Bits are only ever set, so a present item always finds its bits set.
- **How much memory for 1 billion items at 1% false positives?** About 9.6 bits each, roughly 1.2 GB.
- **How does HyperLogLog count uniques over a week from daily sketches?** Merge them by taking the per-register maximum, then estimate.
- **Why do geohash searches check neighbouring cells?** Close points can fall on opposite sides of a cell edge and share a short prefix.
- **How do Cassandra replicas find which data differs?** They build Merkle trees per token range and compare from the root down.

## Related notes

- [Databases and indexes](06-databases-and-indexes.md)
- [Caching and CDNs](05-caching-and-cdns.md)
- [Consistency, CAP and consensus](09-consistency-cap-and-consensus.md)
- [Sharding and consistent hashing](08-sharding-and-consistent-hashing.md)
- [Search autocomplete case study](../03-case-studies/08-search-autocomplete.md)
- [Ride-sharing and location case study](../03-case-studies/10-ride-sharing-and-location.md)

## Further reading

- Space/Time Trade-offs in Hash Coding with Allowable Errors, Burton H. Bloom
- An Improved Data Stream Summary: The Count-Min Sketch and its Applications, Cormode and Muthukrishnan
- HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm, Flajolet et al.
- Skip Lists: A Probabilistic Alternative to Balanced Trees, William Pugh
- Introduction to Information Retrieval, Manning, Raghavan and Schütze
