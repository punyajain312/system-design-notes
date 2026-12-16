# Replication

> Replication keeps copies of the same data on several machines so the system survives failures, serves more reads, and sits closer to users. The hard parts are deciding who accepts writes, how long copies may lag, and what happens when the machine in charge disappears.

## Why it matters

A single database server is a single point of failure: when its disk dies, your data is gone, and while it reboots, your product is down. Replication fixes that and brings three more benefits:

- **Availability:** another copy takes over when a node fails.
- **Durability:** data survives the loss of a disk, a machine or a whole datacenter.
- **Read scaling:** read-heavy workloads spread across many copies.
- **Latency:** copies in several regions serve nearby users.

Replication is different from **sharding** (splitting data so each node holds a part). Real systems usually do both: data is split into shards, and each shard is replicated. See [sharding and consistent hashing](08-sharding-and-consistent-hashing.md).

Terms: a **replica** is any node holding a copy. **Replication lag** is how far behind the latest write a replica is.

## Leader-follower replication

One replica is the **leader** (also called primary). All writes go to it. The leader records each change in its replication log and streams it to **followers** (replicas, secondaries), which apply changes in the same order. Reads can go to the leader or any follower.

```mermaid
flowchart LR
    APP["Application"] -->|"writes"| L["Leader"]
    APP -->|"reads"| F1["Follower 1"]
    APP -->|"reads"| F2["Follower 2"]
    L -->|"replication log"| F1
    L -->|"replication log"| F2
    L -->|"replication log"| F3["Follower 3 in another region"]
```

This is the default in PostgreSQL, MySQL, MongoDB replica sets and many others. It is simple because there is never a write conflict: only one node accepts writes.

### What gets shipped

- **Statement-based:** send the SQL statements. Breaks with nondeterministic functions such as `NOW()` or `RANDOM()`, so it is rarely used alone.
- **Physical log shipping:** send the write-ahead log (the low-level record of which bytes changed in which page). Exact and efficient, but leader and followers must run compatible versions of the storage engine.
- **Logical (row-based):** send "row with key 42 changed to these values". Works across versions and feeds change data capture pipelines into caches, search indexes and analytics.

### Adding a new follower

Take a consistent snapshot of the leader, copy it to the new node, then replay the log from the snapshot's position until the follower catches up. No downtime required.

## Synchronous vs asynchronous replication

| Mode | Leader acknowledges the write when | Durability | Write latency | Availability of writes |
|---|---|---|---|---|
| Synchronous | All (or the chosen) followers have the change | No loss if the leader dies | Slowest follower adds latency | A down follower can block all writes |
| Asynchronous | The leader alone has it | Recent writes lost if the leader dies before shipping them | Lowest | Followers never block writes |
| Semi-synchronous | One follower (or a quorum) has it, the rest async | Survives the loss of any one node | One extra round trip | Another follower can take the sync role |

Fully synchronous replication to every follower is rare because one slow or dead follower would stall the whole system. Common production setups are asynchronous (accepting a small loss window), semi-synchronous (one sync standby, often in another availability zone), or a consensus-based log where a write commits once a majority has it. See [consistency, CAP and consensus](09-consistency-cap-and-consensus.md).

## Replication lag and its problems

With asynchronous followers, lag is usually milliseconds, but under heavy load, long transactions or network trouble it can grow to seconds or minutes. Reading from a lagging follower causes user-visible bugs.

### Read-your-writes

A user updates their profile, the page reloads, the read hits a follower that has not applied the change, and the user sees the old profile. They assume the save failed and try again.

```mermaid
sequenceDiagram
    participant U as User
    participant L as Leader
    participant F as Follower
    U->>L: UPDATE name to Priya
    L-->>U: OK
    Note over L,F: Change still in flight to follower
    U->>F: Read my profile
    F-->>U: Old name, looks like the save failed
    L->>F: Replicate the change, too late
```

**Read-your-writes consistency** (read-after-write consistency) guarantees a user always sees their own writes. Fixes:

- Read data the user can modify from the leader (their own profile), and other data from followers.
- After a user writes, send that user's reads to the leader for a short window (for example 10 seconds or a bit more than typical lag).
- Remember the log position of the user's last write (the leader returns it), and only read from a follower that has applied at least that position; otherwise wait briefly or go to the leader.
- Across devices this is harder: the position must be stored server-side, not in one device's cookie.

### Monotonic reads

A user refreshes twice. The first read hits a nearly up-to-date follower and shows a new comment; the second hits a lagging follower and the comment vanishes. Time appears to go backwards.

**Monotonic reads** guarantee that once you have seen a value, later reads never return an older one. Fixes: pin each user to one follower (for example by hashing the user ID), falling back to another only if it fails; or track the last log position the user has seen and require replicas to be at least that current.

### Consistent prefix reads

In sharded systems, causally related writes can land on different shards with different lag. An observer might see an answer before the question. Fix: put causally related data in the same shard, or track causal dependencies explicitly.

### Monitoring lag

Track lag per follower as both time and log bytes. Alert on it, and take very lagged followers out of the read pool automatically.

## Failover and split brain

