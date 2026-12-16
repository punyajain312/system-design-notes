# Glossary

> Plain definitions for the terms used across these notes, in alphabetical order. Follow the link for the full explanation.

## A

- **ACID**: The guarantees of a database transaction: Atomicity (all or nothing), Consistency (constraints hold), Isolation (concurrent transactions do not see each other's partial work) and Durability (committed data survives crashes). See [databases and indexes](../01-fundamentals/06-databases-and-indexes.md).
- **Actor model**: A concurrency model where independent actors own private state and communicate only by sending messages to each other's mailboxes. See [concurrency patterns](../02-design-patterns/06-concurrency-patterns.md).
- **Agent (LLM)**: A program that lets a language model decide on a sequence of actions, call tools, observe results and continue until a goal is met. See [agents, tools and MCP](../04-llm-systems/05-agents-tools-and-mcp.md).
- **API gateway**: A single entry point in front of backend services that handles routing, authentication, rate limiting and other cross-cutting concerns. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **At-least-once delivery**: A messaging guarantee that every message is delivered, possibly more than once, so consumers must tolerate duplicates. See [queues and streams](../01-fundamentals/10-queues-streams-and-async-processing.md).
- **Availability**: The fraction of time a system serves requests successfully, often written in "nines" (99.9% is about 8.8 hours of downtime a year).

## B

- **B-tree**: The balanced tree structure behind most relational database indexes; it keeps keys sorted and gives logarithmic lookups and range scans. See [databases and indexes](../01-fundamentals/06-databases-and-indexes.md).
- **Back-of-the-envelope estimate**: A quick calculation of QPS, storage and bandwidth using round numbers, done to choose a design of the right size. See [estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md).
- **Backend for frontend (BFF)**: A thin backend built for one client type (mobile, web) that aggregates calls to core services in the shape that client needs. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Backpressure**: A way for a slow consumer to signal a fast producer to slow down, for example a bounded queue that blocks when full. See [queues and streams](../01-fundamentals/10-queues-streams-and-async-processing.md).
- **Blob store (object storage)**: A service that stores large immutable files by key with very high durability, such as S3-style storage. See [file storage case study](../03-case-studies/07-file-storage-and-sync.md).
- **Bloom filter**: A compact probabilistic set that can say "definitely not present" or "probably present", used to skip unnecessary disk or network lookups. See [data structures for scale](../01-fundamentals/14-data-structures-for-scale.md).
- **Bulkhead**: Isolating resources (thread pools, connection pools, clusters) per dependency or tenant so one failure cannot exhaust everything. See [reliability patterns](../01-fundamentals/11-reliability-patterns.md).

## C

- **Cache-aside**: A caching strategy where the application reads from the cache, falls back to the database on a miss, and fills the cache itself. See [caching and CDNs](../01-fundamentals/05-caching-and-cdns.md).
- **Cache stampede**: Many requests missing the cache at once (often when a hot key expires) and all hitting the database together; also called a thundering herd. See [caching and CDNs](../01-fundamentals/05-caching-and-cdns.md).
- **CAP theorem**: During a network partition, a distributed system must choose between consistency (every read sees the latest write) and availability (every request gets a response). See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **CDN (content delivery network)**: A global network of edge servers that cache content close to users to cut latency and origin load. See [caching and CDNs](../01-fundamentals/05-caching-and-cdns.md).
- **Cell-based architecture**: Running many independent full copies of a service stack, each serving a subset of customers, to limit the blast radius of failures. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Change data capture (CDC)**: Reading a database's change log to stream every insert, update and delete to other systems. See [queues and streams](../01-fundamentals/10-queues-streams-and-async-processing.md).
- **Chunking**: Splitting documents into smaller passages before embedding them, so retrieval returns focused, relevant text. See [RAG systems](../04-llm-systems/04-rag-systems.md).
- **Circuit breaker**: A wrapper that stops calling a failing dependency for a while and fails fast, then tests recovery with a few trial calls. See [reliability patterns](../01-fundamentals/11-reliability-patterns.md).
- **Consensus**: Getting a group of machines to agree on a single value or ordered log despite failures, as Raft and Paxos do. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **Consistent hashing**: A way to map keys to nodes so that adding or removing a node moves only a small fraction of keys. See [sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md).
- **Context window**: The maximum number of tokens a language model can consider in one request, covering both input and output. See [LLM fundamentals](../04-llm-systems/01-llm-fundamentals-for-engineers.md).
- **Count-min sketch**: A small probabilistic structure that estimates how often items appear in a stream, used for heavy hitters and top-k. See [data structures for scale](../01-fundamentals/14-data-structures-for-scale.md).
- **CQRS**: Command Query Responsibility Segregation; separate models for writes and for reads, with read views updated from the write side. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **CRDT**: Conflict-free replicated data type; a data structure that replicas can update independently and always merge to the same result. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).

