# Consistency, CAP and consensus

> Once data lives on several machines, "what value does a read return?" has more than one possible answer. Consistency models name those answers, CAP and PACELC describe what you give up for each, and consensus algorithms such as Raft are how machines agree on one answer despite failures.

## Why it matters

Every replicated or sharded system (see [replication](07-replication.md) and [sharding](08-sharding-and-consistent-hashing.md)) has to decide what happens when copies disagree. A bank balance, a seat reservation and a "likes" counter need very different answers. If you cannot say which guarantee your design gives, you cannot say whether it is correct.

Consensus is the machinery underneath many things you already use: Kubernetes stores its state in etcd (Raft), Kafka's KRaft mode elects controllers with Raft, and distributed SQL databases such as CockroachDB and Spanner replicate each range with Raft or Paxos.

## Consistency models in plain words

A **consistency model** is a promise about which values reads may return, given the writes that happened. From strongest to weakest:

### Linearizable

The system behaves as if there is a single copy of the data and every operation takes effect at one instant between its start and its end. Once any client has seen a write, every later read by anyone sees it too.

Example: a username registry. If Alice's request to claim `@alice` returned success, Bob's request a moment later must see the name as taken. Linearizability is what you need for locks, leader election, unique constraints and account balances.

### Sequential

All clients see all operations in the same order, and each client's own operations appear in the order it issued them. But that agreed order does not have to match real time: a read might return a value that is a little stale as long as everyone agrees on the sequence.

### Causal

Operations that are causally related (one could have influenced the other) are seen in the same order by everyone. Unrelated, concurrent operations may be seen in different orders by different clients.

Example: in a comment thread, a reply must never appear before the comment it replies to. Two unrelated comments posted at the same time may appear in either order.

### Eventual

If writes stop, all replicas eventually converge to the same value. Before that, reads can return anything that was written at some point, including older values after newer ones. DNS and most caches behave this way.

### Session guarantees

Between causal and eventual sit practical promises scoped to one user's session:

- **Read your writes:** after you update your profile, you see the update.
- **Monotonic reads:** once you have seen a value, you never see an older one.
- **Consistent prefix:** you see writes in an order that makes sense (no answer before its question).

These are often enough for user-facing features and much cheaper than linearizability. A typical implementation is to route a user's reads to the leader for a few seconds after they write, or to track the log position they last saw.

| Model | Promise | Typical cost | Example uses |
| --- | --- | --- | --- |
| Linearizable | One copy, real-time order | Coordination on every op, higher latency | Locks, leader election, balances |
| Sequential | One global order, may lag real time | Ordering through a single sequencer | Replicated logs |
| Causal | Cause before effect | Track dependencies (vector clocks) | Comments, chat, collaborative apps |
| Read your writes | You see your own writes | Sticky routing or version tracking | Profile edits, settings |
| Eventual | Converges if writes stop | Cheapest, highest availability | Counters, caches, DNS |

## CAP, stated correctly

The **CAP theorem** concerns three properties:

- **Consistency (C):** here it specifically means linearizability.
- **Availability (A):** every request to a non-failed node gets a non-error response.
- **Partition tolerance (P):** the system keeps working when the network drops or delays messages between nodes.

The popular phrase "pick two of three" is misleading. Networks do partition, so P is not optional. The real statement is:

**During a network partition, you must choose between consistency and availability.**

- A **CP** system refuses some requests (returns errors or times out) on the minority side so it never returns stale or conflicting data. etcd, ZooKeeper and a Raft-replicated database behave this way.
- An **AP** system keeps answering on both sides of the partition and reconciles later, accepting that reads may be stale and writes may conflict. Cassandra and DynamoDB with default settings lean this way.

When there is no partition, CAP says nothing. That is where PACELC comes in.

### PACELC

**If there is a Partition, choose Availability or Consistency. Else (normal operation), choose Latency or Consistency.**

Even with a healthy network, strong consistency costs round trips: a write must reach a majority before it is acknowledged, and a linearizable read must confirm it is talking to the current leader. So systems are usually described as one of:

