# Databases and indexes

> Choosing a database means matching its data model, consistency guarantees and storage engine to your access patterns. Indexes are the main lever for making the queries you run often fast, at the cost of slower writes and more storage.

## Why it matters

The database is usually the hardest part of a system to scale and the hardest to change later. Picking a key-value store when you need multi-row transactions, or a relational database when you need to ingest a million time-series points per second, creates pain that no amount of application code fixes. And inside any database, a missing index can turn a 2 ms query into a 20 second table scan.

## Types of databases

| Type | Data model | Strengths | Weaknesses | Pick it when | Examples |
|---|---|---|---|---|---|
| Relational | Tables with rows, columns, foreign keys, SQL | Transactions, joins, constraints, flexible queries | Horizontal write scaling needs sharding work | Default for business data: users, orders, payments | PostgreSQL, MySQL |
| Document | JSON-like documents grouped in collections | Flexible schema, whole object read in one go | Joins and multi-document transactions are weaker or costlier | Self-contained aggregates (a product with its variants), evolving schemas | MongoDB, Couchbase |
| Key-value | Opaque value looked up by key | Very fast, simple, easy to partition | Queries only by key | Sessions, caches, feature flags, carts | Redis, DynamoDB (also document-like) |
| Wide-column | Rows keyed by partition key, sorted by clustering key, sparse columns | Huge write throughput, linear scale-out, multi-datacenter | Must design tables per query, limited ad hoc querying | Messages, activity logs, IoT data at very large scale | Cassandra, ScyllaDB, HBase, Bigtable |
| Graph | Nodes and edges with properties | Multi-hop relationship queries | Harder to shard, niche tooling | Social graphs, fraud rings, recommendations | Neo4j, Amazon Neptune |
| Time-series | Timestamped points per series | Compression, downsampling, time-window queries | Poor at general updates | Metrics, monitoring, sensor data | Prometheus, InfluxDB, TimescaleDB |
| Search engine | Inverted index over documents | Full-text search, relevance ranking, facets | Not a primary store, eventually consistent | Search boxes, log search | Elasticsearch, OpenSearch |

Rules of thumb:

- Start relational unless you have a concrete reason not to. Modern relational databases also store JSON, do full-text search and scale vertically a long way.
- Choose by access pattern. "We look up by user ID and read the latest 50 messages" fits a wide-column store; "we need to report revenue by region and product for any date range" fits relational or an analytical warehouse.
- Polyglot persistence (several stores, each for what it does best) is normal, but each extra database is another system to operate, back up and keep consistent.

## ACID

ACID describes the guarantees of a **transaction**, a group of reads and writes treated as one unit.

- **Atomicity:** all of the transaction's writes happen, or none do. A crash halfway through leaves no partial update.
- **Consistency:** the transaction moves the database from one valid state to another, respecting constraints (foreign keys, uniqueness, checks). Largely the application's job, helped by constraints.
- **Isolation:** concurrent transactions do not see each other's intermediate states, to a degree set by the isolation level.
- **Durability:** once committed, data survives crashes. Usually achieved by writing to a write-ahead log (WAL) and flushing it to disk before acknowledging, plus replication.

The classic example is a transfer: debit account A and credit account B. Without atomicity, a crash between the two loses money. Without isolation, a concurrent reader could see the money in neither account.

## Isolation levels and anomalies

Full isolation (every transaction behaves as if it ran alone) is expensive, so databases offer weaker levels. Each level allows certain **anomalies**:

- **Dirty read:** reading another transaction's uncommitted write, which may later roll back.
- **Non-repeatable read:** reading the same row twice in one transaction and getting different values, because another transaction committed in between.
- **Phantom read:** running the same range query twice and getting a different set of rows, because another transaction inserted or deleted matching rows.
- **Lost update:** two transactions read a value, both modify it, both write; one update silently overwrites the other (two clicks each adding 1 to a counter that ends up only 1 higher).
- **Write skew:** two transactions read overlapping data, make decisions based on it, and write different rows, together breaking a rule. Example: a hospital requires at least one doctor on call; two on-call doctors each check "is someone else on call?", both see yes, and both go off call.