## D

- **Dead letter queue (DLQ)**: A side queue for messages that keep failing, so they stop blocking the main queue and can be inspected later. See [queues and streams](../01-fundamentals/10-queues-streams-and-async-processing.md).
- **Deadlock**: Two or more workers each waiting forever for a resource another one holds. See [concurrency patterns](../02-design-patterns/06-concurrency-patterns.md).
- **Denormalisation**: Storing duplicated or precomputed data to make reads faster, at the cost of more complex writes. See [databases and indexes](../01-fundamentals/06-databases-and-indexes.md).
- **Dependency injection**: Passing an object its collaborators from outside instead of letting it construct them, which makes code testable and swappable. See [SOLID principles](../02-design-patterns/01-solid-principles.md).
- **Distributed lock**: A lock shared across machines, usually a lease in a coordination store; safe use requires fencing tokens. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Distributed tracing**: Following one request across services by passing a trace ID and recording timed spans at each hop. See [observability](../01-fundamentals/12-observability.md).

## E

- **Embedding**: A list of numbers (a vector) that represents the meaning of text, images or other data, so similar items have nearby vectors. See [embeddings and vector search](../04-llm-systems/03-embeddings-and-vector-search.md).
- **Event sourcing**: Storing the sequence of events that changed an entity as the source of truth, and deriving current state by replaying them. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Eventual consistency**: A guarantee that, if writes stop, all replicas will converge to the same value at some point, with stale reads possible meanwhile. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **Exactly-once processing**: The effect of each message applied exactly one time; in practice achieved as at-least-once delivery plus idempotent processing. See [queues and streams](../01-fundamentals/10-queues-streams-and-async-processing.md).
- **Exponential backoff with jitter**: Waiting progressively longer between retries, with randomness added so many clients do not retry in sync. See [reliability patterns](../01-fundamentals/11-reliability-patterns.md).

## F

- **Fan-out on write / on read**: Pushing new items into every follower's feed when posted (write), or assembling a feed from followed accounts when requested (read). See [news feed case study](../03-case-studies/04-news-feed.md).
- **Fencing token**: An increasing number issued with each lock grant; storage rejects writes carrying an older number, which stops paused former lock holders. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Fine-tuning**: Further training a pretrained model on your own examples to change its behaviour or style. See [LLM fundamentals](../04-llm-systems/01-llm-fundamentals-for-engineers.md).

## G

- **Geohash**: An encoding of latitude and longitude into a short string where nearby places usually share a prefix, used for proximity search. See [ride-sharing case study](../03-case-studies/10-ride-sharing-and-location.md).
- **GIL (global interpreter lock)**: CPython's lock that lets only one thread run Python bytecode at a time in the default build; it limits CPU-bound threading, not I/O-bound threading. See [concurrency patterns](../02-design-patterns/06-concurrency-patterns.md).
- **Gossip protocol**: Nodes periodically share state with a few random peers, so information spreads through the cluster without a central coordinator. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **gRPC**: A remote procedure call framework using HTTP/2 and Protocol Buffers, common for service-to-service calls. See [networking, APIs and protocols](../01-fundamentals/03-networking-apis-and-protocols.md).
- **Guardrails**: Checks around an LLM system's inputs and outputs, such as filters, validators and policy rules, that keep it safe and on task. See [guardrails and safety](../04-llm-systems/08-guardrails-and-safety.md).

