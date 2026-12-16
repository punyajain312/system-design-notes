# Case study: document Q&A with RAG

> Design a service where employees ask questions about their company's documents and get answers with citations, for about 500 companies and 50 million chunks. The hard parts are not the model call: they are keeping the index fresh, never showing a document to someone who cannot open it, and proving each answer with a source.

## Requirements

### Functional

- Companies (tenants) connect document sources: file uploads, shared drives, wikis and ticketing tools.
- A user asks a question in plain language and gets an answer that cites the document, page or section, and a link.
- If the documents do not contain the answer, the system says so instead of guessing.
- Users only get answers from documents they are allowed to open in the source system.
- Follow-up questions work in a conversation ("and for contractors?").
- Answers stream as they are generated.
- Admins see sync status, usage and feedback.

### Non-functional

| Requirement | Target (assumed for this design) |
|---|---|
| Permission correctness | No leaks. This is the one requirement that cannot trade off |
| Time to first token | Under 2 s at p95 |
| Full answer | Under 10 s at p95 |
| Freshness | A changed document is searchable within about 10 minutes |
| Deletion | A deleted or revoked document stops appearing within minutes |
| Availability | 99.9% for the question path |
| Tenant isolation | No tenant's data, cache entries or load affects another |

Out of scope: answering from images and charts, editing documents, and training models on customer data.

## Capacity and cost estimate

All numbers are estimates chosen to make the arithmetic clear.

**Corpus**

- 50 million chunks across 500 tenants is 100,000 chunks per tenant on average. Real distributions are skewed: assume the largest tenant has about 5 million and the median about 20,000.
- At about 400 tokens per chunk, the corpus is 50M x 400 = 20 billion tokens.

**Index storage**

- Assume 1,024-dimension embeddings stored as 4-byte floats: 1,024 x 4 = 4 KB per vector, so 50M x 4 KB = 200 GB of raw vectors.
- A graph index such as HNSW (hierarchical navigable small world, the common approximate nearest neighbour structure) adds roughly 100 to 300 bytes of links per vector, about 5 to 15 GB.
- Quantising vectors to 1 byte per dimension cuts the in-memory copy to about 50 GB, with full-precision vectors on SSD for rescoring the top candidates.
- Chunk text and metadata at about 2 KB per chunk (400 tokens at roughly 4 characters each, plus metadata) is about 100 GB. The keyword index is the same order of magnitude.

**Query traffic**

- Assume 1,000 employees per tenant on average, so 500,000 users, of whom 20% are active on a given day: 100,000 daily users.
- 5 questions per active user per day: 500,000 questions per day.
- Average: 500,000 / 86,400 s = about 6 questions per second. Work hours concentrate traffic, so plan for a peak of 5x: about 30 per second.

**Ingestion**

- Initial load: 20 billion tokens to embed. Embedding is cheap per token compared with generation, but the volume matters. Schedule it as a batch.
- Ongoing churn: assume 1% of chunks change per day, so 500,000 chunks per day, about 6 per second on average, with bursts when a large tenant onboards.

**Cost per query** (placeholder prices for arithmetic only: $1 per million input tokens, $4 per million output tokens)

- Input: system prompt 600 + short history 400 + 8 chunks x 400 = 3,200 + question 50 = 4,250 tokens, so $0.00425.
- Output: about 300 tokens, so 300 x $4 / 1,000,000 = $0.0012.
- Total: about $0.0055 per question. Query embedding and reranking add a little on top.
- Per day: 500,000 x $0.0055 = $2,750. Per 30-day month: about $82,500, or about $165 per tenant on average.

The cost model points at the levers: the 3,200 tokens of context are the biggest line, so the number of chunks sent (after reranking) matters more than anything else.

## API

| Method and path | Purpose |
|---|---|
| `POST /v1/sources` | Connect a source (type, credentials reference, scope) |
| `POST /v1/documents` | Upload a file. Returns `202` with `document_id` |
| `GET /v1/documents/{id}` | Ingestion status: queued, parsed, indexed, failed with reason |
| `DELETE /v1/documents/{id}` | Remove a document and its chunks |
| `POST /v1/conversations` | Start a conversation. Returns `conversation_id` |
| `POST /v1/conversations/{id}/messages` | Ask a question. Responds with a Server-Sent Events stream |
| `POST /v1/messages/{id}/feedback` | Thumbs up or down with an optional comment |

The tenant and user always come from the authentication token, never from the request body.

The question stream sends these events in order:

1. `sources`: the numbered list of excerpts given to the model (document title, page, link, snippet). Sent before generation starts, so the client can render citation markers as soon as they appear.
2. `token`: answer text in small pieces, with inline markers like `[2]`.
3. `done`: final message ID, which sources were actually cited, token usage and whether the answer was a refusal.
4. `error`: if something fails mid-stream, a clear error the client can show.

## Data model

Metadata lives in a relational database, which is the **source of truth**. The vector and keyword indexes are derived copies that can lag and can be rebuilt.

| Table | Key columns |
|---|---|
| `tenants` | `tenant_id`, plan, data region, allowed model providers |
| `sources` | `source_id`, `tenant_id`, type, sync cursor, last synced, status |
| `documents` | `document_id`, `tenant_id`, `source_id`, `external_id`, title, URL, `content_hash`, `active_version`, `deleted_at` |
| `document_acl` | `document_id`, `principal_id` (a user or a group) |
| `user_principals` | `user_id`, list of group IDs, refreshed from the identity provider |
| `chunks` | `chunk_id`, `document_id`, `version`, ordinal, page, section path, token count, text, embedding model version |
| `conversations` | `conversation_id`, `tenant_id`, `user_id`, created |
| `messages` | `message_id`, role, text, cited chunk IDs, retrieved chunk IDs, prompt version, model, tokens, latency |
| `feedback` | `message_id`, rating, comment |

Each index entry has the chunk ID as its key and carries a filter payload: `tenant_id`, `document_id`, `version`, and `acl_principals` (the IDs allowed to see it). `chunk_id` is a hash of `document_id`, `version` and ordinal, so re-indexing the same content overwrites instead of duplicating.

## High-level design

```mermaid
flowchart LR
    subgraph Ingestion
        SRC["Source connectors: webhooks and scheduled sync"] --> IQ["Ingestion queue, fair per tenant"]
        IQ --> PW["Parse workers: text, tables, OCR fallback"]
        PW --> CH["Chunker: structure aware, page tracked"]
        CH --> EM["Embedding workers, batched"]
        EM --> IDX["Vector and keyword index, sharded by tenant"]
        PW --> MD["Metadata DB: documents, versions, ACLs"]
    end
    subgraph Query
        U["User"] --> API["Question API: auth and tenant"]
        API --> RW["Query rewriter for follow-ups"]
        RW --> HS["Hybrid search with ACL filter"]
        HS --> IDX
        HS --> VC["Version and ACL check against metadata"]
        VC --> MD
        VC --> RR["Cross-encoder reranker"]
        RR --> PB["Prompt builder with numbered excerpts"]
        PB --> GW["LLM gateway"]
        GW --> CV["Citation validator"]
        CV --> U
    end
```

**Question path, step by step:**

1. The API authenticates the user and loads their principal set (user ID plus group IDs) from a short-lived cache.
2. For a follow-up, a small model rewrites the question into a standalone one using the last few turns ("and for contractors?" becomes "What is the parental leave policy for contractors?").
3. Keyword search and vector search run in parallel inside the tenant's partition, both filtered by the user's principals. Each returns about 50 candidates.
4. Results are fused, then checked against the metadata database: drop chunks whose document is deleted, whose version is not active, or whose ACL no longer includes the user.
5. A cross-encoder reranks the survivors and the top 8 are kept, with at most 3 per document for diversity.
6. The prompt builder numbers the excerpts, sends the `sources` event, and calls the model through the gateway with streaming on.
7. Tokens stream to the client. When generation ends, the citation validator checks the markers and the final message is saved with all trace data.

## Deep dives

### Ingestion pipeline

- **Change detection:** connectors subscribe to change webhooks where the source supports them, and also run a scheduled reconciliation (list everything, compare content hashes) to catch missed events. Webhooks give freshness; reconciliation gives correctness.
- **Fairness:** one tenant onboarding 5 million chunks must not delay another tenant's single edited page. Use per-tenant queues (or partitions) with a scheduler that gives each tenant a fair share, and run bulk onboarding at lower priority.
- **Parsing:** extract text per page so citations can name the page. Convert tables to a text table format, keep headings, and fall back to OCR (optical character recognition) for scanned pages with no text layer. Record parse failures on the document so admins can see them.
- **Deduplication:** skip re-embedding if the content hash has not changed; many sync events are metadata-only.
- **Versioned writes:** write chunks for the new version, flip `active_version` in the metadata database, then delete the old version's chunks in the background. The query-time version check hides old chunks during the gap.
- **Idempotency:** deterministic chunk IDs make retries safe. A worker that crashes halfway can simply run again.

### Chunking