| Level | Dirty read | Non-repeatable read | Phantom read | Lost update | Write skew |
|---|---|---|---|---|---|
| Read uncommitted | Possible | Possible | Possible | Possible | Possible |
| Read committed | Prevented | Possible | Possible | Possible | Possible |
| Repeatable read | Prevented | Prevented | Possible (per SQL standard) | Varies by engine | Possible |
| Snapshot isolation | Prevented | Prevented | Prevented for reads | Prevented in some engines | Possible |
| Serializable | Prevented | Prevented | Prevented | Prevented | Prevented |

Engine reality differs from the SQL standard's names, so check your database:

- PostgreSQL's default is Read Committed. Its Repeatable Read is snapshot isolation (each transaction reads from a consistent snapshot) and aborts one of two transactions that update the same row, preventing lost updates. Its Serializable level adds detection of write skew and aborts one transaction.
- MySQL with InnoDB defaults to Repeatable Read. Plain reads use a snapshot, but a read-modify-write can still lose an update unless you lock the row with `SELECT ... FOR UPDATE`.

Practical defenses when you are not at Serializable:

```sql
-- Atomic update: let the database do the read-modify-write.
UPDATE counters SET value = value + 1 WHERE id = 7;

-- Explicit lock for read-then-decide logic.
BEGIN;
SELECT balance FROM accounts WHERE id = 42 FOR UPDATE;
UPDATE accounts SET balance = balance - 500 WHERE id = 42;
COMMIT;

-- Optimistic concurrency: only write if nobody changed the row since we read it.
UPDATE documents SET body = 'new text', version = version + 1
WHERE id = 9 AND version = 3;   -- 0 rows updated means retry
```

Serializable transactions must be retried on serialization failure, so application code needs a retry loop.

## Storage engines: B-tree vs LSM-tree

A storage engine decides how data is laid out on disk. Two families dominate.

**B-tree:** data lives in fixed-size pages (commonly 4 to 16 KB) organized as a balanced tree. A lookup walks from the root to a leaf, typically 3 or 4 levels even for billions of rows. Updates modify pages in place, protected by a write-ahead log for crash safety. Used by most relational databases.

**LSM-tree (log-structured merge-tree):** writes go to a WAL and an in-memory sorted table (memtable). When the memtable fills, it is flushed to disk as an immutable sorted file (SSTable). Background **compaction** merges files and discards overwritten or deleted values. Reads check the memtable and then files from newest to oldest; **Bloom filters** let reads skip files that cannot contain the key.

```mermaid
flowchart LR
    W["Write"] --> WAL["Append to WAL on disk"]
    W --> MT["Insert into memtable (sorted, in memory)"]
    MT -->|"memtable full"| L0["Flush to SSTable level 0"]
    L0 -->|"compaction"| L1["Level 1 sorted files"]
    L1 -->|"compaction"| L2["Level 2 sorted files"]
    R["Read"] --> MT
    R --> BF["Bloom filter per file"]
    BF -->|"maybe present"| L0
    BF -->|"maybe present"| L1
```

| | B-tree | LSM-tree |
|---|---|---|
| Write pattern | Random in-place page writes | Sequential appends, batched |
| Write throughput | Good | Excellent |
| Point reads | Predictable, one tree walk | May check several files, mitigated by Bloom filters and caches |
| Range scans | Excellent | Good, but merges across levels |
| Write amplification | Whole page rewritten for a small change | Data rewritten during each compaction |
| Space | Some fragmentation and free space in pages | Compresses well, but obsolete versions wait for compaction |
| Latency risk | Page splits, vacuum or purge work | Compaction can cause latency spikes |
| Examples | PostgreSQL, MySQL InnoDB, SQLite | RocksDB, LevelDB, Cassandra, ScyllaDB, HBase |

Short version: B-trees for read-heavy, transactional workloads with range queries; LSM-trees for write-heavy workloads such as logs, metrics and messaging.

## Indexes

An **index** is an extra data structure (usually a B-tree) that maps column values to row locations, so the database can find rows without scanning the whole table. Every index speeds up some reads and slows down every write to that table, because the index must be updated too.

### Single-column and composite indexes

```sql
CREATE TABLE orders (
    id          BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status      TEXT   NOT NULL,
    created_at  TIMESTAMP NOT NULL,
    total_cents BIGINT NOT NULL
);

-- Composite index: sorted by customer_id, then status, then created_at.
CREATE INDEX idx_orders_cust_status_created
    ON orders (customer_id, status, created_at);
```