## H

- **Hallucination**: Fluent model output that is not supported by the input or by facts, such as an invented citation. See [evaluation and observability](../04-llm-systems/07-evaluation-and-observability.md).
- **Health check**: A periodic probe that tells a load balancer or orchestrator whether an instance can serve traffic. See [load balancing and scaling](../01-fundamentals/04-load-balancing-and-scaling.md).
- **Horizontal scaling**: Adding more machines to share the load, as opposed to making one machine bigger. See [load balancing and scaling](../01-fundamentals/04-load-balancing-and-scaling.md).
- **Hot key (hot partition)**: A single key or shard that receives far more traffic than others and becomes the bottleneck. See [sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md).
- **HyperLogLog**: A probabilistic structure that estimates the number of distinct items in a set using a few kilobytes of memory. See [data structures for scale](../01-fundamentals/14-data-structures-for-scale.md).

## I

- **Idempotency**: An operation is idempotent if doing it twice has the same effect as doing it once, which makes retries safe. See [reliability patterns](../01-fundamentals/11-reliability-patterns.md).
- **Idempotency key**: A unique client-supplied ID sent with a request so the server can recognise and safely ignore retries. See [payment system case study](../03-case-studies/06-payment-system.md).
- **Idempotent consumer**: A message handler that records processed message IDs so duplicates have no extra effect. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Index (database)**: An auxiliary structure that lets the database find rows without scanning the whole table, at the cost of slower writes and extra storage. See [databases and indexes](../01-fundamentals/06-databases-and-indexes.md).
- **Inverted index**: A map from each word to the documents that contain it; the core structure of full-text search. See [search autocomplete case study](../03-case-studies/08-search-autocomplete.md).

## J

- **JWT (JSON Web Token)**: A signed token carrying claims about a user that services can verify without calling the issuer. See [security, authn and authz](../01-fundamentals/13-security-authn-and-authz.md).

## K

- **KV cache**: In LLM inference, the stored attention keys and values for tokens already processed, so each new token does not recompute them; it dominates GPU memory for long contexts. See [LLM serving and inference](../04-llm-systems/06-llm-serving-and-inference.md).

## L

- **Latency percentiles (p50, p99)**: The response time under which 50% or 99% of requests complete; tail percentiles reveal what the slowest users experience. See [observability](../01-fundamentals/12-observability.md).
- **Leader election**: Choosing one node to act as coordinator and replacing it when it fails. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Leader-follower replication**: One node accepts writes and streams them to followers that serve reads; also called primary-replica. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **Lease**: A lock or role granted for a limited time that the holder must renew, so a crashed holder cannot block others forever. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **Load balancer (L4 / L7)**: A component that spreads requests across instances, either by connection (layer 4) or by inspecting HTTP requests (layer 7). See [load balancing and scaling](../01-fundamentals/04-load-balancing-and-scaling.md).
- **Long polling**: A client sends a request that the server holds open until data is available or a timeout passes, then the client asks again. See [chat system case study](../03-case-studies/03-chat-system.md).
- **LSM tree**: Log-structured merge tree; a write-optimised storage structure that buffers writes in memory and merges sorted files on disk in the background. See [databases and indexes](../01-fundamentals/06-databases-and-indexes.md).

## M

- **MCP (Model Context Protocol)**: An open protocol for connecting LLM applications to external tools and data sources through a standard client-server interface. See [agents, tools and MCP](../04-llm-systems/05-agents-tools-and-mcp.md).
- **Message queue**: A buffer where producers put messages and consumers take them off, decoupling the two in time and rate. See [queues and streams](../01-fundamentals/10-queues-streams-and-async-processing.md).
- **mTLS (mutual TLS)**: TLS where both client and server present certificates, so each side verifies the other's identity. See [security, authn and authz](../01-fundamentals/13-security-authn-and-authz.md).
- **Multi-tenancy**: Serving many customers (tenants) from shared infrastructure while keeping their data and performance isolated.

## O