- **PA/EL:** available under partition, low latency normally (Cassandra, DynamoDB defaults).
- **PC/EC:** consistent in both cases, paying latency (Spanner, etcd, CockroachDB).

Many systems let you choose per request, which is often the most useful answer in an interview.

## Quorums

With **N** replicas, a write is acknowledged once **W** replicas confirm it, and a read queries **R** replicas and takes the newest value. If **R + W > N**, every read set overlaps every write set in at least one replica, so a read sees the latest acknowledged write.

| N | W | R | Behaviour |
| --- | --- | --- | --- |
| 3 | 2 | 2 | Overlap guaranteed, tolerates one slow or dead node for both reads and writes |
| 3 | 3 | 1 | Fast reads, but any one dead node blocks writes |
| 3 | 1 | 1 | Fastest, no overlap, reads may be stale |
| 5 | 3 | 3 | Tolerates two failed nodes |

Caveats that interviewers like to probe:

- Quorum overlap alone does not give linearizability. Concurrent writes, partial write failures and clock-based conflict resolution ("last write wins") can still produce anomalies.
- **Sloppy quorums** (writing to any reachable nodes, then handing data back later via **hinted handoff**) improve availability but break the overlap guarantee.
- Replicas that missed writes must be repaired: **read repair** (fix stale replicas noticed during a read) and **anti-entropy** (background comparison, often with Merkle trees, see [data structures for scale](14-data-structures-for-scale.md)).

## Consensus

### Why you need it

**Consensus** means getting several nodes to agree on a value, or a sequence of values, such that once decided, the decision never changes, even if some nodes crash and messages are delayed.

You need it whenever "exactly one" matters: one leader, one owner of a lock, one order of operations in a replicated log. Without it, a network blip can produce two leaders that both accept writes (**split brain**).

Consensus algorithms need a **majority** (a quorum of more than half) to make progress. A cluster of 2f+1 nodes survives f failures: 3 nodes survive 1, 5 survive 2. Even sizes add cost without adding fault tolerance (4 nodes still survive only 1).

### Raft, step by step

Raft was designed to be easier to understand than Paxos while giving the same guarantees. It manages a **replicated log**: an ordered list of commands that every node applies to its own copy of a state machine (for example, a key-value store). If all nodes apply the same commands in the same order, they end up in the same state.

**Roles.** Each node is a **follower**, a **candidate** or the **leader**. In normal operation there is one leader and the rest are followers. Clients talk to the leader.

**Terms.** Time is divided into numbered **terms**. Each term starts with an election and has at most one leader. Every message carries the sender's term. If a node sees a higher term than its own, it adopts that term and becomes a follower. A node rejects messages from older terms. Terms act as a logical clock that exposes stale leaders.

```mermaid
stateDiagram-v2
    state "Follower" as Follower
    state "Candidate" as Candidate
    state "Leader" as Leader
    [*] --> Follower
    Follower --> Candidate : election timeout, no heartbeat
    Candidate --> Candidate : timeout, split vote, new term
    Candidate --> Leader : votes from a majority
    Candidate --> Follower : sees current leader or higher term
    Leader --> Follower : sees a higher term
```

**Step 1: leader election.**

1. The leader sends periodic **heartbeats** (empty AppendEntries messages). A follower that hears nothing for its **election timeout** assumes the leader is dead.
2. It increments its term, becomes a candidate, votes for itself and sends **RequestVote** to all other nodes.
3. Each node grants at most one vote per term, first come first served, and only if the candidate's log is at least as up to date as its own (compared by the term of the last entry, then by length). This rule guarantees that a new leader already has every committed entry.
4. A candidate with votes from a majority becomes leader and starts sending heartbeats.
5. If the vote splits, nobody wins, the term times out and a new election begins. Election timeouts are **randomised** (the paper suggests 150 to 300 ms) so that one node usually times out first and wins cleanly.

**Step 2: log replication.**

