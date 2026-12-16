# System design notes

Clear, practical notes on designing software systems: the fundamentals, the design patterns, worked case studies, and how to build production systems around large language models.

Every note is written to be read on its own by any engineer, from someone meeting the topic for the first time to someone revising the night before an interview. Each one explains the idea in plain English, shows it with a diagram and short Python code, lays out the trade-offs, lists the common mistakes, and ends with how to talk about it in an interview.

## Where to start

| If you want to… | Read in this order |
|---|---|
| **Prepare for a system design interview** | [How to approach system design](01-fundamentals/01-how-to-approach-system-design.md) → [Estimation](01-fundamentals/02-back-of-the-envelope-estimation.md) → the rest of [Fundamentals](#1-fundamentals) → [Case studies](#3-case-studies) → [Interview cheat sheet](05-cheatsheets/interview-cheatsheet.md) |
| **Get solid at backend engineering** | [Fundamentals](#1-fundamentals) in order → [Distributed system patterns](02-design-patterns/05-distributed-system-patterns.md) → [Reliability patterns](01-fundamentals/11-reliability-patterns.md) → [Payment system](03-case-studies/06-payment-system.md) |
| **Build with LLMs** | [LLM fundamentals](04-llm-systems/01-llm-fundamentals-for-engineers.md) → [Embeddings](04-llm-systems/03-embeddings-and-vector-search.md) → [RAG](04-llm-systems/04-rag-systems.md) → [Agents](04-llm-systems/05-agents-tools-and-mcp.md) → [Evaluation](04-llm-systems/07-evaluation-and-observability.md) → [Production architecture](04-llm-systems/10-llm-gateway-and-production-architecture.md) |
| **Write cleaner code** | [SOLID](02-design-patterns/01-solid-principles.md) → [Creational](02-design-patterns/02-creational-patterns.md) → [Structural](02-design-patterns/03-structural-patterns.md) → [Behavioral](02-design-patterns/04-behavioral-patterns.md) → [Concurrency](02-design-patterns/06-concurrency-patterns.md) |

Unfamiliar word? Check the [glossary](05-cheatsheets/glossary.md).

## Contents

### 1. Fundamentals

| # | Note | What you will learn |
|---|---|---|
| 01 | [How to approach system design](01-fundamentals/01-how-to-approach-system-design.md) | A repeatable framework from requirements to trade-offs, with a 45-minute plan |
| 02 | [Back-of-the-envelope estimation](01-fundamentals/02-back-of-the-envelope-estimation.md) | QPS, storage, bandwidth and server counts from a few numbers |
| 03 | [Networking, APIs and protocols](01-fundamentals/03-networking-apis-and-protocols.md) | DNS to HTTP/3, REST vs gRPC vs GraphQL, WebSockets, good API design |
| 04 | [Load balancing and scaling](01-fundamentals/04-load-balancing-and-scaling.md) | Horizontal scaling, L4 vs L7, balancing algorithms, autoscaling |
| 05 | [Caching and CDNs](01-fundamentals/05-caching-and-cdns.md) | Cache patterns, eviction, invalidation, stampedes, edge caching |
| 06 | [Databases and indexes](01-fundamentals/06-databases-and-indexes.md) | Picking a database, ACID, isolation levels, B-trees vs LSM, indexing |
| 07 | [Replication](01-fundamentals/07-replication.md) | Leaders and followers, lag, failover, quorums |
| 08 | [Sharding and consistent hashing](01-fundamentals/08-sharding-and-consistent-hashing.md) | Splitting data across machines without hot spots |
| 09 | [Consistency, CAP and consensus](01-fundamentals/09-consistency-cap-and-consensus.md) | Consistency models, CAP and PACELC, Raft, leader election |
| 10 | [Queues, streams and async processing](01-fundamentals/10-queues-streams-and-async-processing.md) | Queues vs logs, delivery guarantees, outbox, stream windows |
| 11 | [Reliability patterns](01-fundamentals/11-reliability-patterns.md) | Timeouts, retries, idempotency, circuit breakers, rate limiting |
| 12 | [Observability](01-fundamentals/12-observability.md) | Logs, metrics, traces, SLOs and error budgets |
| 13 | [Security: authentication and authorization](01-fundamentals/13-security-authn-and-authz.md) | Sessions, JWT, OAuth and OIDC, RBAC vs ABAC, secrets |
| 14 | [Data structures for scale](01-fundamentals/14-data-structures-for-scale.md) | Bloom filters, HyperLogLog, Merkle trees, geohash, inverted indexes |

### 2. Design patterns

| # | Note | What you will learn |
|---|---|---|
| 01 | [SOLID principles](02-design-patterns/01-solid-principles.md) | The five principles with before-and-after code |
| 02 | [Creational patterns](02-design-patterns/02-creational-patterns.md) | Factory, Builder, Singleton and when not to use them |
| 03 | [Structural patterns](02-design-patterns/03-structural-patterns.md) | Adapter, Decorator, Facade, Proxy, Composite |
| 04 | [Behavioral patterns](02-design-patterns/04-behavioral-patterns.md) | Strategy, Observer, Command, State, Chain of Responsibility |
| 05 | [Distributed system patterns](02-design-patterns/05-distributed-system-patterns.md) | Saga, outbox, CQRS, event sourcing, API gateway, sidecar |
| 06 | [Concurrency patterns](02-design-patterns/06-concurrency-patterns.md) | Threads, processes and asyncio in Python, locks, optimistic concurrency |

### 3. Case studies

Each one goes from requirements and estimates to the API, data model, architecture diagram, deep dives and trade-offs.

| # | Design | The hard parts |
|---|---|---|
| 01 | [URL shortener](03-case-studies/01-url-shortener.md) | Unique short IDs, redirects, read-heavy caching |
| 02 | [Rate limiter](03-case-studies/02-rate-limiter.md) | Atomic counters across servers, fairness, failing open or closed |
| 03 | [Chat system](03-case-studies/03-chat-system.md) | WebSockets at scale, ordering, delivery receipts, presence |
| 04 | [News feed](03-case-studies/04-news-feed.md) | Fan-out on write vs read, the celebrity problem |
| 05 | [Notification system](03-case-studies/05-notification-system.md) | Many channels, preferences, retries and deduplication |
| 06 | [Payment system](03-case-studies/06-payment-system.md) | Idempotency, double-entry ledger, reconciliation |
| 07 | [File storage and sync](03-case-studies/07-file-storage-and-sync.md) | Chunking, dedup, sync conflicts, sharing |
| 08 | [Search autocomplete](03-case-studies/08-search-autocomplete.md) | Tries, top-k per prefix, fast updates |
| 09 | [Distributed job scheduler](03-case-studies/09-distributed-job-scheduler.md) | Leases, exactly-one runner, retries |
| 10 | [Ride sharing and location](03-case-studies/10-ride-sharing-and-location.md) | Geospatial indexes, matching, hot regions |

### 4. LLM systems

| # | Note | What you will learn |
|---|---|---|
| 01 | [LLM fundamentals for engineers](04-llm-systems/01-llm-fundamentals-for-engineers.md) | Tokens, context, sampling, latency, fine-tuning vs RAG |
| 02 | [Prompting and structured output](04-llm-systems/02-prompting-and-structured-output.md) | Prompt structure, few-shot, JSON schemas with validation |
| 03 | [Embeddings and vector search](04-llm-systems/03-embeddings-and-vector-search.md) | Similarity, HNSW and IVF, filtering, vector databases |
| 04 | [RAG systems](04-llm-systems/04-rag-systems.md) | Chunking, hybrid search, reranking, citations, failure modes |
| 05 | [Agents, tools and MCP](04-llm-systems/05-agents-tools-and-mcp.md) | The agent loop, tool calling, memory, multi-agent, MCP |
| 06 | [LLM serving and inference](04-llm-systems/06-llm-serving-and-inference.md) | Prefill vs decode, KV cache, batching, quantization |
| 07 | [Evaluation and observability](04-llm-systems/07-evaluation-and-observability.md) | Eval sets, RAG metrics, LLM-as-judge, tracing |
| 08 | [Guardrails and safety](04-llm-systems/08-guardrails-and-safety.md) | Prompt injection, least-privilege tools, PII, defence in layers |
| 09 | [Cost, latency and caching](04-llm-systems/09-cost-latency-and-caching.md) | Token budgets, model routing, semantic caches |
| 10 | [LLM gateway and production architecture](04-llm-systems/10-llm-gateway-and-production-architecture.md) | A reference architecture for LLM features |
| 11 | [Case study: document Q&A with RAG](04-llm-systems/11-case-study-document-qa-with-rag.md) | Cited answers over millions of chunks, with permissions |
| 12 | [Case study: AI support agent](04-llm-systems/12-case-study-ai-support-agent.md) | An agent that answers and acts safely, with human handoff |

### 5. Cheat sheets

- [Interview cheat sheet](05-cheatsheets/interview-cheatsheet.md): the framework, the numbers and the trade-offs on one page
- [Glossary](05-cheatsheets/glossary.md): every term used in these notes, in plain words

## How the notes are written

- **Plain English first.** Every term is explained the first time it appears.
- **Diagrams render on GitHub.** They are written in Mermaid, so they stay editable as text.
- **Code is Python 3.10+** and short enough to read in one go. Most snippets use only the standard library; the few that need a package (numpy, pydantic) say so.
- **Numbers are estimates** and are labelled as such. The goal is the right order of magnitude and clear reasoning, not false precision.
- **Trade-offs over answers.** Almost every design choice depends on the requirements, so each note says what you gain and what you give up.

## About

Written and maintained by [Punya Jain](https://github.com/punyajain312), a backend engineer, while preparing for system design interviews and building real systems. Found a mistake or something unclear? Open an issue.