When the leader fails, a follower must be **promoted**. This is **failover**.

1. **Detect failure.** Usually a missed heartbeat timeout. Too short (a couple of seconds) and a load spike or garbage-collection pause triggers a needless failover; too long and you are down for longer.
2. **Choose a new leader.** Normally the most up-to-date follower. Agreement on the choice should come from a consensus system or a majority vote, not from one monitoring script.
3. **Reconfigure.** Clients and other followers switch to the new leader. If the old leader comes back, it must step down and become a follower.

What goes wrong:

- **Lost writes.** With async replication, writes the old leader acknowledged but never shipped are gone. If the old leader returns with them, they conflict with new writes; usually they are discarded.
- **Split brain.** Two nodes both believe they are leader and both accept writes, so data diverges. It happens when the old leader is not dead but partitioned or paused, and wakes up still thinking it is in charge.

Defenses against split brain:

- **Majority quorum for leadership.** A node may lead only while a majority of nodes agree. With 3 or 5 nodes, only one side of a partition can hold a majority. This is why clusters use odd sizes.
- **Leases.** Leadership is granted for a limited time and must be renewed; a leader that cannot renew stops accepting writes before its lease ends. This depends on reasonably well-behaved clocks.
- **Fencing tokens.** Each new leader gets a higher epoch number; storage and downstream services reject writes carrying an older epoch, so a zombie leader's writes bounce.
- **STONITH** ("shoot the other node in the head"): forcibly power off or isolate the old leader before promoting a new one.

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: leader heartbeat timeout
    Candidate --> Leader: votes from a majority
    Candidate --> Follower: another node won
    Leader --> Follower: sees higher epoch
    Leader --> Fenced: lost majority or lease expired
    Fenced --> Follower: rejoins and catches up
```

## Multi-leader replication

More than one node accepts writes, and leaders replicate to each other asynchronously. Typically there is one leader per datacenter or region.

Good for:

- **Multi-region writes:** users write to the nearby region with low latency, and a region can keep working if the link to others fails.
- **Offline clients:** each device acts as a leader while offline and syncs later (calendars, notes apps).
- **Collaborative editing:** each user's local copy accepts edits immediately.

The cost is **write conflicts**: two regions update the same record concurrently, and both accept it. Strategies:

- **Avoid conflicts:** route all writes for a given record (for example a user's account) to that record's home region. Simplest and most common.
- **Last write wins (LWW):** keep the write with the highest timestamp. Simple, but silently drops the other write, and clock skew can make the "last" write the wrong one.
- **Merge in the application:** keep both versions and resolve on read or write (show both to the user, or apply domain rules).
- **CRDTs (conflict-free replicated data types):** data structures such as counters, sets and text sequences designed so concurrent updates always merge to the same result.

Multi-leader setups also need care with auto-increment IDs (use UUIDs or per-region ranges) and with constraints such as uniqueness, which cannot be enforced across leaders synchronously.

## Leaderless replication

There is no leader. The client, or a coordinator node acting on its behalf, sends each write to all N replicas of a key and each read to several replicas. This style was popularized by Amazon's Dynamo paper and is used by Cassandra, ScyllaDB and Riak.

Each value carries a version (a timestamp or a version vector). Mechanisms that bring stale replicas up to date:

- **Read repair:** when a read sees a stale replica, it writes the newest value back to it.
- **Hinted handoff:** if a replica is down, another node temporarily holds the write with a hint and hands it over when the replica returns.
- **Anti-entropy:** a background process compares replicas, often using Merkle trees (hash trees) to find differing ranges cheaply, and syncs them.

### Quorum reads and writes

Define:

- **N:** number of replicas for each key.
- **W:** number of replicas that must acknowledge a write for it to succeed.
- **R:** number of replicas that must answer a read.

If **W + R > N**, every read set overlaps every successful write set in at least one replica, so a read sees at least one copy of the latest successful write. Pick the newest version among the answers.

### Worked example: N = 3, W = 2, R = 2

Replicas A, B, C. W + R = 4 > 3, so reads and writes overlap.

1. The cart is `1 book` at version 1 on all three replicas.
2. Replica C goes down. A client writes `2 books` at version 2. A and B acknowledge. Two acks meet W = 2, so the write succeeds. C still has version 1.
3. C comes back. A reader asks any two replicas:
   - A and B: both say version 2. Answer `2 books`.
   - A and C: versions 2 and 1. Newest wins: `2 books`. Read repair updates C.
   - B and C: same as above.
4. Every possible pair includes A or B, so no read can return only stale data.

Failure tolerance with N = 3, W = 2, R = 2: one replica can be down and both reads and writes still succeed. Two down and both fail.

Other settings:

| N | W | R | Effect |
|---|---|---|---|
| 3 | 2 | 2 | Balanced, tolerates 1 failure for reads and writes |
| 3 | 3 | 1 | Fast reads, but any single failure blocks writes |
| 3 | 1 | 3 | Fast writes, any single failure blocks reads |
| 3 | 1 | 1 | Fastest and most available, no overlap: reads can be stale (eventual consistency) |
| 5 | 3 | 3 | Tolerates 2 failures for reads and writes |

A sketch that simulates the example. It runs as-is:

```python
from __future__ import annotations
import random
from dataclasses import dataclass, field