1. A client sends a command to the leader. The leader appends it to its own log with the current term.
2. The leader sends **AppendEntries** to each follower containing the new entries plus the index and term of the entry just before them.
3. A follower accepts only if its log has a matching entry at that previous position. If not, it rejects, and the leader retries with an earlier position until the logs match, then overwrites the follower's conflicting suffix. This **consistency check** keeps all logs identical up to any matching point.

**Step 3: commit.**

1. Once an entry is stored on a majority of nodes, the leader marks it **committed** and advances its **commit index** (the highest committed log position).
2. The leader applies committed entries to its state machine and replies to the client.
3. Followers learn the commit index from the next AppendEntries and apply entries up to it.

One subtle rule: a leader only counts replicas to commit entries from its **own term**. Older entries become committed indirectly when a newer entry after them commits. This avoids a known edge case where an entry on a majority could still be overwritten.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower1
    participant F2 as Follower2
    C->>L: SET x = 5
    L->>L: append entry (term 3, index 7)
    L->>F1: AppendEntries(prev 3/6, entry 7)
    L->>F2: AppendEntries(prev 3/6, entry 7)
    F1-->>L: success
    Note over L: stored on 2 of 3 nodes, commit index = 7
    L->>L: apply to state machine
    L-->>C: OK
    F2-->>L: success (late, still fine)
    L->>F1: next heartbeat carries commit index 7
```

**Reads.** A read served from the leader's memory could be stale if that leader was just deposed and does not know it yet. Linearizable reads either go through the log, or the leader first confirms it still has a majority (a heartbeat round, called a read index), or it relies on a time-based **lease**, which assumes bounded clock drift.

## Leader election and fencing tokens

Many systems do not run Raft themselves. Instead they elect a leader through a coordination service such as etcd or ZooKeeper: whoever creates a key with a lease (a TTL renewed by heartbeats) is leader until the lease expires.

The danger is a leader that pauses (a long garbage collection pause, a VM migration) past its lease, while a new leader is elected. When the old one wakes up it still believes it is leader and writes to shared storage. Both write. Data is corrupted.

The fix is a **fencing token**: a number that increases every time leadership (or a lock) is granted. The holder sends its token with every write, and the storage rejects any token lower than the highest it has already seen.

```python
class FencedStorage:
    """The resource being protected enforces fencing, not the lock holder."""

    def __init__(self) -> None:
        self.highest_token = 0
        self.data: dict = {}

    def write(self, token: int, key: str, value: str) -> bool:
        if token < self.highest_token:
            return False  # a newer leader exists, reject the stale one
        self.highest_token = token
        self.data[key] = value
        return True


store = FencedStorage()
print(store.write(33, "config", "v1"))  # old leader, token 33: True
print(store.write(34, "config", "v2"))  # new leader, token 34: True
print(store.write(33, "config", "v3"))  # old leader wakes up: False
```

In etcd the key's revision number works as a fencing token. ZooKeeper offers the znode's version or the zxid. The important point: the check must happen at the resource, because the stale leader cannot know it is stale.

## Gossip for membership

Consensus is expensive and needs a majority. For questions like "which nodes are alive?" in a large cluster, an eventually consistent answer is fine, and **gossip** provides it cheaply.

How it works: every second or so, each node picks a few random peers and exchanges its view of the cluster (node, heartbeat counter, status). Information spreads like an epidemic: after about log N rounds, nearly every node has heard. With 1,000 nodes that is roughly 10 rounds.

- **Failure detection:** if a node's heartbeat counter has not increased for a while, it is suspected. SWIM-style protocols ask a few other nodes to probe the suspect indirectly before declaring it dead, which cuts false alarms from one flaky link. Cassandra uses a **phi accrual detector** that outputs a suspicion level based on the history of heartbeat arrival times, rather than a fixed timeout.
- **Used by:** Cassandra (membership and schema), Consul and Serf (SWIM), Redis Cluster (cluster bus).
- **Trade-off:** no single point of failure and constant per-node load, but convergence is probabilistic and views can briefly disagree.

## Vector clocks, briefly

Wall clocks on different machines drift, so timestamps cannot reliably tell you which of two writes happened first. A **vector clock** is a map from node ID to counter attached to each version of a value. A node increments its own entry when it writes. Comparing two clocks tells you whether one version descends from the other or whether they are **concurrent** (a real conflict).

```python
def compare(a: dict, b: dict) -> str:
    nodes = set(a) | set(b)
    a_le_b = all(a.get(n, 0) <= b.get(n, 0) for n in nodes)
    b_le_a = all(b.get(n, 0) <= a.get(n, 0) for n in nodes)
    if a_le_b and b_le_a:
        return "equal"
    if a_le_b:
        return "a happened before b"
    if b_le_a:
        return "b happened before a"
    return "concurrent: conflict to resolve"


