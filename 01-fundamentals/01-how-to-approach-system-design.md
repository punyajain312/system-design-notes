# How to approach system design

> System design is the practice of turning a fuzzy problem into a concrete set of components, data flows and trade-offs. A repeatable framework keeps you from jumping straight to boxes and arrows before you know what you are building and how big it has to be.

## Why it matters

Open-ended design questions punish two habits: designing before understanding, and listing technologies without saying why. In an interview you have about 45 minutes and the interviewer is grading your process as much as your answer. At work, the same process prevents months spent building the wrong thing at the wrong scale.

A framework gives you three things:

- **Coverage.** You will not forget the requirement that changes everything (for example "must work offline" or "money is involved").
- **Pacing.** You spend time where the hard problems are instead of polishing the obvious parts.
- **A shared language.** Requirements, estimates and trade-offs are what senior engineers and interviewers expect to hear.

## The framework at a glance

```mermaid
flowchart TD
    A["Step 1: Clarify requirements"] --> B["Step 2: Estimate scale"]
    B --> C["Step 3: Define the API"]
    C --> D["Step 4: Sketch the data model"]
    D --> E["Step 5: High-level design"]
    E --> F["Step 6: Deep dives"]
    F --> G["Step 7: Bottlenecks and failure modes"]
    G --> H["Step 8: Trade-offs and wrap-up"]
    F -->|"new constraint found"| A
```

The arrow back from deep dives to requirements is deliberate. Good designers loop: a deep dive often exposes a question you should have asked earlier, and saying "this changes my assumption about X" out loud is a strength, not a weakness.

## Step 1: Clarify requirements

Requirements come in two kinds.

**Functional requirements** describe what the system does: "users can post a photo", "users see a feed of people they follow". Write them as short verbs. Then pick the 2 to 4 that matter most and say explicitly which ones are out of scope.

**Non-functional requirements** describe how well it must do it. These drive almost every architectural choice:

| Property | Question to pin it down | Why it changes the design |
|---|---|---|
| Scale | How many daily active users (DAU)? Requests per user? | Decides single box vs distributed system |
| Latency | What response time at the 99th percentile (p99)? | Decides caching, precomputation, geography |
| Availability | How much downtime is acceptable per year? | Decides replication, multi-region, failover |
| Consistency | Is it fine if a user briefly sees stale data? | Decides sync vs async replication, cache strategy |
| Durability | Can we ever lose an accepted write? | Decides fsync, replication factor, backups |
| Read/write ratio | Mostly reads or mostly writes? | Decides caches and read replicas vs write-optimized storage |
| Data size | How much data per item and in total? | Decides storage engine and sharding |
| Security and compliance | PII, payments, data residency? | Decides encryption, audit logs, region placement |

Availability is often given as "nines". 99.9% allows about 8.8 hours of downtime a year; 99.99% allows about 53 minutes; 99.999% about 5 minutes. Each extra nine usually costs a large jump in complexity.

### Questions to ask the interviewer

Ask a handful, not twenty. Pick the ones whose answers would change your design.

- Who are the users and how do they use it (mobile, web, internal service)?
- What are the core features for this session? What can we leave out?
- How many users, and how many requests does a typical user make per day?
- Is the traffic spiky (sales events, live sports) or smooth?
- What latency is acceptable for the main read path and the main write path?
- Is stale data acceptable? For how long?
- Can we ever lose data? Is money or legal record-keeping involved?
- Is it global or single-region?
- Are there existing systems we must integrate with?
- How long do we keep data?

If the interviewer says "you decide", state an assumption and move on: "I will assume 10 million DAU and that a few seconds of staleness in the feed is fine."

## Step 2: Estimate scale

Do a quick back-of-the-envelope pass to answer: does this fit on one machine, or do we need to shard? Is it read-heavy or write-heavy? Will storage be gigabytes or petabytes? Compute:

- Average and peak queries per second (QPS) for reads and writes.
- Storage per day and per year.
- Bandwidth in and out.
- Memory for the hot data set if you plan to cache it.

Round aggressively. The goal is the order of magnitude, not three significant figures. See [back-of-the-envelope estimation](02-back-of-the-envelope-estimation.md) for the method and numbers.

Tell the interviewer what each number means for the design: "50,000 read QPS at peak is too much for one database, so we need a cache and read replicas."

## Step 3: Define the API

List the main operations as endpoints or RPCs with inputs and outputs. This forces precision about what the system actually exposes.

