# Sharding and consistent hashing

> Sharding splits one dataset across many machines so each holds only part of it. Consistent hashing is the trick that lets you add or remove a machine while moving only a small fraction of the data.

## Why it matters

Replication (see [replication](07-replication.md)) gives you more copies of the same data. That helps reads and availability, but every replica still has to store everything and absorb every write. Once a single machine cannot hold the data or keep up with the write rate, you have to split the data itself.

A **shard** (also called a partition) is one slice of the dataset. Each shard lives on one node (plus its replicas). The rule that decides which shard a record belongs to is the **partitioning scheme**, and the field you feed into that rule is the **shard key**.

Get the scheme right and you can grow almost linearly by adding machines. Get it wrong and you end up with one overloaded shard, queries that touch every node, or a painful migration under load.

## Three ways to partition

### Range sharding

Each shard owns a contiguous range of keys: users `a` to `f` on shard 1, `g` to `m` on shard 2, and so on. A small routing table records the boundaries.

- Range scans are cheap: "all orders for customer 42 between March and May" hits one shard if the key starts with the customer ID.
- Ranges can split when they grow too large and merge when they shrink. HBase regions, Bigtable tablets, CockroachDB ranges and MongoDB ranged sharding all work this way.
- The weakness is skew. If the key is monotonic (a timestamp, an auto-increment ID), every new write lands in the last range. One node takes all the inserts while the rest sit idle.

### Hash sharding

Hash the key and use the hash to choose a shard. A good hash spreads keys evenly regardless of how clustered the raw keys are.

- Load is even for most workloads, and monotonic keys stop being a problem.
- Range scans are gone: adjacent keys land on unrelated shards, so "orders between March and May" becomes a query to every shard.
- Cassandra, DynamoDB and Redis Cluster hash the partition key. A common hybrid is a compound key: hash the first part (customer ID) to choose the shard, then keep rows sorted by the second part (order time) inside the shard. You get even spread across customers and cheap range scans within one customer.

The naive version is `shard = hash(key) % N`. It works until N changes. Go from 4 to 5 shards and about 80% of keys map to a different shard, which means moving most of your data. Consistent hashing, below, fixes that.

### Directory (lookup) sharding

A separate service stores an explicit mapping from key (or key range, or tenant) to shard. Routers consult it, usually through a cache.

- Maximum flexibility: you can move one big tenant to its own shard without touching anyone else.
- The directory is a dependency on every request. It must be highly available and fast, and its cache must be invalidated correctly when mappings change.
- Common in multi-tenant SaaS, where "tenant 812 lives on cluster 3" is exactly the level of control you want.

```mermaid
flowchart LR
    C["Client request with key"] --> R["Router"]
    R -->|"range lookup"| RT["Range table: a-f, g-m, n-z"]
    R -->|"hash(key) on ring"| HR["Hash ring"]
    R -->|"key to shard map"| D["Directory service"]
    RT --> S1["Shard 1"]
    HR --> S2["Shard 2"]
    D --> S3["Shard 3"]
```

## Choosing a shard key

The shard key is the most important decision, and the hardest to change later. Ask four questions:

1. **Cardinality.** Are there enough distinct values to spread across many shards? Sharding by `country` gives you about 200 buckets, with a handful of giants.
2. **Even load.** Do reads and writes spread evenly, not just data volume? A key can split storage evenly and still send most traffic to one shard.
3. **Query locality.** Do your most frequent queries include the key? If every request carries a `user_id` and you shard by `user_id`, each request hits one shard. If the main query is "by email" and you shard by `user_id`, you need a secondary lookup.
4. **Transaction boundaries.** Do the rows that change together share a key? If an order and its line items share `order_id`, updating them stays on one shard and stays atomic.

