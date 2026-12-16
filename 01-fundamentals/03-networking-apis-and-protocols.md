# Networking, APIs and protocols

> Every request crosses DNS, a transport protocol (TCP or UDP), usually TLS, and an application protocol such as HTTP before your code even runs. Knowing what each layer costs, and how to shape the API on top, explains most latency and many reliability bugs.

## Why it matters

A user in another continent waits roughly 100 to 200 ms per network round trip. If opening a connection takes three round trips before the first byte of the response, that user waits half a second before your server has done any work. Protocol choices (HTTP/2 vs HTTP/3, WebSockets vs polling, REST vs gRPC) and API design choices (pagination, idempotency, errors) decide how fast, cheap and safe your system is to use.

## The life of a request

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as DNS resolver
    participant L as Load balancer
    participant A as App server
    participant D as Database
    B->>R: Where is api.example.com
    R-->>B: 203.0.113.10 with TTL 300s
    B->>L: TCP SYN
    L-->>B: SYN-ACK
    B->>L: ACK plus TLS ClientHello
    L-->>B: TLS ServerHello, certificate, Finished
    B->>L: GET /v1/orders/42 (encrypted)
    L->>A: Forward request over pooled connection
    A->>D: SELECT the order by primary key
    D-->>A: Row
    A-->>L: 200 OK with JSON body
    L-->>B: 200 OK