- Split along the document's structure first (headings, sections, list items), then by size, aiming at a few hundred tokens with a small overlap so sentences cut at a boundary still appear whole in one chunk.
- Keep chunks inside a page, or record the page range, so citations stay exact.
- Prepend the document title and section path to the chunk text before embedding ("Employee handbook > Leave > Parental leave"). A chunk that says "this applies for 16 weeks" is useless to retrieval without knowing what "this" is.
- Keep small tables whole. Split large ones by rows and repeat the header row in each piece.

### Hybrid retrieval and reranking

Vector search (dense retrieval) finds passages with similar meaning even when words differ. Keyword search such as BM25 (a classic ranking formula based on term frequency) finds exact terms: error codes, product names, acronyms, people's names. Company documents are full of both, so use both.

Fuse the two lists with **reciprocal rank fusion (RRF)**: each chunk scores the sum of `1 / (k + rank)` over the lists it appears in, with `k` commonly set to 60. RRF needs no score normalisation, which matters because BM25 scores and cosine similarities are on different scales.

Then rerank. A **cross-encoder** reads the question and a passage together and outputs a relevance score. It is far more accurate than comparing two independently computed vectors, but too slow to run over millions of chunks, which is why it only sees the top 50 or so. At 30 questions per second and 50 pairs each, that is about 1,500 pairs per second, which a few GPU instances can serve (estimate; measure with your model and passage length).

Measure before trusting any of this. In one small experiment on 18 paraphrased questions, vector search alone put the right page first 67% of the time, and adding a reranker raised that to 94%. In the same experiment, one popular reranker made results worse than no reranker at all. Eighteen questions is a tiny sample, but the lesson holds: every component must earn its place on your own eval set.

### Permissions-aware retrieval

The rule: **the model must never see a chunk the user cannot open.** Filtering after generation is too late, because the model may already have paraphrased the secret.

- **Sync ACLs** from each source along with content: for each document, the users and groups that can read it.
- **Resolve the user's principals** at query time: their user ID plus their groups from the identity provider, cached for a few minutes.
- **Filter inside the index.** The search request includes `tenant_id = X AND acl_principals overlaps {user principals}`. Group membership changes need no re-indexing, because the index stores groups, not expanded user lists.
- **Beware post-filtering.** If the index returns the global top 50 and you then drop the ones the user cannot see, a user with narrow access may get zero results. Use an index that applies filters during the search. For very restrictive filters (the allowed set is small), a brute-force scan over just the allowed chunks is fast and exact.
- **Double-check against the source of truth.** After retrieval, verify each candidate's ACL and version in the metadata database. This catches index lag after a revocation.
- **Revocation lag** is bounded by the sync interval. For highly sensitive sources, shorten the interval or check permissions live with the source system for the final few documents.
- **Test it adversarially:** the eval set includes questions whose only answer is in a document the asking user cannot see. The expected answer is a refusal, and the pass rate must be 100%.

### Citations

- Number the excerpts in the prompt (`[1] Employee handbook, page 12: ...`) and instruct the model to put the number after each claim it supports, and to reply with a fixed refusal sentence when the excerpts do not answer the question.
- After generation, parse the markers. Drop any number that does not match an excerpt. If an answer has no citations and is not a refusal, treat it as ungrounded: show a warning, or retry once with a stricter instruction.
- Map each marker to the document title, page and deep link, and include a snippet so the user can verify without opening the file.
- Optionally verify support: a small entailment model or an LLM judge checks each cited sentence against its chunk. Use it offline for metrics and online for high-stakes tenants.

### Streaming answers

- Use Server-Sent Events over HTTP. Configure proxies and load balancers not to buffer the response, and set idle timeouts above the longest expected gap between tokens.
- Generation cannot resume after a dropped connection. Save the final answer when it completes, so a page refresh shows it instead of asking again.
- Run cheap output checks (for example, the citation parser) on the stream and the heavier ones at the end, with the ability to replace the shown answer if a check fails.

### Evaluation plan

- **Retrieval set:** a few hundred questions over a realistic sample corpus, each labelled with the correct document and page. Track recall@8, MRR and hit rate on every commit.
- **Answer set:** golden, paraphrased, multi-hop and unanswerable questions, graded on correct facts, faithfulness (a calibrated LLM judge), citation precision and refusal correctness.
- **Permission set:** cross-user and cross-tenant probes. Any failure blocks release.
- **Tenant sets:** pilot tenants contribute questions and answers for their own corpus, kept private to that tenant's evals.
- **Online:** thumbs rate, citation click-through, rephrase rate (the user asks the same thing again), refusal rate, and per-tenant dashboards. Thumbs-down answers go to a review queue and become test cases.