Worked example: a chat app. Sharding messages by `message_id` spreads writes perfectly but makes "load the last 50 messages in this conversation" a scatter-gather. Sharding by `conversation_id` keeps each conversation on one shard, and the hot path (read recent messages for one conversation) becomes a single-shard range scan. The cost is that a giant group chat becomes a hot shard, which you handle separately.

## Hot partitions

A **hot partition** (hot shard, hot key) is a shard that gets far more traffic than its peers. Typical causes:

- A celebrity or a viral item: one key gets millions of reads.
- Monotonic keys under range sharding: every insert goes to the tail.
- A big tenant: one customer is 30% of all traffic.

Fixes, roughly in order of how often they are used:

| Fix | How it works | Cost |
| --- | --- | --- |
| Cache the hot key | Serve reads from a cache or CDN in front of the shard | Staleness, only helps reads |
| Key salting | Write to `key#0` .. `key#9`, spread over 10 shards | Reads must fan out to all 10 and merge |
| Split the range | Divide a hot range into smaller ranges on different nodes | Only works for range sharding, does not help a single hot key |
| Dedicated shard | Move the big tenant to its own hardware | Operational overhead, needs a directory |
| Hash a different key | Change the shard key so traffic spreads | A full migration |

Detecting hot partitions requires per-shard metrics (requests per second, CPU, p99 latency), not just cluster averages. A cluster at 40% average CPU can have one shard at 100%.

## Consistent hashing

### The idea

Imagine the output of the hash function bent into a circle: values from 0 to 2^64 - 1, wrapping around. Hash each **node** onto that circle. To find where a **key** lives, hash it onto the circle too and walk clockwise until you hit a node. That node owns the key.

When you add a node, it lands at one point on the circle and takes over only the keys between it and its counter-clockwise neighbour. Every other key stays put. With N nodes, adding one moves roughly 1/(N+1) of the keys instead of nearly all of them.

### Virtual nodes

With one point per node, the arcs between points are random lengths, so some nodes own far more of the circle than others. And when a node leaves, its whole arc goes to one neighbour, doubling that neighbour's load.

The fix is **virtual nodes** (vnodes): place each physical node on the ring many times, say 100 to 256, by hashing `node-A#0`, `node-A#1`, and so on. Now each physical node owns many small arcs scattered around the ring.

- Load evens out because the sum of many random arc lengths varies much less than one arc.
- When a node leaves, its many small arcs are inherited by many different neighbours, so the load spreads.
- Bigger machines can get more vnodes, which gives a simple form of weighting.

```mermaid
flowchart LR
    K1["key user:42 hashes to 1200"] -->|"walk clockwise"| A1["vnode A#3 at 1500"]
    K2["key user:7 hashes to 5100"] -->|"walk clockwise"| B2["vnode B#9 at 5300"]
    A1 --> PA["Physical node A"]
    B2 --> PB["Physical node B"]
    N["New node C adds vnodes C#0 .. C#99"] -.->|"takes only the arcs just before its points"| PA
    N -.-> PB
```

### A working ring in Python

```python
import bisect
import hashlib
from typing import Iterable, List


def hash64(value: str) -> int:
    """Stable 64-bit hash. Python's built-in hash() is randomised per process."""
    return int.from_bytes(hashlib.md5(value.encode()).digest()[:8], "big")


class HashRing:
    def __init__(self, nodes: Iterable[str] = (), vnodes: int = 150) -> None:
        self.vnodes = vnodes
        self._points: List[int] = []      # sorted vnode positions
        self._owner: dict = {}            # position -> physical node
        for node in nodes:
            self.add_node(node)

    def add_node(self, node: str) -> None:
        for i in range(self.vnodes):
            point = hash64(f"{node}#{i}")
            bisect.insort(self._points, point)
            self._owner[point] = node

    def remove_node(self, node: str) -> None:
        for i in range(self.vnodes):
            point = hash64(f"{node}#{i}")
            self._points.remove(point)
            del self._owner[point]

    def get_node(self, key: str) -> str:
        if not self._points:
            raise LookupError("ring is empty")
        idx = bisect.bisect_right(self._points, hash64(key)) % len(self._points)
        return self._owner[self._points[idx]]

    def get_nodes(self, key: str, n: int) -> List[str]:
        """First n distinct physical nodes clockwise: the replica set for a key."""
        result: List[str] = []
        idx = bisect.bisect_right(self._points, hash64(key))
        for step in range(len(self._points)):
            node = self._owner[self._points[(idx + step) % len(self._points)]]
            if node not in result:
                result.append(node)
                if len(result) == n:
                    break
        return result
```