- **OAuth 2.0**: A framework for letting an application act on a user's behalf with limited, revocable access tokens instead of their password. See [security, authn and authz](../01-fundamentals/13-security-authn-and-authz.md).
- **Observability**: The ability to understand a system's internal state from its outputs: metrics, logs and traces. See [observability](../01-fundamentals/12-observability.md).
- **OpenID Connect (OIDC)**: An identity layer on top of OAuth 2.0 that tells the application who the user is. See [security, authn and authz](../01-fundamentals/13-security-authn-and-authz.md).
- **Optimistic concurrency**: Reading without locks and making the write conditional on a version that has not changed, retrying on conflict. See [concurrency patterns](../02-design-patterns/06-concurrency-patterns.md).

## P

- **Partition (stream)**: An ordered, append-only slice of a topic; ordering is guaranteed within a partition, and partitions are the unit of parallelism. See [queues and streams](../01-fundamentals/10-queues-streams-and-async-processing.md).
- **Pessimistic locking**: Locking data before reading it (for example `SELECT ... FOR UPDATE`) so others must wait. See [concurrency patterns](../02-design-patterns/06-concurrency-patterns.md).
- **Prompt caching**: Reusing the model's computation for a repeated prompt prefix across requests to cut latency and cost. See [cost, latency and caching](../04-llm-systems/09-cost-latency-and-caching.md).
- **Prompt injection**: An attack where text in the input (often from a retrieved document or tool result) tries to override the system's instructions. See [guardrails and safety](../04-llm-systems/08-guardrails-and-safety.md).
- **Pub/sub**: A messaging style where publishers send to a topic and every subscriber to that topic receives a copy. See [behavioral patterns](../02-design-patterns/04-behavioral-patterns.md).

## Q

- **QPS (queries per second)**: Request rate; the starting number for most capacity estimates. See [estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md).
- **Quadtree**: A tree that recursively splits a 2D area into four quadrants, used to index locations for nearby searches. See [ride-sharing case study](../03-case-studies/10-ride-sharing-and-location.md).
- **Quantisation**: Storing model weights (or vectors) with fewer bits to save memory and speed up computation, with some loss of accuracy. See [LLM serving and inference](../04-llm-systems/06-llm-serving-and-inference.md).
- **Quorum**: The minimum number of replicas that must acknowledge a read or write; with N replicas, choosing W + R > N makes reads overlap the latest write. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).

## R

- **Race condition**: A bug where the result depends on the timing of concurrent operations, such as two withdrawals both passing a balance check. See [concurrency patterns](../02-design-patterns/06-concurrency-patterns.md).
- **Raft**: A consensus algorithm, designed to be understandable, that elects a leader and replicates an ordered log to a majority. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **RAG (retrieval-augmented generation)**: Retrieving relevant documents at query time and including them in the prompt so the model answers from them. See [RAG systems](../04-llm-systems/04-rag-systems.md).
- **Rate limiting**: Capping how many requests a client can make in a time window, to protect services and share capacity fairly. See [rate limiter case study](../03-case-studies/02-rate-limiter.md).
- **RBAC (role-based access control)**: Granting permissions to roles and assigning roles to users. See [security, authn and authz](../01-fundamentals/13-security-authn-and-authz.md).
- **Read replica**: A copy of the database that serves reads, usually lagging the primary slightly. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **Read-your-writes consistency**: A guarantee that a user always sees their own recent writes, even if others may briefly see older data. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **Replication lag**: The delay between a write on the leader and its appearance on a follower. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **Reranker**: A model that rescores a short list of retrieved results against the query more accurately than the first-pass search. See [RAG systems](../04-llm-systems/04-rag-systems.md).
- **Reverse proxy**: A server in front of your services that receives client requests and forwards them, often adding TLS, caching and compression. See [load balancing and scaling](../01-fundamentals/04-load-balancing-and-scaling.md).

## S

