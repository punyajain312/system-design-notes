# News feed

> A news feed shows each user a stream of recent posts from the accounts they follow, usually ranked. The central decision is when to assemble each feed: when a post is written (fan-out on write), when a feed is read (fan-out on read), or a hybrid that treats accounts with millions of followers differently.

## Requirements

### Functional

- Users publish posts (text plus references to uploaded media).
- Users follow and unfollow other users.
- The home feed shows posts from followed accounts, newest first or ranked by relevance.
- Infinite scroll: the feed loads in pages as the user scrolls.
- Each post shows its author, like count and comment count.

### Non-functional

- **Fast reads**: feed load under ~300 ms p99 (estimate target). Feeds are read far more often than posts are written.
- **Eventual consistency is fine**: a new post may take a few seconds to appear in followers' feeds.
- **Highly available**: showing a slightly stale feed is better than showing an error.
- **Handles skew**: some accounts have 100 followers, a few have 100 million.

## Capacity estimate

All numbers are estimates.

| Quantity | Arithmetic | Result |
|---|---|---|
| Daily active users | assumption | 300 million |
| Feed loads per user per day | assumption | 10 |
| Feed reads per second (avg) | 300M x 10 / 86,400 | ~35,000/s |
| Feed reads per second (peak, 3x) | | ~100,000/s |
| Posts per day | 10% of DAU post once | 30 million |
| Posts per second (avg) | 30M / 86,400 | ~350/s |
| Average followers per poster | assumption | 200 |
| Feed inserts with fan-out on write | 30M x 200 | 6 billion/day, ~70,000/s |
| One celebrity post, 50M followers | 50M inserts at ~1M inserts/s across the fan-out fleet | ~50 s of fleet capacity |
| Feed cache per user | 500 post IDs x (8 B ID + 8 B score) | ~8 KB |
| Feed cache, all DAU | 300M x 8 KB | ~2.4 TB across a cache cluster |

Two things stand out. Average fan-out is cheap (70k inserts/s is manageable), but a single celebrity post is a burst of tens of millions of writes. And storing only IDs keeps the feed cache in the low terabytes; storing full posts per follower would be hundreds of times larger.

## API

```text
POST /v1/posts                    {"text": "...", "media_ids": ["m1"]}  -> 201 {"post_id": "..."}
POST /v1/users/{id}/follow        -> 204
DELETE /v1/users/{id}/follow      -> 204
GET  /v1/feed?limit=20&cursor=<opaque>
     200 {"items": [{"post_id": "...", "author": {...}, "text": "...", "like_count": 41, ...}],
          "next_cursor": "eyJzIjoxNzM0MzQ..."}
```

The cursor is opaque to clients: a base64 string the server decodes. That lets you change what it contains later without breaking clients.

## Data model

**`posts`** (sharded by `post_id`)

