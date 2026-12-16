# System design interview cheat sheet

> Read this in the ten minutes before the interview. Every line points to a deeper note if you need it.

## The framework (45 to 60 minutes)

| Step | Time | What you produce |
|---|---|---|
| 1. Clarify requirements | 5 min | Three to five core features, explicit non-goals, who the users are |
| 2. Non-functional requirements | 3 min | Scale, latency target, availability, consistency needs, durability |
| 3. Estimate | 3 to 5 min | QPS (average and peak), storage per year, bandwidth, read/write ratio |
| 4. API and data model | 5 min | Main endpoints, core entities, access patterns that drive the schema |
| 5. High-level design | 10 min | Boxes and arrows covering every core feature end to end |
| 6. Deep dives | 15 min | Two or three hardest parts: bottleneck, consistency, hot keys, failure |
| 7. Wrap up | 3 min | Trade-offs made, what breaks first at 10x, what you would monitor |

Details: [how to approach system design](../01-fundamentals/01-how-to-approach-system-design.md).

## Questions to ask

- Who uses it, and how? Mobile, web, other services, internal staff?
- Which features are in scope for this session? What is explicitly out?
- How many daily active users? Requests per user per day? Peak versus average?
- Read-heavy or write-heavy? Roughly what ratio?
- How fresh must reads be? Is it acceptable for a user to see stale data for a few seconds?
- What latency is acceptable for the main path (for example p99 under 200 ms)?
- What happens if we lose data? Is it money, messages, or likes?
- Global or single region? Any data residency rules?
- Size of the objects involved (text, images, video)? How long do we keep them?
- Any existing infrastructure or constraints I should design around?

## Numbers to remember (orders of magnitude, estimates)

| Operation | Rough latency |
|---|---|
| CPU L1 cache reference | ~1 ns |
| Main memory reference | ~100 ns |
| SSD random read | ~100 us |
| Read 1 MB sequentially from SSD | ~1 ms |
| Round trip within one datacenter | ~0.5 ms |
| HDD seek | ~10 ms |
| Round trip across a continent | ~50 to 100 ms |
| Round trip between continents | ~100 to 200 ms |

| Conversion | Value |
|---|---|
| Seconds per day | 86,400, call it 10^5 |
| 1 million requests per day | ~12 per second |
| 100 million requests per day | ~1,200 per second |
| Peak vs average | Assume 2x to 3x unless told otherwise |
| 1 KB x 1 million | 1 GB |
| 1 MB x 1 million | 1 TB |
| 2^10 / 2^20 / 2^30 / 2^40 | KB / MB / GB / TB (thousand / million / billion / trillion) |

| Availability | Downtime per year | Downtime per month |
|---|---|---|
| 99.9% (three nines) | ~8.8 hours | ~44 minutes |
| 99.99% (four nines) | ~53 minutes | ~4.4 minutes |
| 99.999% (five nines) | ~5.3 minutes | ~26 seconds |

Rough single-node capacities to sanity-check a design (estimates; they vary hugely with hardware and query shape): a relational database on a good server serves thousands to tens of thousands of simple queries per second; an in-memory cache node serves on the order of 100,000 simple operations per second; one app server handles hundreds to a few thousand requests per second depending on work per request.

More in [back-of-the-envelope estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md).

## Which tool when

| Need | Reach for | Example | Watch out for |
|---|---|---|---|
| Fast reads of hot data | Cache (Redis, Memcached), cache-aside | User profile, session, feed page | Invalidation, stampedes, stale reads |
| Decouple producer from slow work | Queue (SQS-style, RabbitMQ) | Send email, resize image | At-least-once delivery, poison messages |
| Ordered, replayable event log | Stream (Kafka-style log) | Activity events, CDC, analytics pipeline | Partition key choice, consumer lag |
| Transactions, joins, constraints | SQL database (Postgres, MySQL) | Orders, payments, inventory | Write scaling needs sharding |
| Huge scale, simple key access | NoSQL: key-value or wide-column | Chat messages by conversation, time series | Model by query; limited joins and transactions |
| Flexible documents | Document store | Product catalogue with varying attributes | Cross-document consistency |
| Full-text search, filters, ranking | Search index (Elasticsearch, OpenSearch) | Product search, log search | Not a source of truth; async indexing lag |
| Large files | Blob or object store (S3-style) | Images, video, backups | Use pre-signed URLs; metadata lives elsewhere |
| Static and media delivery | CDN | Images, JS bundles, video segments | Cache keys, purge strategy |
| Semantic similarity | Vector index | RAG retrieval, recommendations | Approximate results, re-embedding on model change |
| Coordination, leader election | Consensus store (etcd, ZooKeeper) | Locks, config, membership | Small data only; not a general database |