A composite index is like a phone book sorted by last name, then first name. You can find everyone named "Sharma" quickly, and "Sharma, Priya" even faster, but the book is useless for finding every "Priya".

### The leftmost-prefix rule

The index above can be used to seek on any **leftmost prefix** of its columns:

```sql
-- Uses the index fully (equality on first two, range on the third).
SELECT * FROM orders
WHERE customer_id = 42 AND status = 'paid' AND created_at > '2026-01-01';

-- Uses the index on customer_id only. status is not constrained,
-- so created_at cannot be used to seek, only to filter.
SELECT * FROM orders WHERE customer_id = 42 AND created_at > '2026-01-01';

-- Cannot seek with this index: customer_id, the first column, is missing.
SELECT * FROM orders WHERE status = 'paid';
```

Ordering guidance for composite indexes:

- Put columns used with **equality** first, and the column used for a **range** or `ORDER BY` last. Once the index hits a range condition, columns after it cannot narrow the seek.
- Among equality columns, put the one shared by the most queries first, so one index serves several queries.
- An index also delivers sorted output: `WHERE customer_id = 42 AND status = 'paid' ORDER BY created_at DESC LIMIT 20` reads 20 index entries and stops, with no sort step.

Some engines can partially work around a missing leading column (for example with skip scans), but do not design around that.

### Covering indexes

If an index contains every column a query needs, the database answers from the index alone, an **index-only scan**, without visiting the table.

```sql
-- PostgreSQL syntax: INCLUDE adds non-key columns to the index leaf entries.
CREATE INDEX idx_orders_cust_created_cover
    ON orders (customer_id, created_at) INCLUDE (total_cents);

-- Answered entirely from the index.
SELECT created_at, total_cents FROM orders
WHERE customer_id = 42 ORDER BY created_at DESC LIMIT 20;
```

In MySQL InnoDB, every secondary index automatically contains the primary key, so queries needing only indexed columns plus the primary key are already covered.

### Index hygiene

- Use `EXPLAIN` (or `EXPLAIN ANALYZE`) to confirm the plan. Look for sequential scans on large tables and for sort steps on hot queries.
- Index for selective conditions. An index on a boolean column where 50% of rows are true rarely helps; a **partial index** such as `WHERE status = 'pending'` often does.
- Wrapping an indexed column in a function (`WHERE lower(email) = ...`) prevents index use unless you create an index on that expression.
- Remove unused indexes. Each one costs write throughput, memory and disk.

## The N+1 query problem

**N+1 queries** happen when code fetches a list with one query, then runs one more query per item. Fifty authors become 51 round trips. ORMs make this easy to write by accident because lazy-loaded relationships look like plain attribute access.