```text
POST /v1/scores            body: {player_id, game_id, score}      -> 202 Accepted
GET  /v1/leaderboards/{game_id}?limit=100                          -> top N entries
GET  /v1/leaderboards/{game_id}/players/{player_id}                -> rank and score
```

Mention the details that matter at scale: pagination with cursors, idempotency keys on writes that might be retried, authentication, and rate limits. See [networking, APIs and protocols](03-networking-apis-and-protocols.md).

## Step 4: Sketch the data model

Name the main entities, their key fields, and the access patterns. Access patterns decide the storage choice more than the entities do.

- Which queries are on the hot path?
- What is the primary key, and what do you look things up by?
- Which data needs transactions across rows?
- Which data grows without bound?

Then pick storage and say why: "Scores are a simple key-value write with a ranking query, so a sorted-set in an in-memory store fits; the durable history goes to a relational table." See [databases and indexes](06-databases-and-indexes.md).

## Step 5: High-level design

Draw the minimum set of boxes that satisfies the functional requirements end to end: clients, load balancer, services, storage, caches, queues. Walk one read request and one write request through the diagram.

Start simple. A single service and a single database that work are better than ten microservices whose purpose you cannot explain. Then evolve the design to meet the non-functional requirements you wrote down.

## Step 6: Deep dives

Pick the two or three hardest parts and go deep. Usually these are:

- The component that carries the most load (often the read path).
- The part where correctness is subtle (counters, money, ordering, deduplication).
- The data that does not fit on one machine (sharding scheme, hot keys).

The interviewer may steer you. If they do, follow. If they do not, say which parts you think are hardest and why, then pick one.

## Step 7: Bottlenecks and failure modes

Walk through what breaks:

- **Single points of failure.** What happens if this node dies? Is there a replica, and who promotes it?
- **Hot spots.** A celebrity user, a viral item, a popular shard.
- **Overload.** What happens at 10x traffic? Do we shed load, queue, or fall over?
- **Dependencies.** What if the cache is cold, or the payment provider is slow?
- **Data loss.** Where could an acknowledged write disappear?

Name the mitigation for each: replication, rate limiting, circuit breakers, retries with backoff, queues, graceful degradation. See [reliability patterns](11-reliability-patterns.md).

## Step 8: Trade-offs and wrap-up

Every choice has a cost. Saying it out loud is what separates a senior answer from a list of buzzwords:

- "I chose async replication, so a leader crash can lose the last second of writes. For scores that is acceptable."
- "Fan-out on write makes reads fast but makes posting by celebrities expensive, so I would use a hybrid."

In the last two minutes, summarize: the requirements, the core design, the main trade-offs, and what you would do next with more time (monitoring, multi-region, cost).

## A 45-minute time plan

| Minutes | Phase | Output on the whiteboard |
|---|---|---|
| 0 to 5 | Requirements | Functional list, non-functional list, out-of-scope list |
| 5 to 10 | Estimation | QPS (avg, peak), storage, bandwidth, one-line conclusions |
| 10 to 15 | API and data model | 3 to 5 endpoints, main tables or keys |
| 15 to 25 | High-level design | Diagram with a read path and a write path |
| 25 to 38 | Deep dives | 2 or 3 components explored in detail |
| 38 to 43 | Bottlenecks and failures | Single points of failure, hot spots, mitigations |
| 43 to 45 | Wrap-up | Summary, trade-offs, future work |

Treat this as a budget, not a script. If the interviewer wants to spend 20 minutes on one deep dive, that is the signal of what they are grading.

## Worked mini-example: a game leaderboard

**Prompt:** "Design a real-time leaderboard for a mobile game."

**Clarify.** Questions and assumed answers:

- Global leaderboard or per game mode? Assume per game, a few hundred games.
- How many players? Assume 20 million DAU.
- How often do scores change? Assume each player finishes 10 matches a day.
- Must ranks be exact and real-time? Top 100 exact and within a second; a player's own rank can lag a few seconds.

Functional: submit a score, view top 100, view my rank. Out of scope: friends leaderboards, anti-cheat.
Non-functional: p99 read under 100 ms, high availability, losing a few seconds of score updates in a crash is acceptable because the match service keeps the authoritative result.

**Estimate.**

- Writes: 20M players x 10 matches = 200M score updates per day. 200M / ~100,000 seconds per day = ~2,000 writes per second on average. Assume peak is 3x: ~6,000 per second.
- Reads: assume each player checks the board 5 times a day: 100M reads per day, ~1,000 per second average, ~3,000 at peak.
- Memory: one entry per player per game is roughly a player ID (8 bytes) plus a score (8 bytes) plus structure overhead; call it ~100 bytes. If 100M distinct (player, game) pairs exist, that is ~10 GB. It fits in memory on a few machines.

