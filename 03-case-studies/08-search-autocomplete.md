# Search autocomplete

> Autocomplete suggests the most likely complete queries as a user types each character. It is a read-heavy, latency-critical lookup: "given this prefix, return the top 5-10 completions". The design precomputes those answers offline from query logs, serves them from memory and edge caches, and layers a small real-time component on top for trending queries.

## Requirements

### Functional

- As the user types, return the top suggestions (say 8) for the current prefix, ranked mostly by popularity.
- Suggestions reflect recent behaviour: popular queries from the last few weeks, with trending queries appearing within minutes to an hour.
- Filter offensive, unsafe and personally identifying suggestions.
- Optional: per-language and per-region suggestions, personalisation (the user's own recent searches), and tolerance for small typos.

### Non-functional

- **Very low latency**: suggestions must feel instant. Target (estimate) under 100 ms end to end, so the server's share should be a few milliseconds.
- **High availability**: if autocomplete fails, search still works, but the product feels broken.
- **Scale**: one search produces several suggestion requests, one per keystroke after debouncing.
- Eventually consistent: freshness in minutes to hours is fine.

## Capacity estimate

All numbers are estimates.

| Quantity | Arithmetic | Result |
|---|---|---|
| Daily active users | assumption | 100 million |
| Searches per user per day | assumption | 10 |
| Suggestion requests per search | ~20 chars typed, client debounce leaves ~5 | 5 |
| Requests per day | 100M x 10 x 5 | 5 billion |
| Requests per second (avg) | 5B / 86,400 | ~58,000/s |
| Requests per second (peak, ~2.5x) | | ~150,000/s |
| Distinct queries kept | after dropping rare ones (below a minimum count) | ~100 million |
| Average query length | assumption | ~20 chars |
| Prefixes stored | capped at length 20, shared prefixes collapse; assume | ~500 million |
| Index size | 500M prefixes x ~8 suggestions x ~4 B ID + overhead, say ~200 B each | ~100 GB |
| Query log volume | 1B searches x ~200 B | ~200 GB/day |

100 GB is too big for one cheap server but small for a cluster, and in practice you trim it: most long prefixes are rare, so storing suggestions only for prefixes up to ~15 characters and with real traffic shrinks it substantially. Short prefixes (1-3 characters) are a tiny set that receives a large share of traffic, which is what makes caching so effective.

## API

```text
GET /v1/suggest?q=new%20yo&lang=en&region=IN&limit=8
200 Cache-Control: public, max-age=300
{"prefix": "new yo", "suggestions": ["new york", "new york times", "new york weather", ...]}
```

- The prefix is normalised before lookup: lowercase, trim and collapse whitespace, Unicode normalisation.
- Non-personalised responses are cacheable by URL, so browsers and CDNs can serve them.
- Personal suggestions (the user's own history) come from a separate endpoint or are merged on the client, so the main response stays cacheable.

## Data model

| Store | Contents | Notes |
|---|---|---|
| Query log (event stream) | `ts`, `query`, `lang`, `region`, `session_id`, `user_id` (hashed) | Raw input, retained briefly for privacy |
| `query_stats` (batch store) | `query`, `lang`, `region`, `window`, `count`, `distinct_users` | Aggregated counts per day |
| `scored_queries` | `query`, `lang`, `score` | Time-decayed popularity after filtering |
| Prefix index snapshot (blob store) | prefix -> top-k query IDs, plus a query ID -> text table | Immutable, versioned, loaded into memory |
| Trending overlay (in memory) | prefix -> recent high-velocity queries | Small, updated every minute |
| Blocklist | terms and patterns never suggested | Applied at build time and again at serve time |

## High-level design

```mermaid
flowchart LR
    subgraph ONLINE["Serving path"]
        U["Browser or app, debounced"] --> CDN["CDN edge cache"]
        CDN --> LB["Load balancer"]
        LB --> SS["Suggestion servers, index in memory"]
        SS --> TR["Trending overlay"]
    end
    subgraph OFFLINE["Build path"]
        FE["Search frontends"] -->|"query events"| LOG["Event stream"]
        LOG --> AGG["Stream aggregator, per minute counts"]
        LOG --> RAW[("Log storage")]
        RAW --> BATCH["Daily batch: count, decay, filter"]
        BATCH --> BUILD["Index builder: prefix to top-k"]
        BUILD --> SNAP[("Versioned snapshots in blob store")]
    end
    SNAP -->|"load and swap"| SS
    AGG --> TR
```

- **Build path (offline)**: query logs are aggregated, scored, filtered, and turned into a prefix index snapshot, typically daily or a few times a day.
- **Serving path (online)**: suggestion servers hold the latest snapshot in memory and answer in microseconds. Most requests never reach them, because short prefixes are served from the CDN and browser caches.
- **Trending overlay**: a stream aggregator spots queries whose counts jump in the last few minutes (a breaking news event) and feeds a small overlay that servers merge with the snapshot.

## Deep dives

### 1. Trie vs prefix index

A **trie** (prefix tree) is a tree where each edge is a character and each path from the root spells a prefix. Finding all completions of `new yo` means walking six edges and then searching the subtree below. That search is the problem: under `n` there are millions of queries. The fix is to **store the precomputed top-k at every node**, so a lookup is a walk of length L (the prefix length) followed by reading a short list.

| Structure | Lookup | Memory | Updates | Fits where |
|---|---|---|---|---|
| Trie with top-k per node | O(L) walk + read list | High (pointers per node), compressible | Update touches every ancestor of a query | In-memory serving, one machine or a shard |
| Hash map prefix -> top-k | O(1) | Higher (every prefix stored as a full string) | Same as trie | Key-value stores, easy sharding and caching |
| Sorted query list + binary search | O(log n) to find the range, then scan for top-k | Lowest | Rebuild | Small vocabularies, no precomputed top-k |
| Search engine prefix queries (edge n-grams) | Index lookup | Medium | Incremental | When you already run a search cluster |

A pointer-based trie is memory hungry. Production systems compress chains of single-child nodes into one edge (a **radix tree**), store nodes in flat arrays, and refer to queries by integer IDs. The flat hash map is often simpler to operate: build it offline, store it in a key-value store or memory-mapped file, and shard by prefix.

A runnable trie that builds top-k at every node, bottom up:

```python
import heapq
from dataclasses import dataclass, field


@dataclass
class Node:
    children: dict[str, "Node"] = field(default_factory=dict)
    score: float = 0.0                                   # > 0 if a whole query ends here
    top: list[tuple[float, str]] = field(default_factory=list)


class Autocomplete:
    def __init__(self, k: int = 5) -> None:
        self.k = k
        self.root = Node()

    def add(self, query: str, score: float) -> None:
        node = self.root
        for ch in query:
            node = node.children.setdefault(ch, Node())
        node.score += score

    def build(self) -> None:
        """Compute top-k at every node from its own score and its children's top-k."""
        def visit(node: Node, prefix: str) -> None:
            candidates = [(node.score, prefix)] if node.score > 0 else []
            for ch, child in node.children.items():
                visit(child, prefix + ch)
                candidates.extend(child.top)
            node.top = heapq.nsmallest(self.k, candidates, key=lambda c: (-c[0], c[1]))
        visit(self.root, "")

    def suggest(self, prefix: str) -> list[str]:
        node = self.root
        for ch in prefix.lower():
            node = node.children.get(ch)
            if node is None:
                return []
        return [query for _, query in node.top]


if __name__ == "__main__":
    ac = Autocomplete(k=3)
    for q, s in [("new york", 900), ("new york times", 700), ("news", 1200),
                 ("new york weather", 400), ("netflix", 2000), ("nest thermostat", 150)]:
        ac.add(q, s)
    ac.build()
    print(ac.suggest("ne"))        # ['netflix', 'news', 'new york']
    print(ac.suggest("new y"))     # ['new york', 'new york times', 'new york weather']
    print(ac.suggest("xyz"))       # []
```

The build merges each node's children's top-k lists, so each node does work proportional to (number of children x k), not to the size of its subtree. The recursion depth equals the longest query, which is fine for queries but would need an explicit stack for very long strings.

### 2. Scoring and top-k per prefix

Raw all-time counts make suggestions stale: last year's big event stays on top forever. Use a **time-decayed score**: each day's count is weighted by how old it is.

```text
score(query) = sum over days d of count(query, d) x 0.5 ^ (age_in_days(d) / half_life_days)
```

With a 7-day half-life, a search from a week ago counts half as much as one today. The half-life is a product knob: shorter makes suggestions more reactive and noisier.

Other signals folded into ranking: whether users who saw the suggestion clicked it (suggestions that are never chosen should sink), whether the query led to a successful search (results clicked), language and region match, and freshness boosts from the trending overlay. Ranking at serve time is limited to merging the snapshot's top-k with the overlay and the user's history, because the latency budget is a few milliseconds.

### 3. Data collection, offline build and online updates

**Collection pipeline:**

1. Search frontends emit an event for each **submitted** search (not each keystroke; partial prefixes are not queries).
2. Normalise queries and drop obvious junk (very long strings, strings that look like emails, phone numbers or card numbers).
3. Count per day per language and region, and count **distinct users**, not just events. A bot or a single user repeating a query 10,000 times should not make it a suggestion.
4. Apply a **minimum distinct-user threshold** before any query can be suggested. This protects privacy: a query typed by one person (which might contain their name or address) must never be suggested to others.
5. Filter against the blocklist and safety classifiers, and apply manual overrides.

**Offline build vs online update:**

| | Offline rebuild | Online incremental update |
|---|---|---|
| How | Batch job builds a fresh index, servers swap to it atomically | Each new query updates counts and the top-k of every ancestor node |
| Freshness | Hours | Seconds |
| Complexity | Low: immutable snapshots, easy rollback, easy to test | High: concurrent writes to shared nodes, locking, drift |
| Cost per query | None at query time | L node updates per query (L = query length) |
| Safety | Review and filter before publishing | Harmful trending queries can appear before filters catch them |

The common answer is **both**: an offline snapshot for the bulk of suggestions, and a small online **trending overlay** for queries whose recent rate far exceeds their usual rate. Servers merge the two at query time. Snapshots are versioned in a blob store; a server downloads the new one, loads it alongside the old one, and switches atomically, so there is never a half-loaded index. Rolling back means pointing to the previous version.

### 4. Caching at the edge, and typo tolerance

**Caching.** Prefix traffic is extremely skewed: the 1-3 character prefixes are a few hundred thousand keys that cover a large share of requests. Three cache layers:

- **Client**: debounce keystrokes (wait ~100-150 ms after typing stops before requesting), cache responses for the session, and when the user extends a prefix whose cached list has fewer than k results, filter that list locally instead of asking again.
- **CDN edge**: non-personalised responses with `Cache-Control: max-age` of a few minutes. A cache hit is answered from a nearby edge location, saving the round trip to your servers. The cache key must include language and region.
- **Server memory**: the index itself is in memory, so a server-side cache adds little.

Personalisation breaks edge caching, so keep the shared response cacheable and merge the user's own recent searches on the client or from a small per-user endpoint.

**Typo tolerance** (briefly). Users mistype (`new yrok`). Options, from cheap to expensive:

- Only for longer prefixes (fuzzy matching on 2-character prefixes returns noise).
- Generate candidates within edit distance 1 (one insertion, deletion, substitution or transposition), weighted by keyboard adjacency, and look those up too.
- A deletion index (store each query's variants with one character deleted) makes edit-distance-1 lookups fast at the cost of more memory.
- Fuzzy walk of the trie with an error budget, pruning branches once the budget is spent.

Fuzzy results should rank below exact prefix matches unless they are much more popular.

## Scaling and failure handling

- **Replicate, then shard.** If the trimmed index fits in one server's memory, give every server the full copy and scale by adding replicas; there is no cross-shard fan-out. Shard only if it does not fit.
- **Sharding by prefix** needs care: sharding by first letter is badly skewed (far more queries start with `s` than `x`). Shard by hash of the first two or three characters, or by ranges sized from measured traffic.
- **Hot prefixes** are handled by the CDN; servers see the long tail.
- **Bad snapshot**: validate each new snapshot (size, sample queries, blocklist checks) before servers load it, roll out gradually, and keep the previous version for instant rollback.
- **Pipeline outage**: servers keep serving the last good snapshot. Suggestions get slightly stale; nothing breaks.
- **Emergency removal**: a serve-time blocklist lets you remove a harmful suggestion within minutes without waiting for a rebuild.

## Trade-offs

| Decision | Option A | Option B | Usual choice |
|---|---|---|---|
| Index structure | Trie with top-k (compact sharing of prefixes) | Hash map prefix -> top-k (simple, KV-friendly) | Either; hash map for operational simplicity |
| Freshness | Offline rebuild (safe, hours) | Online updates (fresh, complex) | Offline snapshot plus trending overlay |
| Ranking signal | Raw counts | Time-decayed, distinct-user counts | Decayed and distinct |
| Personalisation | Server-side (better results, uncacheable) | Client-side merge (cacheable) | Client-side merge |
| Distribution | Full replicas (simple, no fan-out) | Sharded (bigger index) | Replicas while it fits |

## Common mistakes

- Searching the subtree at request time instead of precomputing top-k per prefix.
- Logging every keystroke as a query, which fills the index with partial words.
- Counting events instead of distinct users, so one bot can promote a query.
- No minimum-user threshold, leaking one person's private query to everyone.
- Updating a shared trie in place on every query at 50,000 writes per second.
- Making responses personalised by default, which defeats CDN caching.
- Sharding by first letter and ending up with one overloaded shard.

## Interview angle

State the latency budget and the read-heavy, skewed traffic first; they justify precomputation and caching. Then draw the two paths (build and serve) and explain top-k per node.

- **Why precompute top-k at each node?** So a lookup is a walk of the prefix length plus reading a short list, independent of how many queries share the prefix.
- **How do trending queries show up quickly if the index is rebuilt daily?** A stream aggregator detects spikes and feeds a small in-memory overlay that servers merge with the snapshot.
- **How do you keep it from suggesting something offensive or private?** Distinct-user thresholds, blocklists and classifiers at build time, a serve-time blocklist for emergencies, and review before snapshots go live.
- **Where do you cache?** Client (debounce and local filtering), CDN for short non-personalised prefixes, and the index itself in server memory.
- **How would you handle typos?** Edit-distance-1 candidates or a deletion index for longer prefixes, ranked below exact matches.

## Related notes

- [Back-of-the-envelope estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md)
- [Caching and CDNs](../01-fundamentals/05-caching-and-cdns.md)
- [Sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md)
- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Data structures for scale](../01-fundamentals/14-data-structures-for-scale.md)
- [News feed](04-news-feed.md)