- **Saga**: A multi-service business transaction built from local transactions, with compensating actions to undo completed steps on failure. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Semantic cache**: A cache for LLM responses that returns a stored answer when a new query is similar in meaning, not just identical in text. See [cost, latency and caching](../04-llm-systems/09-cost-latency-and-caching.md).
- **Server-sent events (SSE)**: A one-way stream of events from server to client over a long-lived HTTP response, common for streaming LLM tokens. See [networking, APIs and protocols](../01-fundamentals/03-networking-apis-and-protocols.md).
- **Service discovery**: Keeping a live registry of healthy service instances so callers can find them without hard-coded addresses. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Service mesh**: A layer of proxies beside every service, configured centrally, that handles mTLS, retries and telemetry. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Sharding**: Splitting data across machines by a key so each holds and serves a subset. See [sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md).
- **Sidecar**: A helper process deployed next to each service instance to handle concerns like networking or logging. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **SLI, SLO, SLA**: A service level indicator is a measured metric, an objective is the internal target for it, and an agreement is a contractual promise with penalties. See [observability](../01-fundamentals/12-observability.md).
- **Split brain**: Two nodes both believing they are the leader after a network partition, which can corrupt data unless fenced. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **Strangler fig**: Replacing a legacy system gradually by routing features one at a time to new services. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Strong consistency (linearisability)**: Every read returns the most recent completed write, as if there were a single copy of the data. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
- **Structured output**: Constraining or validating LLM output to a schema such as JSON so code can parse it reliably. See [prompting and structured output](../04-llm-systems/02-prompting-and-structured-output.md).

## T

- **Temperature**: A sampling setting that controls randomness in LLM output; lower is more deterministic, higher is more varied. See [LLM fundamentals](../04-llm-systems/01-llm-fundamentals-for-engineers.md).
- **Throughput**: The amount of work done per unit of time, such as requests per second or megabytes per second.
- **Time to first token (TTFT)**: How long an LLM request takes before the first output token arrives; the main perceived-latency number for chat. See [LLM serving and inference](../04-llm-systems/06-llm-serving-and-inference.md).
- **Token**: The unit of text a language model reads and writes, typically a word piece of a few characters; models are priced and limited in tokens. See [LLM fundamentals](../04-llm-systems/01-llm-fundamentals-for-engineers.md).
- **Token bucket**: A rate-limiting algorithm where tokens refill at a fixed rate and each request spends one, allowing short bursts. See [rate limiter case study](../03-case-studies/02-rate-limiter.md).
- **Tool calling (function calling)**: Letting an LLM request that the application run a named function with structured arguments and return the result. See [agents, tools and MCP](../04-llm-systems/05-agents-tools-and-mcp.md).
- **Transactional outbox**: Writing an event to an outbox table in the same transaction as the business change, then publishing it from there. See [distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md).
- **Trie**: A prefix tree where each path from the root spells a prefix, used for autocomplete. See [search autocomplete case study](../03-case-studies/08-search-autocomplete.md).
- **Two-phase commit (2PC)**: A protocol where a coordinator asks all participants to prepare, then tells them all to commit or abort; it blocks if the coordinator fails. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).

## V

- **Vector database (vector index)**: A store that finds the nearest vectors to a query vector, usually approximately, for semantic search. See [embeddings and vector search](../04-llm-systems/03-embeddings-and-vector-search.md).
- **Vertical scaling**: Making one machine bigger (more CPU, memory, faster disk); simple but capped. See [load balancing and scaling](../01-fundamentals/04-load-balancing-and-scaling.md).

## W

- **WebSocket**: A persistent, two-way connection between client and server over a single TCP connection, used for chat and live updates. See [chat system case study](../03-case-studies/03-chat-system.md).
- **Write-ahead log (WAL)**: An append-only log where changes are recorded before they are applied, so the database can recover after a crash. See [databases and indexes](../01-fundamentals/06-databases-and-indexes.md).
- **Write-through and write-back caching**: Write-through updates the cache and the database together; write-back updates the cache first and flushes to the database later, risking loss. See [caching and CDNs](../01-fundamentals/05-caching-and-cdns.md).

## Z

- **ZooKeeper-style coordination service**: A small, strongly consistent store (ZooKeeper, etcd, Consul) used for configuration, membership, locks and leader election rather than application data. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).
