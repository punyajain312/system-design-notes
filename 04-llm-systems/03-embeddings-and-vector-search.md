# Embeddings and vector search

> An embedding is a list of numbers that places a piece of text (or an image) in a space where similar meanings sit close together. Vector search finds the stored embeddings closest to a query embedding, usually approximately, trading a little accuracy for a lot of speed.

## Why it matters

Keyword search finds documents that share words with the query. Users do not always use the same words as the documents: "how do I get my money back" should find a page titled "Refund policy". Embeddings make that possible, and they are the retrieval layer underneath most RAG systems, semantic search, recommendations, deduplication and clustering.

The engineering questions are concrete: which model, how many dimensions, how much memory, which index, what recall at what latency, and how to combine similarity with filters such as tenant or date. Getting these wrong leads to either a slow, expensive system or one that quietly returns the wrong documents.

## What an embedding is

An **embedding model** is a neural network that turns an input (a sentence, a paragraph, an image) into a fixed-length vector, for example 768 floating-point numbers. The individual numbers have no human meaning. What matters is geometry: inputs with similar meaning produce vectors that point in similar directions.

Text embedding models are typically trained with **contrastive learning**: show the model pairs that belong together (a question and the passage that answers it) and pairs that do not, and adjust it so matching pairs end up close and non-matching pairs far apart.

Most retrieval systems use a **bi-encoder**: the query and each document are embedded **independently**. That is what makes search fast, because you embed every document once at indexing time and only embed the query at request time. The cost is precision: the model never sees query and document together. A **cross-encoder** reranker fixes that for a small candidate set (see [RAG systems](04-rag-systems.md)).

What embeddings are good and bad at:

- **Good:** paraphrases, synonyms, cross-lingual matches (with multilingual models), "find me things about X".
- **Weak:** exact identifiers (error codes, part numbers, names), negation ("not refundable" can sit close to "refundable"), and very rare domain jargon. Combine with keyword search for these (hybrid search).

## Measuring similarity

| Measure | Formula | Notes |
|---|---|---|
| Cosine similarity | a·b / (‖a‖ ‖b‖) | Angle only, ignores length. Range -1 to 1. Most common for text. |
| Dot product | a·b = sum of a_i × b_i | Angle and length. Fastest to compute. |
| Euclidean (L2) distance | ‖a − b‖ | Straight-line distance. Smaller is more similar. |

### Normalisation makes them agree

**Normalising** a vector means dividing it by its length so that ‖v‖ = 1. For unit vectors:

- cosine similarity equals the dot product, and
- ‖a − b‖² = ‖a‖² + ‖b‖² − 2 a·b = 2 − 2 cos(a, b).

So with normalised vectors, ranking by cosine, by dot product or by L2 distance gives **the same order**. The practical rule: normalise once at write time and at query time, then use dot product, which is the cheapest operation and the one most indexes optimise.

One exception: some models are trained so that vector length carries meaning. Use the similarity measure the model was trained with, which its documentation states.

## Choosing an embedding model

You do not need a specific brand to choose well. Judge candidates on these criteria and test the top two or three on your own data.

| Criterion | Why it matters | How to check |
|---|---|---|
| Retrieval quality on your domain | Public leaderboard scores do not transfer cleanly to legal, medical or code text | Build 50 to 200 real queries with known relevant chunks and measure recall@k |
| Dimensions | Drives storage, memory and search speed | Prefer the smallest size that meets quality targets |
| Maximum input length | Text beyond it is silently truncated | Compare with your chunk size in tokens |
| Languages | Monolingual models degrade badly on other languages | Test queries in each language your users write in |
| Query and document modes | Some models expect a prefix or instruction for queries versus passages | Follow the model's usage notes, or quality drops quietly |
| Latency and throughput | Query embedding sits on the request path, and bulk indexing can take hours | Measure per-query time and documents per second |
| Hosting and cost | API per-token pricing versus running it on your own CPUs or GPUs | Estimate for your corpus size and query rate |
| Truncatable dimensions | Some models are trained so a prefix of the vector still works (Matryoshka-style) | Lets you store fewer dimensions and tune later |
| License and data policy | Can you send your documents to a third party? | Legal and security review |

Two hard rules: **vectors from different models are not comparable**, and **changing the model means re-embedding everything**. Store the model name and version with every vector.

## Dimensionality and storage math