## Standard building blocks

```mermaid
flowchart LR
    U["Clients"] --> CDN["CDN (static, media)"]
    U --> LB["Load balancer"]
    LB --> GW["API gateway (auth, rate limit)"]
    GW --> S["Stateless services"]
    S --> C["Cache"]
    S --> DB["Primary database"]
    DB --> RR["Read replicas"]
    S --> Q["Queue or stream"]
    Q --> W["Workers"]
    W --> BS["Blob store"]
    W --> SI["Search index"]
    W --> N["Notifications"]
```

Start from this shape, then remove what the problem does not need and zoom into what it does.

## Trade-offs worth naming

| Trade-off | One side | Other side |
|---|---|---|
| Consistency vs availability | Strong reads, refuse writes during a partition | Always answer, reconcile later |
| Latency vs consistency | Read from nearest replica | Read from the leader |
| Push vs pull (fan-out on write vs read) | Fast reads, expensive writes for big accounts | Cheap writes, slow reads |
| SQL vs NoSQL | Transactions, flexible queries | Horizontal scale, predictable access patterns |
| Sync vs async | Simple, immediate result | Resilient, smooths spikes, eventual |
| Cache vs no cache | Lower latency and DB load | Staleness, invalidation complexity |
| Normalise vs denormalise | One source of truth | Faster reads, duplicated writes |
| Monolith vs microservices | Simple deploys and debugging | Independent scaling and team autonomy |
| Exactly-once vs at-least-once | Ideal semantics, rarely truly available | Duplicates plus idempotent consumers |
| Build vs buy (managed service) | Control, possibly cheaper at scale | Speed, less operational work |

## Things to always cover

- **Single points of failure:** every box has at least two instances or a failover story.
- **Hot keys and hot partitions:** celebrity users, viral posts, popular products.
- **Idempotency:** retries happen; say how duplicates are absorbed. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Timeouts, retries with backoff and jitter, circuit breakers:** see [reliability patterns](../01-fundamentals/11-reliability-patterns.md).
- **Data growth:** retention, archival, sharding key. See [sharding](../01-fundamentals/08-sharding-and-consistent-hashing.md).
- **Observability:** the three or four metrics you would alert on. See [observability](../01-fundamentals/12-observability.md).
- **Security:** authentication at the edge, authorization per resource, secrets, PII. See [security](../01-fundamentals/13-security-authn-and-authz.md).

## Red flags to avoid

- Drawing boxes before asking a single question.
- Naming technologies ("Kafka, Cassandra, Kubernetes") without saying what problem each solves.
- Ignoring the numbers you estimated when choosing components.
- Designing for a billion users when the requirement is ten thousand.
- One giant database that does everything, with no thought about how it scales.
- Saying "we will use a cache" without stating what is cached, the key, the TTL and how it is invalidated.
- Hand-waving consistency: "it will be eventually consistent" with no idea how long or what users see.
- Defending a choice after the interviewer points out a flaw. Acknowledge it and adapt.
- Going silent. Think out loud, even when unsure.
- Spending 20 minutes on one component and never finishing the end-to-end flow.

## Phrases for stating trade-offs

- "I'm choosing X over Y because our access pattern is mostly Z. If that changes, I'd revisit."
- "This gives us A at the cost of B. Given the requirement for C, I think that's the right side of the trade."
- "For the first version I'd keep this simple with X; the next bottleneck at 10x would be Y, and I'd address it with Z."
- "There are two reasonable options here. Let me compare them on latency, cost and operational complexity."
- "I'm assuming eventual consistency is fine for this feed. If the product needs read-your-writes, I'd route a user's reads to the leader for a short window after they post."
- "The risk with this design is X. I'd mitigate it with Y and monitor Z to know if it's happening."
- "I don't know the exact number, but the order of magnitude is roughly X, which means Y."

## LLM system quick reminders

- Retrieval quality usually matters more than the model: chunking, hybrid search and a reranker. See [RAG systems](../04-llm-systems/04-rag-systems.md).
- Name the costs: tokens in and out, latency to first token, and caching options. See [cost, latency and caching](../04-llm-systems/09-cost-latency-and-caching.md).
- Treat model output as untrusted input: validate structure, guard tools, defend against prompt injection. See [guardrails](../04-llm-systems/08-guardrails-and-safety.md).
- Say how you will evaluate quality before and after launch. See [evaluation](../04-llm-systems/07-evaluation-and-observability.md).

## Related notes

- [Glossary](glossary.md)
- [How to approach system design](../01-fundamentals/01-how-to-approach-system-design.md)
- [Back-of-the-envelope estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md)
- [Caching and CDNs](../01-fundamentals/05-caching-and-cdns.md)
- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