`bisect_right` finds the first vnode strictly clockwise of the key's hash, and the `% len` wraps around from the top of the ring back to the start. `get_nodes` is how Dynamo-style stores pick replicas: walk clockwise and take the next N distinct physical nodes, skipping extra vnodes of a node you already have.

### Demo: how many keys move

```python
from collections import Counter

keys = [f"user:{i}" for i in range(100_000)]

# Consistent hashing: 4 nodes, then add a 5th.
ring = HashRing([f"node-{i}" for i in range(4)])
before = {k: ring.get_node(k) for k in keys}
ring.add_node("node-4")
after = {k: ring.get_node(k) for k in keys}
moved = sum(before[k] != after[k] for k in keys)
print(f"ring:   {moved / len(keys):.1%} of keys moved")
print("load:  ", sorted(Counter(after.values()).values()))

# Naive modulo hashing: same change from 4 to 5 shards.
moved_mod = sum(hash64(k) % 4 != hash64(k) % 5 for k in keys)
print(f"modulo: {moved_mod / len(keys):.1%} of keys moved")
```

A run of this printed about 20% moved for the ring (the ideal is 1/5) and about 80% for modulo. The load line showed each of the five nodes holding roughly 18,000 to 22,000 keys. Every key that moved went *to* the new node, never between old nodes, which is exactly the property you want during a scale-out.

### Alternatives worth knowing

- **Rendezvous (highest random weight) hashing:** for each key, score every node with `hash(key, node)` and pick the highest. Minimal movement like a ring, no vnodes needed, but lookup is O(N) in the number of nodes.
- **Jump consistent hash:** a few lines of arithmetic, near-perfect balance, no memory, but nodes can only be added or removed at the end of a numbered list. Good for numbered storage buckets, not for arbitrary node churn.
- **Fixed logical partitions:** pick many more partitions than nodes (say 1,024 partitions over 8 nodes) and keep a small map of partition to node. Keys never change partition, only partitions move between nodes. Couchbase vBuckets, Redis Cluster's 16,384 hash slots and Elasticsearch's fixed primary shard count all use this idea.

## Resharding

Resharding means changing how data is split: more shards, different boundaries, or a different key. It is a live migration and the main risks are lost writes and downtime.

A common online procedure:

1. **Provision** the new shard layout.
2. **Dual write:** the application writes to both the old and the new location.
3. **Backfill:** copy existing data from old to new, usually with a snapshot plus change data capture (CDC, a stream of row changes read from the database log) to catch up.
4. **Verify:** compare row counts and checksums, or shadow-read from both and diff.
5. **Cut over reads** to the new layout, then stop the old writes.
6. **Clean up** old data once you are confident you will not roll back.

Systems with automatic splitting (range-based stores) or fixed logical partitions make this mostly a background task: moving a partition is "copy, catch up, flip the map entry". That is a strong reason to start with many logical partitions even when you have only a few nodes.

## Cross-shard queries and transactions

### Queries

Any query that does not include the shard key must ask every shard: a **scatter-gather**. The router sends the query to all shards, waits for all of them, and merges results. Two problems:

- **Tail latency:** the query is as slow as the slowest shard. With 50 shards, even a 1% chance of a slow response per shard makes a slow overall response likely (1 - 0.99^50 is about 40%).
- **Cost:** every shard does work for every query, so adding shards does not add capacity for this query type.