Typical embedding sizes range from a few hundred to a few thousand dimensions. Memory is easy to estimate.

```
raw vector bytes = number of vectors × dimensions × bytes per value
```

Worked estimate. Assumptions: 10 million chunks, 768 dimensions.

| Representation | Bytes per vector | Total for 10M vectors |
|---|---|---|
| float32 | 768 × 4 = 3,072 | about 30.7 GB |
| float16 | 768 × 2 = 1,536 | about 15.4 GB |
| int8 (scalar quantisation) | 768 | about 7.7 GB |
| Binary (1 bit per dimension) | 96 | about 0.96 GB |
| Product quantisation, 96 one-byte codes | 96 | about 0.96 GB |
| HNSW graph links (M = 16, about 32 int32 neighbour IDs at the base layer) | about 128 | about 1.3 GB extra |

Do not forget the **chunk text and metadata**. A 500-token chunk is roughly 2 KB of text, so 10 million chunks is about 20 GB, comparable to the float32 vectors. Many systems keep vectors and graph in memory and text on disk or in another store.

## Exact versus approximate search

**Exact (brute-force) k-nearest-neighbour search** compares the query against every vector. It is simple, always correct, and works well up to a point.

Cost estimate: one query must read every vector. For the 30.7 GB example, at an assumed effective memory bandwidth of about 20 GB/s on one server, that is about 1.5 s per query. For 100,000 vectors (about 300 MB) it is about 15 ms, which is perfectly fine. Brute force on a GPU, or over a filtered subset, also stays practical well beyond that.

**Approximate nearest neighbour (ANN)** indexes avoid looking at most vectors. They return most of the true nearest neighbours, not a guarantee of all of them. Quality is measured as **recall@k**: the fraction of the exact top-k results that the index also returned.

### HNSW (hierarchical navigable small world)

HNSW builds a multi-layer **proximity graph**: each vector is a node linked to some of its near neighbours. Every node lives in the bottom layer, and a random, exponentially shrinking subset also appears in higher layers, which therefore have fewer nodes and longer jumps, like express lanes.

```mermaid
flowchart TD
    Q["Query vector"] --> L2["Top layer: few nodes, long links. Greedy hop toward query"]
    L2 --> L1["Middle layer: more nodes. Continue greedy search from best node"]
    L1 --> L0["Bottom layer: all nodes. Beam search keeping ef candidates"]
    L0 --> R["Return best k candidates"]
```

Search starts at an entry point in the top layer, moves greedily to whichever neighbour is closest to the query, and drops a layer when it cannot improve. On the bottom layer it runs a wider search that keeps a candidate list of size `efSearch`.

| Knob | Effect |
|---|---|
| M (links per node) | Higher gives better recall and more memory |
| efConstruction | Higher gives a better graph and slower builds |
| efSearch | Higher gives better recall and slower queries. Tunable per query. |

Strengths: high recall at low latency, incremental inserts, no training step. Weaknesses: memory hungry (vectors plus links usually in RAM), deletes are typically tombstones with periodic rebuilds, and build time grows with data size.

### IVF (inverted file index)

IVF runs k-means clustering on a sample of vectors to find `nlist` **centroids** (cluster centres), then stores each vector in the list of its nearest centroid. At query time it compares the query with the centroids and scans only the `nprobe` closest lists.

- A common starting heuristic is nlist on the order of the square root of N (a few thousand lists for 10 million vectors). Then tune nprobe until recall is acceptable.
- Strengths: small memory overhead, fast builds, combines naturally with compression.
- Weaknesses: needs a training step, and vectors near cluster boundaries can be missed unless nprobe is high. If your data drifts, retrain the centroids.

### Product quantisation (PQ)

PQ compresses vectors so far more of them fit in memory and distances are cheap to compute.

1. Split each 768-dimension vector into m = 96 **sub-vectors** of 8 dimensions each.
2. For each of the 96 positions, run k-means on training data to learn a **codebook** of 256 representative sub-vectors.
3. Replace each sub-vector with the index (0 to 255, one byte) of its nearest codebook entry. The vector becomes 96 bytes instead of 3,072: a 32x reduction.