print(compare({"A": 2, "B": 1}, {"A": 2, "B": 2}))  # a happened before b
print(compare({"A": 3, "B": 1}, {"A": 2, "B": 2}))  # concurrent
```

On a conflict, the system keeps both versions (siblings) and lets the application or a merge rule decide, or uses a **CRDT** (conflict-free replicated data type) that merges automatically. Many systems simplify to "last write wins" by timestamp, which silently drops one of the concurrent writes.

## Trade-offs

| Choice | You gain | You pay |
| --- | --- | --- |
| Linearizable (consensus) | Simple reasoning, no conflicts | Majority round trip per write, unavailable on minority side |
| Causal or session guarantees | Intuitive UX at lower cost | More metadata, harder to implement correctly |
| Eventual (AP) | Availability and low latency everywhere | Conflict handling, stale reads |
| Raft or Paxos cluster of 3 | Survives 1 failure | Writes need 2 of 3 |
| Raft or Paxos cluster of 5 | Survives 2 failures | Slower writes, more machines |
| Gossip membership | Scales to thousands of nodes | Views briefly inconsistent |

## Common mistakes

- Saying "CA system". In a distributed system you cannot opt out of partitions, only out of being distributed.
- Treating CAP consistency and ACID consistency as the same thing. ACID's C is about application invariants, CAP's C is linearizability.
- Running consensus with 2 or 4 nodes. Use 3 or 5.
- Relying on a lock or lease without fencing, assuming a paused process will notice it lost the lock.
- Using wall-clock timestamps to order writes across machines.
- Assuming R + W > N makes everything linearizable, including with sloppy quorums.
- Putting consensus on the hot path of every request when only metadata (leadership, config) needs it.

## Interview angle

Use precise words: "this needs linearizable writes, so I will keep it in a Raft-replicated store, while the feed can be eventually consistent." Then say what users see during a partition.

Likely follow-ups:

- **Is your system CP or AP?** Answer per feature. Payments and inventory CP, feeds and counters AP.
- **How does Raft avoid two leaders?** One vote per node per term and a majority requirement. Two majorities always overlap, so two leaders in the same term are impossible. An old leader from an earlier term is ignored once anyone sees the higher term.
- **When is a Raft entry committed?** When the leader of the entry's term has stored it on a majority. It is then never lost.
- **Why randomised election timeouts?** So candidates rarely start elections at the same moment and split the vote.
- **What is a fencing token for?** To stop a paused former leader or lock holder from writing after it lost its role, enforced by the storage.

## Related notes

- [Replication](07-replication.md)
- [Sharding and consistent hashing](08-sharding-and-consistent-hashing.md)
- [Data structures for scale](14-data-structures-for-scale.md)
- [Distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md)
- [Distributed job scheduler case study](../03-case-studies/09-distributed-job-scheduler.md)
- [Payment system case study](../03-case-studies/06-payment-system.md)

## Further reading

- In Search of an Understandable Consensus Algorithm, Diego Ongaro and John Ousterhout
- Designing Data-Intensive Applications, Martin Kleppmann (chapters on replication and consistency)
- Consistency Tradeoffs in Modern Distributed Database System Design, Daniel Abadi
- Paxos Made Simple, Leslie Lamport
- SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol, Das et al.