```

Read it as a cost breakdown. DNS (often cached, otherwise one or more round trips), TCP handshake (one round trip), TLS 1.3 handshake (one more), then the request itself (one more plus server time). Connection reuse, DNS caching and terminating TLS close to the user (at a CDN edge) remove most of that overhead for repeat requests.

## DNS

The Domain Name System (DNS) maps names like `api.example.com` to IP addresses.

Resolution steps when nothing is cached:

1. The browser and operating system check their caches.
2. The stub resolver on your machine asks a **recursive resolver** (your ISP's, or a public one).
3. The recursive resolver asks a **root server**, which points to the servers for `.com`.
4. The `.com` **top-level domain (TLD) servers** point to the domain's **authoritative name servers**.
5. The authoritative server returns the record. Every layer caches the answer for its **TTL** (time to live).

Common record types:

| Record | Purpose |
|---|---|
| A / AAAA | Name to IPv4 / IPv6 address |
| CNAME | Alias of one name to another name |
| MX | Mail servers for the domain |
| NS | Authoritative name servers for the zone |
| TXT | Free text, used for domain verification and email policies |

Design points:

- DNS mostly uses UDP on port 53 and falls back to TCP for large responses. Encrypted variants (DNS over HTTPS or TLS) also exist.
- **TTL is a trade-off.** A long TTL means fewer lookups but slow failover; a short TTL (30 to 60 s) means faster traffic shifting but more resolver load. Some clients ignore TTLs and cache longer than told, so never rely on DNS alone for instant failover.
- **GeoDNS** returns different IPs based on where the resolver is, which is a simple form of global load balancing.

## TCP vs UDP

**TCP** (Transmission Control Protocol) gives you a reliable, ordered byte stream. It sets up a connection with a three-way handshake (SYN, SYN-ACK, ACK), retransmits lost packets, and uses flow control (do not overwhelm the receiver) and congestion control (do not overwhelm the network).

**UDP** (User Datagram Protocol) sends independent datagrams with no connection, no ordering and no retransmission. It is just ports plus a checksum on top of IP.

| | TCP | UDP |
|---|---|---|
| Connection setup | 1 round trip handshake | None |
| Delivery | Reliable, ordered | Best effort, may drop or reorder |
| Head-of-line blocking | Yes: one lost packet stalls everything behind it | No |
| Typical uses | HTTP/1.1, HTTP/2, databases, most RPC | DNS, video calls, games, QUIC (HTTP/3) |

TCP's **head-of-line blocking** matters: because TCP delivers bytes in order, one lost packet delays every byte after it, even bytes that belong to unrelated requests multiplexed on the same connection.

## TLS

TLS (Transport Layer Security) encrypts and authenticates the connection. The server proves its identity with a certificate signed by a certificate authority the client trusts; both sides then agree on session keys.

- **TLS 1.3** needs one round trip for a full handshake (TLS 1.2 needed two).
- **0-RTT resumption** lets a returning client send data in its first flight. That early data can be replayed by an attacker, so only allow it for idempotent requests such as GET.
- **TLS termination** usually happens at the load balancer or CDN edge, which then talks to backends over a private network, often re-encrypted (mutual TLS between services is common in zero-trust setups). See [security, authn and authz](13-security-authn-and-authz.md).

## HTTP/1.1 vs HTTP/2 vs HTTP/3

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | QUIC over UDP |
| Format | Text | Binary frames | Binary frames |
| Concurrency per connection | One request at a time (pipelining is rarely used) | Many streams multiplexed | Many independent streams |
| Head-of-line blocking | Application and TCP level | TCP level only | Removed: loss on one stream does not stall others |
| Header compression | None | HPACK | QPACK |
| Handshake before first request | TCP + TLS: 2 round trips | Same as HTTP/1.1 | 1 round trip (transport and TLS combined), 0 on resumption |
| Connection migration | No | No | Yes, survives a client IP change (Wi-Fi to mobile) |

Practical notes:

- Browsers work around HTTP/1.1 limits by opening several connections per host (about six).
- HTTP/2's server push feature saw little adoption and major browsers have dropped it. Use preload hints instead.
- HTTP/3 helps most on lossy, high-latency mobile networks. Inside a datacenter, HTTP/2 over TCP is typically fine.

## REST vs gRPC vs GraphQL

**REST** models the API as resources (nouns) manipulated with HTTP methods. It uses JSON over HTTP, is easy to debug with any tool, and benefits from HTTP caching.

**gRPC** is a remote procedure call framework. You define services and messages in Protocol Buffers (a compact binary format) and generate client and server code. It runs over HTTP/2 and supports streaming in both directions. Browsers cannot speak it directly without a proxy layer.

**GraphQL** exposes one endpoint and a typed schema; the client sends a query naming exactly the fields it needs. It avoids over-fetching and under-fetching, which helps mobile clients and aggregating many backends.

| | REST | gRPC | GraphQL |
|---|---|---|---|
| Best for | Public APIs, CRUD, cacheable reads | Internal service-to-service calls | Client-driven UIs with varied data needs |
| Payload | JSON (text) | Protobuf (binary, smaller, faster to parse) | JSON |
| Contract | OpenAPI (optional) | Required `.proto` schema | Required GraphQL schema |
| Streaming | Via SSE or WebSockets | Native, bidirectional | Subscriptions (usually over WebSockets) |
| HTTP caching | Works naturally with GET | Not applicable | Hard, since queries are usually POSTed |
| Pitfalls | Chatty clients, versioning | Browser support, harder debugging | N+1 resolver queries, expensive queries need cost limits |

A common combination: REST or GraphQL at the edge for clients, gRPC between internal services.

## Real-time: WebSockets vs SSE vs long polling

| | Long polling | Server-Sent Events (SSE) | WebSockets |
|---|---|---|---|
| Direction | Server to client (client re-requests) | Server to client | Both directions |
| Transport | Plain HTTP requests | One long HTTP response, `text/event-stream` | HTTP upgrade to a framed protocol (`101 Switching Protocols`) |
| Reconnection | Client loops | Built in, resumes with `Last-Event-ID` | You build it |
| Works through proxies | Very well | Well | Sometimes needs proxy configuration |
| Good for | Simple, low-frequency updates | Notifications, live feeds, streaming text responses | Chat, multiplayer, collaborative editing |

- **Long polling:** the client sends a request; the server holds it open until there is data or a timeout (say 30 s), responds, and the client immediately asks again.
- **SSE:** the server keeps one response open and writes events as lines of text. Simple, works over HTTP/2, and is a popular choice for streaming generated text token by token.
- **WebSockets:** a persistent, full-duplex connection. Each server holds many open connections, so it is stateful. To deliver a message to a user, you must find the server holding their socket, usually via a pub/sub layer. Load balancers must allow long-lived connections, and deploys must drain them gracefully. See [chat system](../03-case-studies/03-chat-system.md).

## API design

### Resource naming and methods

- Use plural nouns and hierarchy: `GET /v1/users/42/orders`, not `GET /getOrdersForUser?id=42`.
- Use methods for meaning: GET reads (safe, cacheable), POST creates, PUT replaces, PATCH partially updates, DELETE removes. GET, PUT and DELETE are defined as idempotent; POST is not.
- For actions that are not CRUD, use a sub-resource: `POST /v1/orders/42/cancel`.

### Status codes that matter

| Code | Meaning |
|---|---|
| 200 / 201 / 202 / 204 | OK / Created / Accepted for async processing / No content |
| 304 | Not modified, use your cached copy |
| 400 / 422 | Malformed request / Valid syntax but fails validation |
| 401 / 403 | Not authenticated / Authenticated but not allowed |
| 404 / 409 | Not found / Conflict with current state |
| 429 | Too many requests (rate limited), send `Retry-After` |
| 500 / 502 / 503 / 504 | Server bug / Bad upstream response / Overloaded or down / Upstream timeout |

### Pagination with cursors

**Offset pagination** (`?limit=20&offset=10000`) is simple but slow at depth, because the database still walks past 10,000 rows. It also skips or repeats items when rows are inserted while the user pages.

**Cursor pagination** (also called keyset pagination) returns an opaque `next_cursor` that encodes the position of the last item. The next query says "give me rows after this position", which uses an index directly. Include a unique tie-breaker (the ID) so items with equal timestamps are not skipped.

```python
from __future__ import annotations
import base64
import json
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE posts (id INTEGER PRIMARY KEY, created_at INTEGER, body TEXT)")
db.executemany(
    "INSERT INTO posts (id, created_at, body) VALUES (?, ?, ?)",
    [(i, 1_700_000_000 + i // 2, f"post {i}") for i in range(1, 11)],  # ties on created_at
)
db.execute("CREATE INDEX idx_posts_created ON posts (created_at DESC, id DESC)")


def encode_cursor(created_at: int, post_id: int) -> str:
    raw = json.dumps({"c": created_at, "i": post_id}).encode()
    return base64.urlsafe_b64encode(raw).decode()


def decode_cursor(cursor: str) -> tuple[int, int]:
    data = json.loads(base64.urlsafe_b64decode(cursor.encode()))
    return data["c"], data["i"]


def list_posts(limit: int, cursor: str | None = None) -> dict:
    sql = "SELECT id, created_at FROM posts "
    params: tuple = ()
    if cursor is not None:
        sql += "WHERE (created_at, id) < (?, ?) "       # row-value comparison
        params = decode_cursor(cursor)
    sql += "ORDER BY created_at DESC, id DESC LIMIT ?"
    rows = db.execute(sql, (*params, limit + 1)).fetchall()  # fetch one extra
    page, has_more = rows[:limit], len(rows) > limit
    next_cursor = encode_cursor(page[-1][1], page[-1][0]) if has_more else None
    return {"items": [r[0] for r in page], "next_cursor": next_cursor}


first = list_posts(limit=4)
print(first["items"])                                        # [10, 9, 8, 7]
print(list_posts(limit=4, cursor=first["next_cursor"])["items"])  # [6, 5, 4, 3]
```

Base64 is encoding, not security. If clients must not tamper with cursors, sign them with an HMAC.

### Versioning

- **URL path** (`/v1/...`): explicit, easy to route and cache. Most common for public APIs.
- **Header** (`Accept: application/vnd.example.v2+json` or a custom version header): cleaner URLs, harder to test in a browser.
- Prefer additive, backward-compatible changes (new optional fields) so versions change rarely. Never remove or rename a field within a version. Publish a deprecation period before retiring a version.

### Idempotency keys

Networks fail after the server has done the work but before the client sees the response. The client retries and, without protection, the customer is charged twice. An **idempotency key** is a unique value (usually a UUID) the client generates once per logical operation and sends with every retry, typically in an `Idempotency-Key` header. The server stores the key with the response and replays the stored response for repeats.

```python
import hashlib
import json
import threading
import uuid

_lock = threading.Lock()
_store: dict[str, dict] = {}   # in production: a table with a unique key and a TTL


def _fingerprint(body: dict) -> str:
    return hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()


def create_payment(idempotency_key: str, body: dict) -> tuple[int, dict]:
    fp = _fingerprint(body)
    with _lock:
        saved = _store.get(idempotency_key)
        if saved is not None:
            if saved["fingerprint"] != fp:
                return 422, {"type": "idempotency_key_reused"}
            if saved["response"] is None:
                return 409, {"type": "request_in_progress"}
            return saved["status"], saved["response"]       # replay, no new charge
        _store[idempotency_key] = {"fingerprint": fp, "status": None, "response": None}

    # The real side effect runs outside the lock (charging a card, inserting rows).
    response = {"payment_id": str(uuid.uuid4()), "amount": body["amount"]}

    with _lock:
        _store[idempotency_key].update(status=201, response=response)
    return 201, response


key = str(uuid.uuid4())
print(create_payment(key, {"amount": 500, "currency": "INR"}))  # 201, new payment
print(create_payment(key, {"amount": 500, "currency": "INR"}))  # 201, same payment_id
print(create_payment(key, {"amount": 900, "currency": "INR"}))  # 422
```

In a real system the key lives in the database with a unique constraint, ideally written in the same transaction as the side effect, and expires after a day or so. If the side effect fails, either store the error response or delete the key so a retry can proceed. See [payment system](../03-case-studies/06-payment-system.md).

### Error shapes

Return one consistent error format across the API so clients can handle errors generically. The Problem Details for HTTP APIs standard (RFC 9457) is a good template:

```json
{
  "type": "https-or-urn-identifying-the-error-kind",
  "title": "Insufficient funds",
  "status": 422,
  "detail": "Balance is 300, payment requires 500.",
  "instance": "/v1/payments/req-8f2c",
  "request_id": "8f2c..."
}
```

Include a machine-readable code, a human message, the request ID for support, and field-level details for validation errors. Never leak stack traces.

## Trade-offs

| Decision | Option A | Option B |
|---|---|---|
| DNS TTL | Long: fewer lookups, slow failover | Short: fast failover, more lookups |
| Transport | TCP: reliable, head-of-line blocking | UDP/QUIC: lower latency, more complex stack |
| API style | REST: simple, cacheable | gRPC: fast, typed, streaming, internal only |
| Real-time | SSE: simple, one-way | WebSockets: two-way, stateful servers |
| Pagination | Offset: jump to page N | Cursor: fast and stable, no random access |
| Versioning | URL: visible, cacheable | Header: clean URLs, less visible |

## Common mistakes

- Opening a new connection per request instead of pooling. Each new connection pays TCP and TLS handshakes.
- Relying on DNS changes for instant failover.
- Using offset pagination for infinite scroll over large, changing tables.
- Treating POST retries as safe without idempotency keys.
- Choosing WebSockets when one-way updates (SSE) would do, then struggling with sticky stateful connections.
- Returning 200 with an error message in the body, which breaks monitoring and client retry logic.
- Retrying on 4xx errors (except 408 and 429); they will fail again.

## Interview angle

Bring this up when sketching the API: name the endpoints, say "cursor-based pagination" and "idempotency keys on POST", and choose a real-time mechanism with a reason.

Likely follow-ups:

- **"Why is the first request slow and later ones fast?"** The first pays DNS, TCP and TLS round trips; later ones reuse the connection and cached DNS.
- **"What problem does HTTP/3 solve?"** TCP head-of-line blocking across multiplexed streams, plus a faster combined handshake and connection migration on network changes.
- **"WebSockets or SSE for notifications?"** SSE if updates are server to client only; WebSockets if the client sends frequent messages too, such as chat.
- **"How do you make a payment API safe to retry?"** Client-generated idempotency key, stored with a unique constraint and the response, replayed on repeats, rejected if the body differs.
- **"Why not offset pagination?"** Deep offsets scan and discard rows, and concurrent inserts cause duplicates or gaps. Cursors use the index and stay stable.

## Related notes

- [Load balancing and scaling](04-load-balancing-and-scaling.md)
- [Caching and CDNs](05-caching-and-cdns.md)
- [Security, authn and authz](13-security-authn-and-authz.md)
- [Reliability patterns](11-reliability-patterns.md)
- [Rate limiter](../03-case-studies/02-rate-limiter.md)
- [Chat system](../03-case-studies/03-chat-system.md)
- [Payment system](../03-case-studies/06-payment-system.md)