```mermaid
flowchart LR
    V["768-dim float vector, 3,072 bytes"] --> S1["Sub-vector 1, dims 1 to 8"]
    V --> S2["Sub-vector 2, dims 9 to 16"]
    V --> S3["... 96 sub-vectors in total"]
    S1 --> C1["Nearest of 256 centroids in codebook 1, stored as 1 byte"]
    S2 --> C2["Nearest of 256 centroids in codebook 2, stored as 1 byte"]
    S3 --> C3["One byte each"]
    C1 --> P["96-byte PQ code"]
    C2 --> P
    C3 --> P
```

To search, the query is **not** quantised. For each of the 96 positions, precompute the distance from the query's sub-vector to all 256 centroids, giving a 96 × 256 lookup table. The approximate distance to any stored vector is then 96 table lookups and additions instead of 768 multiplications.

PQ loses information, so systems usually **rescore** the top few hundred candidates with full-precision vectors kept on disk. IVF and PQ are often combined (IVF-PQ). Simpler relatives are **scalar quantisation** (float32 to int8, 4x smaller, small quality loss) and **binary quantisation** (one bit per dimension, compared with fast Hamming distance, almost always followed by rescoring). Some engines also store graph indexes on SSD to hold billions of vectors with modest RAM.

## The recall versus latency trade-off

Every ANN knob moves you along the same curve: search more of the index and recall rises while latency and cost rise too.

- Choose a target such as recall@10 of 0.95, measured against exact search on a sample of real queries, then find the cheapest settings that hit it.
- Re-measure as the corpus grows. Settings tuned at 1 million vectors may give lower recall at 50 million.
- Remember that ANN recall is only part of the story. A perfect index cannot help if the embedding model ranks the right chunk 40th. Measure end-to-end retrieval quality too (see [Evaluation and observability](07-evaluation-and-observability.md)).

## Metadata filtering

Real queries combine similarity with conditions: this tenant, this product, documents after a date, documents this user may see.

| Strategy | How it works | Risk |
|---|---|---|
| Post-filter | Search top-k by similarity, then drop rows that fail the filter | Selective filters can leave fewer than k results, or none. Mitigate by over-fetching. |
| Pre-filter | Find matching rows first, then search only among them | With a graph index, skipping filtered-out nodes can break connectivity. Engines often fall back to brute force over the subset, which is fine when the subset is small. |
| Filtered traversal | Apply the filter while walking the index, sometimes with filter-aware graph links | Best general behaviour. Depends on engine support. |
| Partition by key | Separate index or namespace per tenant | Strong isolation and fast, but many small indexes to manage |

For access control, the filter must be **mandatory and applied by the server** from the caller's identity, never chosen by the model or client (see [RAG systems](04-rag-systems.md)).

## A dedicated vector database or an index in your existing database