Ways around it:

- **Local secondary index:** each shard indexes its own rows. Writes stay cheap, reads by that attribute still scatter.
- **Global secondary index:** a separate index, itself sharded by the indexed attribute (for example, `email -> user_id`). Reads hit one index shard, but a write now touches two shards, so the index is usually updated asynchronously and can lag. DynamoDB global secondary indexes work this way.
- **Denormalise:** store the data twice, keyed both ways, and keep the copies in sync with events.
- **Send analytics elsewhere:** stream changes into a warehouse or search engine built for wide queries.

### Transactions

A transaction that touches rows on two shards needs coordination. The options:

- **Avoid it:** pick a shard key so that things that change together live together. This is by far the best option.
- **Two-phase commit (2PC):** a coordinator asks every shard to prepare, then tells them all to commit. Correct, but participants hold locks while waiting, and a coordinator crash at the wrong moment leaves them blocked until it recovers. Spanner and CockroachDB build on it with consensus-replicated participants so a single machine failure does not block.
- **Sagas:** a sequence of local transactions, each with a compensating action to undo it if a later step fails. No global locks, but intermediate states are visible. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).

## Trade-offs

| Scheme | Even load | Range scans | Adding nodes | Extra moving parts |
| --- | --- | --- | --- | --- |
| Range | Risky with monotonic keys | Excellent | Split ranges, move them | Range table |
| Hash mod N | Good | Poor | Moves most keys | None |
| Consistent hashing | Good with vnodes | Poor | Moves about 1/N of keys | Ring membership |
| Fixed logical partitions | Good | Poor (unless range-based) | Move whole partitions | Partition map |
| Directory | Whatever you choose | Depends | Move any key | Highly available directory |

## Common mistakes

- Sharding too early. A single well-indexed database with read replicas goes a long way. Shard when you have numbers that say you must.
- Using a monotonic key (timestamp, auto-increment) as a range shard key, creating a permanent hot tail.
- Using Python's built-in `hash()` or any non-stable hash for routing. Different processes then disagree on where keys live.
- Forgetting vnodes, then wondering why one node has twice the data of another.
- Ignoring the query pattern. A perfectly even shard key that forces scatter-gather on the hottest query is a bad key.
- Planning resharding as "we will figure it out later". Pick a scheme that supports moving data before you need to.

## Interview angle

Bring sharding up once your estimates show that one machine cannot hold the data or handle the write rate. State the shard key, say why it matches the main access pattern, and name how you will handle the hot key.

Likely follow-ups:

- **Why not `hash(key) % N`?** Changing N remaps about (N-1)/N of keys. Consistent hashing or fixed logical partitions move only the minimum.
- **What are virtual nodes for?** Even load across nodes, spreading a failed node's load across many peers, and weighting bigger machines.
- **How do you handle a celebrity key?** Cache it, and if writes are hot too, salt the key across several shards and merge on read.
- **How do you query by a non-shard attribute?** A global secondary index (async, may lag) or a denormalised copy keyed by that attribute.
- **How do you reshard with no downtime?** Dual write, backfill with CDC, verify, cut over reads, then retire the old layout.

## Related notes

- [Replication](07-replication.md)
- [Databases and indexes](06-databases-and-indexes.md)
- [Consistency, CAP and consensus](09-consistency-cap-and-consensus.md)
- [Caching and CDNs](05-caching-and-cdns.md)
- [Distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md)
- [URL shortener case study](../03-case-studies/01-url-shortener.md)

## Further reading

- Designing Data-Intensive Applications, Martin Kleppmann (chapter on partitioning)
- Consistent Hashing and Random Trees, Karger et al.
- Dynamo: Amazon's Highly Available Key-value Store, DeCandia et al.
- A Fast, Minimal Memory, Consistent Hash Algorithm, Lamping and Veach