**API.** The three endpoints from Step 3.

**Data model.** One in-memory sorted set per game keyed by `leaderboard:{game_id}`, member = player ID, score = best score. A sorted set (implemented as a skip list plus a hash map) gives O(log n) updates and O(log n + k) range reads, which is exactly "update score" and "top k". The durable record of every match lives in a relational table `match_results(match_id, game_id, player_id, score, finished_at)`.

**High-level design.**

```mermaid
flowchart LR
    C["Game client"] --> LB["Load balancer"]
    LB --> API["Leaderboard API (stateless)"]
    MS["Match service"] --> Q["Queue of finished matches"]
    Q --> W["Score worker"]
    W --> DB[("Results database")]
    W --> Z["Sorted sets in memory store"]
    API --> Z
```

The match service publishes results to a queue. A worker writes them durably and updates the sorted set only if the new score is higher. The API reads the top 100 and a player's rank straight from the sorted set.

**Deep dives.**

- *Hot key:* one very popular game makes one sorted set hot. Reads of the top 100 can be cached for one second in the API layer, which turns thousands of reads into one per second per API server.
- *Big games:* if one game has hundreds of millions of players, split players into score buckets across shards and compute global rank as "players in higher buckets + rank inside my bucket".
- *Recovery:* if the in-memory store loses data, rebuild the sorted sets from the results database. That is why the database, not the cache, is the source of truth.

**Trade-offs.** In-memory ranking is fast but costs RAM and needs a rebuild path. Updating through a queue adds a second of delay but absorbs spikes and lets the worker retry safely; the worker must be idempotent (keyed by `match_id`) because queues can deliver the same message twice.

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Ask many questions | Fewer wrong assumptions | Eats into design time |
| Detailed estimation | Justifies architecture | Can become arithmetic theatre |
| Start with a simple design | Clear, correct baseline | May look naive if you never evolve it |
| Go deep on one component | Shows real expertise | Risk of leaving the design incomplete |
| Name specific products | Sounds concrete | Invites questions you may not be able to answer |

## Common mistakes

- Drawing boxes in the first minute, before requirements and scale are clear.
- Treating non-functional requirements as an afterthought; they decide the architecture.
- Estimating without drawing a conclusion. Every number should lead to a design decision.
- Naming technologies instead of capabilities ("Kafka" instead of "a durable, replayable log").
- Designing for Google scale when the stated load fits in one Postgres instance.
- Ignoring failure: no answer to "what if this node dies?"
- Talking for ten minutes without checking in. Pause and ask "Does this direction make sense, or would you like me to go deeper somewhere?"
- Never mentioning trade-offs. Every design is a set of compromises.

## Interview angle

Open with: "Before designing, I would like to pin down the requirements and rough scale. Then I will propose an API and a simple design, and we can go deep on the hardest parts." This signals structure immediately.

Likely follow-ups:

- **"What would you do differently at 100x scale?"** Identify which component breaks first (usually the database), then shard, add caching, move work to async pipelines, and precompute expensive reads.
- **"How do you know your design meets the latency goal?"** Walk the hot path and add up rough latencies: a cache hit is under a millisecond in the same datacenter, a database query a few milliseconds, a cross-region call around 100 ms.
- **"What is your single point of failure?"** Name it honestly, then the fix: a replica with automated failover, a second load balancer, a multi-AZ deployment.
- **"Why this database?"** Tie it to access patterns and consistency needs, not popularity.
- **"What would you monitor?"** Request rate, error rate, latency percentiles, saturation of the bottleneck resource, queue lag, and business metrics like scores processed per minute. See [observability](12-observability.md).

## Related notes

- [Back-of-the-envelope estimation](02-back-of-the-envelope-estimation.md)
- [Networking, APIs and protocols](03-networking-apis-and-protocols.md)
- [Load balancing and scaling](04-load-balancing-and-scaling.md)
- [Caching and CDNs](05-caching-and-cdns.md)
- [Databases and indexes](06-databases-and-indexes.md)
- [Reliability patterns](11-reliability-patterns.md)
- [Interview cheatsheet](../05-cheatsheets/interview-cheatsheet.md)
- [Case study: URL shortener](../03-case-studies/01-url-shortener.md)