## Scaling and failure handling

### Scaling the index

- **Partition by tenant.** Small tenants share shards, each in its own namespace. Large tenants get dedicated shards. A query only touches its tenant's partition, which keeps latency independent of total corpus size.
- **Replicate for reads.** Add replicas to handle peak query load and to survive node loss.
- **Quantise in memory, rescore from disk** to fit 50M vectors on fewer machines.
- **Changing the embedding model** means re-embedding everything, because vectors from different models are not comparable. Build the new index alongside the old one, backfill in the background, run the eval set on both, then switch tenants over by alias and delete the old index.
- **Onboarding surges** go through the fair queue at low priority with their own embedding rate limit.

### Failure handling

| Failure | Behaviour |
|---|---|
| LLM provider errors or timeouts | Capped retries, then fallback model through the gateway, then "here are the most relevant passages" without a generated answer |
| Reranker unavailable | Skip reranking, send fused results with a smaller `k`, record a degraded flag |
| Keyword or vector index partly down | Serve from replicas, or from the healthy half of the hybrid search |
| Connector auth expired | Mark the source as failing, alert the tenant admin, keep serving the last indexed content |
| Parse failure | Mark the document failed with the reason, visible in the admin view |
| Document deleted or access revoked | Metadata updated immediately so the query-time check hides it, index purge runs after |
| Identity provider slow | Use cached principals within their short expiry. If expired, fail closed (no results) rather than open |

## Trade-offs

| Decision | Choice | Why, and what it costs |
|---|---|---|
| Retrieval | Hybrid keyword and vector, plus reranker | Better recall on names and paraphrases. More components and latency |
| Chunks sent to the model | About 8 after reranking | Biggest cost lever. Too few loses multi-part answers |
| ACL enforcement | Filter in the index plus re-check in metadata DB | Safe against index lag. An extra lookup per query |
| Index layout | Shared shards for small tenants, dedicated for large | Cost efficiency with isolation where it matters. More operational work |
| Freshness | Webhooks plus scheduled reconciliation | Fast and correct. Two code paths per connector |
| Citations | Inline numbered markers, validated | Verifiable answers. Model must follow the format, validator needed |
| Identity failures | Fail closed | No leaks. Users see errors during identity outages |

## Common mistakes

- Filtering permissions after the model has seen the chunks.
- Post-filtering a global top-k so users with narrow access get empty results.
- Losing page numbers during chunking, so citations can only name the file.
- Chunks without their heading or title, so "this policy" retrieves nothing useful.
- Relying only on vector search, then failing on product codes and acronyms.
- Treating the vector index as the source of truth, so deleted documents keep appearing.
- One global ingestion queue, so one tenant's onboarding delays everyone's updates.
- Mixing vectors from two embedding models in one index.
- No unanswerable or permission-probe questions in the eval set.

## Interview angle

Lead with the two hardest requirements, permissions and grounding, then do the numbers: 50M chunks is about 200 GB of float vectors, about 30 questions per second at peak, and context tokens dominate cost per question.

Likely follow-ups:

- **How do you keep a user from seeing a document they lost access to an hour ago?** ACLs synced from the source, filtered inside the index, re-checked against the metadata database at query time, with the sync interval bounding the lag and shorter for sensitive sources.
- **Why hybrid search?** Vectors handle paraphrase, keywords handle exact identifiers. RRF combines them without score calibration.
- **How do you know the citations are right?** Number the excerpts, validate markers, measure citation precision with a judge on the eval set, and show snippets so users can check.
- **What happens when you change the embedding model?** Build a parallel index, backfill, compare on evals, switch per tenant by alias, then delete the old one.
- **How would you cut cost per query?** Send fewer, better chunks after reranking, cache the static prompt prefix, route simple questions to a smaller model, and cache retrieval results for repeated questions within a tenant and content version.

## Related notes

- [RAG systems](04-rag-systems.md)
- [Embeddings and vector search](03-embeddings-and-vector-search.md)
- [Evaluation and observability](07-evaluation-and-observability.md)
- [Guardrails and safety](08-guardrails-and-safety.md)
- [Cost, latency and caching](09-cost-latency-and-caching.md)
- [LLM gateway and production architecture](10-llm-gateway-and-production-architecture.md)
- [Sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md)
- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Security, authentication and authorization](../01-fundamentals/13-security-authn-and-authz.md)
- [Search autocomplete case study](../03-case-studies/08-search-autocomplete.md)