@dataclass
class Replica:
    name: str
    up: bool = True
    data: dict[str, tuple[int, str]] = field(default_factory=dict)  # key -> (version, value)


class QuorumStore:
    def __init__(self, n: int, w: int, r: int) -> None:
        assert w + r > n, "read and write sets must overlap"
        self.replicas = [Replica(f"r{i}") for i in range(n)]
        self.w, self.r = w, r

    def write(self, key: str, value: str, version: int) -> bool:
        acks = 0
        for rep in self.replicas:                      # send to all, count acks
            if rep.up:
                rep.data[key] = (version, value)
                acks += 1
        return acks >= self.w

    def read(self, key: str) -> str | None:
        alive = [rep for rep in self.replicas if rep.up]
        if len(alive) < self.r:
            raise RuntimeError("not enough replicas for a read quorum")
        asked = random.sample(alive, self.r)
        answers = [rep.data.get(key, (0, None)) for rep in asked]
        version, value = max(answers, key=lambda a: a[0])  # newest version wins
        for rep in asked:                                  # read repair
            if rep.data.get(key, (0, None))[0] < version:
                rep.data[key] = (version, value)
        return value


store = QuorumStore(n=3, w=2, r=2)
store.write("cart:7", "1 book", version=1)
store.replicas[2].up = False                        # r2 misses the next write
print(store.write("cart:7", "2 books", version=2))  # True: 2 acks meet W=2
store.replicas[2].up = True                         # r2 is back, still stale
for _ in range(5):
    print(store.read("cart:7"))                     # always "2 books"
```

Notice a subtle flaw the sketch shares with real systems: if a write reaches only one replica, it reports failure, but that replica keeps the new value. Later reads may or may not see it.

### Why quorums are not a guarantee of strong consistency

W + R > N is necessary for reading the latest write, but not sufficient for linearizability (behaving like a single copy):

- **Concurrent writes** to the same key need a conflict rule. With last write wins, one write is silently lost.
- **Partially failed writes** are not rolled back, as noted above.
- **Sloppy quorums:** during failures, some systems accept writes on nodes outside the key's normal N replicas (hinted handoff). The read and write sets may then not overlap.
- **Read during a write:** one reader may see the new value and a later reader the old one, unless read repair completes before the read returns.

Treat quorum systems as tunable consistency, and use consensus-based systems when you need linearizable operations such as unique constraints or leader election.

## Trade-offs

| | Leader-follower | Multi-leader | Leaderless |
|---|---|---|---|
| Write path | One leader | Any leader | Any W replicas |
| Write conflicts | None | Yes, must resolve | Yes, resolve by version |
| Write availability on node failure | Pauses during failover | High | High |
| Read consistency | Strong from leader, lag on followers | Eventual between leaders | Tunable with W and R |
| Multi-region writes | High latency to the leader's region | Local latency | Local with local quorums |
| Complexity | Lowest | High | Medium to high |
| Typical use | Most transactional databases | Multi-region apps, offline sync | High-write, always-on key-value workloads |

## Common mistakes

- Reading from followers everywhere and then fighting "my change disappeared" bugs.
- Assuming async replication means no data loss on failover.
- Automatic failover without fencing, leading to split brain.
- An even number of voting nodes (2 or 4), which cannot form a majority on both sides of an even split and adds no fault tolerance over one fewer node.
- Using last write wins where every write matters, such as counters or carts.
- Believing replication is a backup. A bad `DELETE` replicates instantly; you still need point-in-time backups.
- Not monitoring replication lag.

## Interview angle

When you draw a database, say how it is replicated and what that implies: "PostgreSQL with one leader and two async followers in other zones, reads for other users' data go to followers, a user's own data is read from the leader for read-your-writes, and failover is automated with fencing."

Likely follow-ups:

- **"What happens if the leader dies?"** Detection by heartbeat timeout, promotion of the most up-to-date follower by majority agreement, clients redirected. With async replication, the last few writes may be lost.
- **"How do you prevent split brain?"** Majority quorum for leadership, leases, and fencing tokens that make storage reject writes from an old leader.
- **"A user does not see their own update. Why and how to fix?"** Replication lag on a follower. Read own data from the leader, route to the leader briefly after a write, or wait for a follower that has the write's log position.
- **"Explain W + R > N."** With N copies, a write succeeds on W and a read asks R; if W + R > N the sets overlap, so the read includes at least one up-to-date copy.
- **"When would you choose multi-leader?"** Multi-region apps needing local write latency or offline clients, accepting conflict resolution complexity.

## Related notes

- [Databases and indexes](06-databases-and-indexes.md)
- [Sharding and consistent hashing](08-sharding-and-consistent-hashing.md)
- [Consistency, CAP and consensus](09-consistency-cap-and-consensus.md)
- [Reliability patterns](11-reliability-patterns.md)
- [Distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md)
- [File storage and sync](../03-case-studies/07-file-storage-and-sync.md)