| Factor | Vector index in an existing database (for example a Postgres vector extension such as pgvector, or a search engine's vector field) | Dedicated vector database |
|---|---|---|
| Operations | No new system to run, back up and secure | Another stateful service, or a managed bill |
| Scale comfort zone | Millions to tens of millions of vectors on one node | Hundreds of millions to billions, with sharding built in |
| Filters and joins | Full SQL, transactions, joins with business tables | Metadata filters, usually no joins |
| Consistency | Vectors update in the same transaction as the source rows | Separate write path, so eventual consistency with your source of truth |
| Hybrid search | Depends on the system. Search engines are strong here | Increasingly built in |
| Vector-specific features | Fewer quantisation and tuning options | Quantisation, tiered storage, multi-tenancy, fast re-indexing |

A sensible default: if you already run Postgres or a search engine and have up to a few tens of millions of vectors, start there. Move to a dedicated system when scale, latency targets or index features demand it.

## Brute-force search in numpy

This runnable example (requires **numpy**) is an exact index with normalised vectors, top-k selection and an allow-list filter. For corpora up to a few hundred thousand vectors, something this simple is often all you need.

```python
# Requires numpy: pip install numpy
import numpy as np


def normalise(x: np.ndarray) -> np.ndarray:
    norms = np.linalg.norm(x, axis=-1, keepdims=True)
    return x / np.clip(norms, 1e-12, None)


class BruteForceIndex:
    def __init__(self, dim: int) -> None:
        self.vectors = np.empty((0, dim), dtype=np.float32)
        self.ids: list[str] = []

    def add(self, ids: list[str], vectors: np.ndarray) -> None:
        vecs = normalise(np.asarray(vectors, dtype=np.float32))
        self.vectors = np.vstack([self.vectors, vecs])
        self.ids.extend(ids)

    def search(self, query: np.ndarray, k: int = 5,
               allowed: set[str] | None = None) -> list[tuple[str, float]]:
        q = normalise(np.asarray(query, dtype=np.float32))
        scores = self.vectors @ q  # cosine similarity, since both sides are unit length
        if allowed is not None:  # pre-filter: exclude rows the caller may not see
            mask = np.fromiter((i in allowed for i in self.ids), bool, len(self.ids))
            scores = np.where(mask, scores, -np.inf)
        k = min(k, len(scores))
        top = np.argpartition(-scores, k - 1)[:k]  # O(N) selection, then sort only k
        top = top[np.argsort(-scores[top])]
        return [(self.ids[i], float(scores[i])) for i in top if np.isfinite(scores[i])]


def recall_at_k(approx: list[str], exact: list[str]) -> float:
    return len(set(approx) & set(exact)) / len(exact)


rng = np.random.default_rng(0)
index = BruteForceIndex(dim=384)
index.add([f"chunk-{i}" for i in range(10_000)], rng.normal(size=(10_000, 384)))
query = index.vectors[42] + 0.05 * rng.normal(size=384)  # a near-duplicate of chunk-42
print(index.search(query, k=3)[0][0])                     # chunk-42
print(index.search(query, k=3, allowed={"chunk-7", "chunk-9"}))
```

## Trade-offs

| Choice | Gain | Cost |
|---|---|---|
| More dimensions | Sometimes better quality | Linear growth in memory and compute |
| Exact search | Perfect recall, simple | Linear scan per query |
| HNSW | High recall, low latency, incremental inserts | High memory, awkward deletes |
| IVF | Compact, fast to build | Training step, boundary misses |
| PQ or binary quantisation | 8x to 32x less memory | Lower accuracy unless you rescore |
| Post-filtering | Simple | Too few results for selective filters |
| Separate index per tenant | Isolation, predictable latency | Many indexes to operate |

## Common mistakes

- Mixing vectors from two embedding models, or two versions of one model, in the same index.
- Forgetting to normalise when the index uses dot product, so long vectors win regardless of meaning.
- Chunks longer than the model's input limit, silently truncated so their tail is never searchable.
- Ignoring query and document prefixes that the model expects.
- Picking a model from a public leaderboard without testing it on your own queries.
- Tuning ANN settings once and never re-measuring recall as data grows.
- Post-filtering with a selective filter and returning two results when ten were expected.
- Letting the client or the LLM choose the tenant filter.
- Expecting embeddings alone to match exact codes and names. Add keyword search.

## Interview angle

When retrieval appears in a design, size it out loud: "10 million chunks at 768 float32 dimensions is about 31 GB of vectors, so we either shard HNSW across nodes or compress with int8 or PQ and rescore." Then state your recall target and how you measure it.

Likely follow-ups:

- **Cosine or dot product?** Normalise vectors, then they give identical rankings. Use dot product because it is cheapest.
- **How does HNSW find neighbours quickly?** Greedy search down a hierarchy of proximity graphs, from sparse long-range links to the dense bottom layer, examining a tiny fraction of vectors.
- **How would you cut memory by 10x?** Product or binary quantisation for the in-memory search, with full vectors on disk to rescore the top candidates.
- **How do you filter by tenant safely?** A mandatory server-side filter or a per-tenant namespace, chosen from the authenticated identity, plus tests that one tenant can never see another's chunks.
- **When is brute force enough?** Up to a few hundred thousand vectors, or when filters shrink the candidate set to a small subset.

## Related notes

- [RAG systems](04-rag-systems.md)
- [LLM fundamentals for engineers](01-llm-fundamentals-for-engineers.md)
- [Evaluation and observability](07-evaluation-and-observability.md)
- [Case study: document Q&A with RAG](11-case-study-document-qa-with-rag.md)
- [Databases and indexes](../01-fundamentals/06-databases-and-indexes.md)
- [Data structures for scale](../01-fundamentals/14-data-structures-for-scale.md)
- [Sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md)
- [Back-of-the-envelope estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md)

## Further reading

- "Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs", Malkov and Yashunin
- "Product Quantization for Nearest Neighbor Search", Jégou, Douze and Schmid
- "Matryoshka Representation Learning", Kusupati et al.
- "Dense Passage Retrieval for Open-Domain Question Answering", Karpukhin et al.