This runs as-is and counts the queries:

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT);
CREATE TABLE books (id INTEGER PRIMARY KEY, author_id INTEGER, title TEXT);
CREATE INDEX idx_books_author ON books (author_id);
""")
db.executemany("INSERT INTO authors VALUES (?, ?)", [(i, f"author {i}") for i in range(1, 101)])
db.executemany("INSERT INTO books VALUES (?, ?, ?)",
               [(i, (i % 100) + 1, f"book {i}") for i in range(1, 501)])

queries = 0


def run(sql: str, params: tuple = ()) -> list[tuple]:
    global queries
    queries += 1
    return db.execute(sql, params).fetchall()


# N+1: one query for the list, then one query per author.
queries = 0
for author_id, _ in run("SELECT id, name FROM authors"):
    run("SELECT title FROM books WHERE author_id = ?", (author_id,))
print("N+1 pattern:", queries, "queries")              # 101

# Fix 1: a single JOIN.
queries = 0
rows = run("SELECT a.id, a.name, b.title FROM authors a JOIN books b ON b.author_id = a.id")
print("JOIN:", queries, "query,", len(rows), "rows")   # 1 query, 500 rows

# Fix 2: batch load with IN (what ORM prefetch features and GraphQL DataLoaders do).
queries = 0
ids = [a[0] for a in run("SELECT id, name FROM authors")]
marks = ",".join("?" * len(ids))
run(f"SELECT author_id, title FROM books WHERE author_id IN ({marks})", tuple(ids))
print("Batched IN:", queries, "queries")               # 2
```

In memory, 101 queries are fast. Over a network at ~0.5 ms per round trip plus query time, they cost tens of milliseconds, and with 10,000 items the page becomes unusable. Watch for it in query logs: the same statement repeated many times per request.

## Normalization vs denormalization

**Normalization** organizes data so each fact is stored once:

- **First normal form (1NF):** each column holds a single value; no lists inside a column, no repeating column groups.
- **Second normal form (2NF):** every non-key column depends on the whole primary key, not part of a composite key.
- **Third normal form (3NF):** non-key columns depend only on the key, not on other non-key columns (store `city_id`, not both `zip_code` and a `city` derived from it).

Normalized data has no update anomalies: changing an author's name is one write. The cost is joins at read time.

**Denormalization** deliberately duplicates data to make reads cheaper: storing `author_name` on each post, keeping a `comment_count` column instead of counting, or precomputing a user's feed. The cost is that every copy must be kept in sync, through transactions, triggers, or asynchronous jobs that tolerate brief inconsistency.

| | Normalized | Denormalized |
|---|---|---|
| Reads | Joins needed | Fast, fewer lookups |
| Writes | One place to update | Many copies to update |
| Consistency | Easy | Must be maintained |
| Storage | Smaller | Larger |
| Fits | Transactional systems, evolving queries | Read-heavy paths, NoSQL stores without joins, analytics |

Common approach: normalize the source of truth, then denormalize into caches, read models or search indexes for hot read paths.

## Trade-offs

| Decision | Option | Cost you accept |
|---|---|---|
| Relational vs NoSQL | Relational | Sharding effort at very high write scale |
| | Wide-column or key-value | Query flexibility and multi-row transactions |
| Isolation | Read committed | Must handle lost updates and write skew yourself |
| | Serializable | Lower throughput, retries on conflicts |
| Engine | B-tree | Lower write throughput |
| | LSM-tree | Read and compaction overhead |
| Indexes | More indexes | Slower writes, more storage |
| Schema | Denormalized | Keeping copies in sync |

## Common mistakes

- Choosing NoSQL "for scale" when the data fits comfortably in one relational database.
- Assuming the default isolation level prevents lost updates. It usually does not.
- Indexing every column individually instead of designing composite indexes for real queries.
- Ordering a composite index with the range column first.
- Using `SELECT *` on hot paths, which defeats covering indexes and moves extra bytes.
- Shipping ORM code without looking at the generated queries, then discovering N+1 in production.
- Denormalizing without a plan for keeping the copies consistent.

## Interview angle

When you draw the data store, say which kind and why, name the primary key and the main index, and mention the access pattern it serves: "Orders in PostgreSQL, primary key `id`, composite index on `(customer_id, created_at)` for the order history page."

Likely follow-ups:

- **"SQL or NoSQL?"** Relational when you need transactions, joins and flexible queries; a wide-column or key-value store when access is by a known key at very high write volume and you can design tables per query.
- **"Two users buy the last item at the same time. What happens?"** Use an atomic conditional update (`UPDATE ... SET stock = stock - 1 WHERE id = ? AND stock > 0`) or `SELECT ... FOR UPDATE`, and check the affected row count.
- **"Why is this query slow even though the column is indexed?"** The index may not match the leftmost prefix, the condition may wrap the column in a function, the index may be unselective, or the planner chose a scan. Check `EXPLAIN`.
- **"B-tree or LSM for a write-heavy log?"** LSM: sequential writes and batching, with compaction cost paid in the background.
- **"When would you denormalize?"** On a hot read path where joins are too slow or impossible (across shards), accepting the work of keeping copies in sync.

## Related notes

- [Replication](07-replication.md)
- [Sharding and consistent hashing](08-sharding-and-consistent-hashing.md)
- [Consistency, CAP and consensus](09-consistency-cap-and-consensus.md)
- [Caching and CDNs](05-caching-and-cdns.md)
- [Data structures for scale](14-data-structures-for-scale.md)
- [Payment system](../03-case-studies/06-payment-system.md)
- [Embeddings and vector search](../04-llm-systems/03-embeddings-and-vector-search.md)