| Column | Notes |
|---|---|
| `post_id` | Snowflake-style 64-bit ID: timestamp in the high bits, so IDs sort roughly by time |
| `author_id` | indexed (author's own timeline) |
| `text`, `media_refs`, `created_at` | |

**`follows`** (the social graph), stored twice so both directions are a single-partition read:

| Table | Partition key | Clustering | Used for |
|---|---|---|---|
| `followers` | `followee_id` | `follower_id` | Fan-out: who should get this post |
| `following` | `follower_id` | `followee_id` | Fan-out on read: whose posts to fetch |

**Feed cache**: a Redis sorted set per user, `feed:{user_id}`, mapping `post_id` to a score (creation time or rank). Capped at ~500 entries with `ZREMRANGEBYRANK`. It holds IDs only.

**Counters**: like and comment counts in a separate counter store, updated asynchronously. Never recount with `COUNT(*)` on read.

**`user_stats`**: follower count per user, used to decide who counts as a celebrity.

## High-level design

```mermaid
flowchart LR
    subgraph WRITE["Write path"]
        P["Post service"] --> PDB[("Posts DB")]
        P --> EV["post_created events"]
        EV --> FO["Fan-out workers"]
        FO --> G[("Follower graph")]
        FO --> FC[("Feed cache, sorted set per user")]
    end
    subgraph READ["Read path"]
        FS["Feed service"] --> FC
        FS --> CEL["Celebrity post fetch"]
        CEL --> PDB
        FS --> RK["Ranker"]
        FS --> HY["Hydration: posts, users, counters caches"]
    end
    CLIENT["Client"] --> FS
    CLIENT --> P
```

**Write path**: the post service stores the post and emits a `post_created` event. Fan-out workers read the author's followers in pages and push the `post_id` into each active follower's feed cache, skipping celebrity authors (deep dive 1).

**Read path**: the feed service reads the user's precomputed list of post IDs, merges in recent posts from any celebrities the user follows, ranks the candidates, then **hydrates** them, meaning it fetches full post bodies, author names and counters from their own caches in batched requests.

Separating IDs from content is the key structural choice. A post's text or like count changes in one place, and every feed that references it sees the change.

## Deep dives

### 1. Fan-out on write, on read, or hybrid

**Fan-out on write (push model)**: when Alice posts, insert her post ID into every follower's feed. Reading a feed is then a single sorted-set read.

**Fan-out on read (pull model)**: store nothing per follower. When Bob opens his feed, fetch recent posts from everyone he follows and merge them.

| | Fan-out on write | Fan-out on read |
|---|---|---|
| Read cost | One cache read, very fast | N author lookups plus a merge per feed load |
| Write cost | One insert per follower | One insert total |
| Celebrity posts | Millions of inserts per post | No problem |
| Users who follow thousands | No problem | Slow merges |
| Inactive users | Wasted inserts into feeds nobody reads | No waste |
| Freshness | Delay while fan-out runs | Always current |

Neither works alone at scale. The **hybrid** used by large social networks:

- Authors below a threshold (say 100,000 followers) are fanned out on write.
- Authors above it ("celebrities") are not. Their posts are fetched at read time and merged in. A typical user follows only a handful of celebrities, so this is a few extra lookups per feed load, and celebrity posts are cached heavily because millions of readers want the same ones.
- Inactive users (no login for 30 days) are skipped during fan-out. When they return, their feed is rebuilt with a pull, and they rejoin the push path.

The merge on read is a k-way merge of already-sorted lists:

```python
import heapq
from itertools import islice


def merge_feed(pushed: list[tuple[int, str]],
               celebrity_timelines: list[list[tuple[int, str]]],
               limit: int) -> list[str]:
    """Each list holds (created_at_ms, post_id), newest first. Returns post IDs, newest first."""
    streams = [pushed, *celebrity_timelines]
    merged = heapq.merge(*streams, key=lambda item: item[0], reverse=True)
    seen: set[str] = set()
    out: list[str] = []
    for _, post_id in merged:
        if post_id not in seen:           # the same post can arrive twice, e.g. after a reshare
            seen.add(post_id)
            out.append(post_id)
        if len(out) == limit:
            break
    return out


if __name__ == "__main__":
    pushed = [(1_000_900, "p9"), (1_000_500, "p5"), (1_000_100, "p1")]
    celeb = [[(1_000_700, "c7"), (1_000_300, "c3")]]
    print(merge_feed(pushed, celeb, limit=4))   # ['p9', 'c7', 'p5', 'c3']
```

**Unfollows and deletes**: with fan-out on write, deleted posts and unfollowed authors stay in feed caches. Do not chase them down across millions of sorted sets. Filter at read time: hydration drops deleted posts, and the ranker drops authors the user no longer follows.

### 2. Feed storage

- **Store IDs, not content.** 16 bytes per entry versus kilobytes per post.
- **Cap the length.** Keep the newest ~500 entries. Almost nobody scrolls further; if they do, fall back to fan-out on read for older pages.
- **Only cache feeds of active users.** The cache is a performance layer, not the source of truth. If a user's feed is missing, rebuild it from the follow graph and recent posts, then cache it.
- **Fan-out writes are batched**: workers use pipelined `ZADD` calls grouped by cache shard, and process follower lists in pages of a few thousand so one big author does not monopolise a worker.
- **Separate queues by author size**: give mid-size authors (10k to 100k followers) their own fan-out queue so a few of them cannot delay delivery of posts from normal users.

### 3. Ranking basics

A reverse-chronological feed is easy to reason about. Most products rank instead, to show the most relevant posts first. Ranking runs as a pipeline:

1. **Candidate generation**: gather a few hundred to a few thousand candidates, from the pushed feed, celebrity posts, and sometimes recommended posts from accounts the user does not follow.
2. **Feature lookup**: for each candidate, fetch signals such as author affinity (how often this user interacts with this author), post age, engagement so far, and media type.
3. **Scoring**: a model predicts the chance of engagement. A simple hand-written version looks like `score = affinity x type_weight x engagement_boost x decay(age)`, with `decay(age) = 0.5 ^ (age_hours / half_life_hours)`.
4. **Re-ranking**: apply rules after scoring, such as no more than two posts in a row from one author, and mixing media types.

Ranking is expensive, so rank once per session (or every few minutes) and store the ranked list, rather than re-ranking on every page request. That also makes pagination stable.

### 4. Pagination with cursors and caching

**Why not `?page=3` (offset pagination)?** The feed changes while the user scrolls. If five new posts arrive between page 1 and page 2, offset-based page 2 starts five items earlier, and the user sees duplicates. Deletions cause skipped items. Large offsets also force the store to skip over everything before them.

**Cursor pagination** passes the position of the last item seen:

- Chronological feed: cursor = (`created_at`, `post_id`) of the last item. The next page is "items strictly older than this", with `post_id` breaking ties between equal timestamps. New posts at the top do not shift anything.
- Ranked feed: rank once per session, store the ranked ID list under a `session_id` with a TTL, and make the cursor (`session_id`, offset into that frozen list). Positions stay stable because the list does not change.

New posts that arrive while the user is scrolling show up as a "new posts" banner at the top, fetched with a "newer than the first item" query.

**Caching layers in this design:**

| Cache | Contents | Invalidation |
|---|---|---|
| Feed cache | post IDs per user | append on fan-out, rebuild on miss |
| Post cache | post body by `post_id` | write-through on edit or delete |
| User cache | name, avatar by `user_id` | short TTL plus delete on profile change |
| Counter cache | like and comment counts | updated asynchronously, approximate is fine |
| Celebrity timeline cache | last N posts per celebrity | append on post |

Hydration is the hidden cost: 20 posts per page can mean 20 post lookups, 20 user lookups and 20 counter lookups. Always use batched multi-get calls (`MGET`), never one call per item.

## Scaling and failure handling

- **Fan-out lag**: monitor the age of the oldest unprocessed `post_created` event. If it grows, add workers; posts still appear because the author's own timeline and celebrity paths do not depend on fan-out.
- **Feed cache loss**: a lost shard means slower feed loads while feeds are rebuilt on read, not lost data. Rate limit rebuilds to protect the posts database.
- **Hot celebrity posts**: millions of reads for one post hit one cache key. Replicate hot keys across cache nodes or hold them in each feed server's local memory for a few seconds.
- **Graph store**: the followers table for a celebrity is a very wide partition. Page through it and split it into sub-partitions for the largest accounts.
- **Degradation**: if the ranker is slow or down, fall back to chronological order. A feed that loads is better than a perfect feed that times out.

## Trade-offs

| Decision | Option A | Option B | Usual choice |
|---|---|---|---|
| Feed assembly | Fan-out on write (fast reads) | Fan-out on read (cheap writes) | Hybrid by follower count |
| Feed cache contents | Post IDs (small, always fresh content) | Full posts (one read, stale and huge) | IDs plus hydration |
| Order | Chronological (simple, predictable) | Ranked (engagement, complex) | Ranked with chronological fallback |
| Pagination | Offset (simple) | Cursor (stable under change) | Cursor |
| Deletes and unfollows | Purge from all feeds | Filter at read time | Filter at read time |

## Common mistakes

- Choosing pure fan-out on write and never mentioning celebrities.
- Choosing pure fan-out on read and ignoring how slow it is for users following thousands of accounts.
- Storing full post objects in every follower's feed.
- Using offset pagination on a feed that changes every second.
- Hydrating posts one at a time instead of in batches.
- Fanning out to users who have not opened the app in months.
- Re-ranking on every scroll, which reorders items the user has already seen.

## Interview angle

Do the estimate first: it shows that average fan-out is cheap and celebrity fan-out is not, which motivates the hybrid. Then draw the write and read paths separately.

- **What threshold makes someone a celebrity?** It is tuned from data, but around 100k followers is a reasonable starting point. The real rule: fan out when the write cost is less than the read cost you save.
- **How does a deleted post disappear from feeds?** The post is marked deleted at the source, and hydration drops it at read time. Feed caches are not purged.
- **How do you paginate a ranked feed?** Rank once per session, store the ranked IDs with a TTL, and use a cursor into that frozen list.
- **A user follows 5,000 accounts and has a cold cache. What happens?** Rebuild with a pull limited to recent posts and the most-interacted authors first, return the first page quickly, and finish the rebuild asynchronously.
- **What if the fan-out queue backs up during a big event?** Feeds are a little stale, the backlog is visible in metrics, and you add workers. Nothing is lost because events are durable.

## Related notes

- [Caching and CDNs](../01-fundamentals/05-caching-and-cdns.md)
- [Sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md)
- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Data structures for scale](../01-fundamentals/14-data-structures-for-scale.md)
- [Chat system](03-chat-system.md)
- [Notification system](05-notification-system.md)
