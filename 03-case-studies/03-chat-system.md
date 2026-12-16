# Chat system

> A chat system delivers messages between users in near real time, keeps them in order within each conversation, stores them for offline users and other devices, and reports when they were delivered and read. The core pieces are long-lived connections held by gateway servers, a registry that knows which gateway each user is connected to, and a message store partitioned by conversation.

## Requirements

### Functional

- One-to-one chats and group chats (up to, say, 500 members).
- Real-time delivery to online recipients.
- Offline recipients get the message when they reconnect, plus a push notification.
- Message history synced across a user's devices (phone, laptop, web).
- Receipts: sent (server has it), delivered (recipient device has it), read.
- Presence: online now, or "last seen at".
- Media (images, files) is uploaded to blob storage separately; the message carries a reference.

### Non-functional

- **Low latency**: under ~200 ms p99 end to end within a region (estimate target).
- **Durable**: once the server acknowledges a message, it is never lost.
- **Ordered per conversation**: everyone in a conversation sees the same order. There is no need for a global order across conversations.
- **No duplicates** shown to users, even though networks cause retries.
- **Highly available**: a gateway crash disconnects some users briefly; they reconnect elsewhere.

## Capacity estimate

All numbers are estimates.

| Quantity | Arithmetic | Result |
|---|---|---|
| Daily active users | assumption | 100 million |
| Messages sent per user per day | assumption | 40 |
| Messages per day | 100M x 40 | 4 billion |
| Messages per second (avg) | 4B / 86,400 | ~46,000/s |
| Messages per second (peak, 3x) | 46k x 3 | ~140,000/s |
| Bytes per stored message | ~100 B text + ~100 B metadata | ~200 B |
| Storage per day | 4B x 200 B | ~800 GB |
| Storage per year, before replication | 800 GB x 365 | ~290 TB |
| Concurrent connections at peak | ~30% of DAU | ~30 million |
| Gateway servers | 30M / ~50,000 connections each (conservative) | ~600 |

Group messages add delivery work but not storage: a message to a 100-member group is stored once and delivered up to 99 times. Connection count, not message rate, decides the size of the gateway fleet.

## API

Clients keep a **WebSocket** open: a long-lived, two-way connection over HTTP, so the server can push messages without the client polling. Frames are small JSON (or a binary encoding such as protobuf).

```text
client -> server  {"type": "send", "client_msg_id": "c-7f3a", "conversation_id": "conv-42", "body": "..."}
server -> client  {"type": "ack", "client_msg_id": "c-7f3a", "message_id": "m-9001", "seq": 1187}
server -> client  {"type": "message", "conversation_id": "conv-42", "seq": 1187, "message_id": "m-9001",
                   "sender_id": "u-alice", "body": "...", "sent_at": "2026-12-16T10:15:02Z"}
client -> server  {"type": "receipt", "conversation_id": "conv-42", "kind": "delivered", "up_to_seq": 1187}
client -> server  {"type": "receipt", "conversation_id": "conv-42", "kind": "read", "up_to_seq": 1187}
server -> client  {"type": "presence", "user_id": "u-bob", "status": "online"}
```

Plain HTTP endpoints cover everything that is not real time:

```text
GET  /v1/conversations?cursor=...                          conversation list, most recent first
GET  /v1/conversations/{id}/messages?before_seq=1100&limit=50   scroll back through history
GET  /v1/sync?since=<per-user cursor>                      catch up after being offline
POST /v1/conversations                                     create a group
POST /v1/media/uploads                                     get a presigned upload URL for an attachment
```

## Data model

**`messages`**: a wide-column store (Cassandra-style) or a sharded relational table. Partition by conversation so a conversation's messages sit together and read back in order.

| Column | Notes |
|---|---|
| `conversation_id` | partition key |
| `seq` | clustering key, per-conversation sequence number, ascending |
| `message_id` | globally unique ID (for example a Snowflake-style 64-bit ID) |
| `client_msg_id` | set by the sender's device, used to drop duplicate sends |
| `sender_id`, `sent_at` | |
| `body` | text, or ciphertext with end-to-end encryption |
| `attachment_ref` | blob storage key, nullable |

Very large or very old conversations can make one partition huge. Add a time bucket to the partition key (`conversation_id`, `month`) to cap partition size.

**`conversation_members`**

| Column | Notes |
|---|---|
| `conversation_id`, `user_id` | primary key |
| `role` | member, admin |
| `last_delivered_seq` | delivery receipt watermark |
| `last_read_seq` | read receipt watermark |

**`user_conversations`**: per user, conversations ordered by last activity, for the chat list screen. Updated whenever a conversation gets a message.

**Connection registry** (Redis, in memory): `conn:{user_id}` maps each device to the gateway holding its connection, with a TTL refreshed by heartbeats.

**Presence** (Redis): `presence:{user_id}` holds `online` with a short TTL, plus a durable `last_seen_at`.

## High-level design

```mermaid
flowchart LR
    A["Alice's devices"] <-->|"WebSocket"| LB["L4 load balancer"]
    B["Bob's devices"] <-->|"WebSocket"| LB
    LB <--> GW1["Gateway 1"]
    LB <--> GW2["Gateway 2"]
    GW1 --> CS["Chat service"]
    GW2 --> CS
    CS --> SEQ["Sequencer, per conversation"]
    CS --> MS[("Message store, partitioned by conversation")]
    CS --> REG[("Connection registry")]
    CS --> BUS["Delivery bus, one topic per gateway"]
    BUS --> GW1
    BUS --> GW2
    CS --> PUSH["Push service"]
    PUSH --> PN["APNs and FCM"]
    GW1 --> PRES["Presence service"]
    GW2 --> PRES
```

- **Gateways** hold connections and do almost nothing else: authenticate the socket, forward frames to the chat service, and deliver frames handed to them. Keeping them thin means a gateway deploy or crash only drops connections, never message state.
- **Chat service** is stateless. It assigns a sequence number, stores the message, then delivers it.
- **Delivery bus**: to reach Bob, the chat service looks up which gateway holds his connection and publishes to that gateway's channel (a Redis pub/sub channel or a per-gateway queue).
- **Push service** sends a mobile push notification through Apple Push Notification service (APNs) or Firebase Cloud Messaging (FCM) when the recipient has no live connection.

Sending a message from Alice to Bob:

```mermaid
sequenceDiagram
    participant Alice
    participant GW1 as Gateway 1
    participant Chat as Chat service
    participant Store as Message store
    participant Reg as Registry
    participant GW2 as Gateway 2
    participant Bob
    participant Push as Push service
    Alice->>GW1: send client_msg_id c-7f3a
    GW1->>Chat: forward
    Chat->>Store: append with next seq, dedupe on client_msg_id
    Store-->>Chat: stored as seq 1187
    Chat-->>GW1: ack seq 1187
    GW1-->>Alice: ack, show one tick
    Chat->>Reg: where is Bob connected
    alt Bob online
        Reg-->>Chat: Gateway 2
        Chat->>GW2: deliver seq 1187
        GW2->>Bob: message
        Bob->>GW2: delivered up_to_seq 1187
        GW2->>Chat: delivered receipt
        Chat->>GW1: receipt for Alice
        GW1-->>Alice: show two ticks
    else Bob offline
        Reg-->>Chat: no connection
        Chat->>Push: notify Bob
    end
```

The order matters: **store first, then acknowledge, then deliver.** If the chat service crashes after storing but before delivering, Bob still gets the message on his next sync. If it crashes before storing, Alice never got an ack, so her client retries with the same `client_msg_id`, and the store drops the duplicate.

## Deep dives

### 1. Gateways and the connection registry

A WebSocket is stateful: Bob's connection lives on exactly one gateway, so you need to find it. On connect, the gateway writes `conn:{bob}` -> `{device: phone, gateway: gw-2}` to the registry with a TTL of about a minute and refreshes it on each heartbeat. On disconnect it deletes the entry. If the gateway dies without cleaning up, the TTL removes the stale entry.

Things that go wrong at scale:

- **Reconnect storms.** If a gateway holding 50,000 connections dies, 50,000 clients reconnect at once. Clients must reconnect with exponential backoff plus random jitter, and gateways should drain gracefully on deploys (stop accepting, ask clients to reconnect over a few minutes).
- **Stale registry entries.** The registry may say Bob is on gw-2 when he has just moved to gw-5. Delivery to gw-2 fails silently, but this is safe: the message is already stored, and Bob's client syncs from his last `seq` on reconnect. Real-time delivery is an optimisation on top of a durable store.
- **Load balancing.** Use a layer 4 (TCP) load balancer or one that supports long-lived connections, and balance on connection count rather than request rate.

### 2. Ordering, IDs, and receipts

**Why a per-conversation sequence number?** Timestamps from different servers disagree by milliseconds or more, so two messages sent close together can sort differently on different devices. Instead, give each conversation a counter, and assign `seq` when the message is stored. Options for the counter:

- Route all writes for a conversation to one owner (partition the chat service by `conversation_id`), which increments in memory and persists.
- Use an atomic increment in a fast store: `INCR seq:{conversation_id}` in Redis, or a conditional write in the database.

Sequence numbers do two jobs. They define the order everyone sees, and they let a client detect gaps: if it holds up to 1185 and receives 1187, it fetches 1186. A Snowflake-style `message_id` is still useful as a globally unique key, but it only gives a rough time order and has gaps, so it cannot do the gap detection.

**Idempotent sends.** The client generates `client_msg_id` before sending and reuses it on retries. The store keeps a uniqueness constraint on (`conversation_id`, `client_msg_id`), so a retry after a lost ack returns the original `seq` instead of creating a second message.

**Receipts as watermarks.** Storing a "delivered" and "read" row for every message and every recipient multiplies writes by group size. Instead, store per member `last_delivered_seq` and `last_read_seq`. "Bob has read up to 1187" implies every earlier message is read. Clients send receipts in batches (on opening a conversation, or every few seconds), not one per message. In a group, "read by everyone" is the minimum `last_read_seq` across members, computed when someone asks.

### 3. Offline delivery, multiple devices, push, and presence

**Sync on reconnect.** Each device remembers the highest `seq` it has per conversation. On reconnect it asks for everything newer. To avoid asking about thousands of conversations one by one, keep a per-user change feed (the `user_conversations` table ordered by activity), so the device first learns which conversations changed and then fetches only those.

**Multiple devices.** Every device is a separate connection in the registry and keeps its own sync position. A message is delivered to all of the recipient's online devices and also to the sender's other devices, so a message typed on the phone appears on the laptop.

**Push notifications.** If no device is connected, the chat service asks the push service to notify each registered device token. Push is best effort: APNs and FCM may delay or collapse notifications, so the push only wakes the app, and the app then syncs from the store. Throttle pushes for busy groups (one notification for "12 new messages", not 12).

**Presence** is the most write-heavy feature for the least value, so it is designed to be cheap and approximate:

- Clients heartbeat every ~30 s; the presence key has a ~60 s TTL. Online means the key exists.
- Do not broadcast every change to every contact. Send presence only for conversations the user currently has open, and fetch it lazily when the chat list is shown.
- Debounce flapping: a phone that loses signal for 5 seconds should not appear to go offline and online again.

### 4. Group fan-out and end-to-end encryption

**Fan-out** means copying one message to many recipients. For groups up to a few hundred members, the chat service stores the message once, looks up the members, groups them by gateway, and publishes one delivery per gateway. That is fan-out on write for delivery but not for storage: there is no per-recipient copy of the message, only the shared conversation partition plus each member's watermark.

For very large groups or broadcast channels (100,000+ members), pushing to everyone is too expensive and most members are not watching. Switch to fan-out on read: members fetch new messages when they open the channel, and only those with the channel open get live pushes.

**End-to-end encryption (E2EE)** means only the participants' devices can read messages; the server stores and forwards ciphertext. The widely used approach (the Signal protocol family) works roughly like this:

- Each device has a long-term identity key pair and uploads a batch of one-time public keys ("prekeys") to the server.
- To start a chat, the sender fetches the recipient's public keys and derives a shared secret, even if the recipient is offline.
- A "double ratchet" derives a fresh key for every message, so stealing one key does not reveal past messages (forward secrecy).
- For groups, each member shares a "sender key" with the others over the pairwise channels, so a group message is encrypted once rather than once per member.
- Each device is a separate recipient, so a user with three devices receives three encrypted copies.

What E2EE changes in the design: the server cannot search, moderate or index message content; server-side history for new devices needs a separate key backup or a transfer from an old device; and push notifications carry only "you have a message", not the text. Mention these consequences; interviewers rarely expect cryptographic detail.

## Scaling and failure handling

- **Gateways** scale with connection count. A crash disconnects its users, who reconnect elsewhere and sync. No messages are lost because none are held only in gateway memory.
- **Message store** is sharded by `conversation_id`, so writes spread evenly. Replicate each partition (typically 3 replicas) and acknowledge the sender only after a quorum of replicas has the message.
- **Hot conversations** (a huge active group) concentrate writes on one partition. The time-bucketed partition key and fan-out on read for large channels keep this bounded.
- **Sequencer failure**: if the owner of a conversation's counter fails, a new owner must resume from the highest stored `seq`, not from memory. Fencing (the new owner gets a higher epoch number, and writes from the old owner are rejected) prevents two owners assigning the same `seq`.
- **Multi-region**: home each conversation in one region (where most of its members are). Users connect to their nearest gateway, which forwards to the conversation's home region. Cross-region users pay one inter-region hop of latency.
- **Back-pressure**: if the delivery bus lags, the message is still stored and clients will sync; alert on delivery lag rather than dropping messages.

## Trade-offs

| Decision | Option A | Option B | Usual choice |
|---|---|---|---|
| Transport | WebSocket (two-way, efficient) | Long polling (simpler, works everywhere) | WebSocket, long polling as fallback |
| Ordering | Per-conversation `seq` (gap detection) | Timestamps (no coordination, inconsistent) | Per-conversation `seq` |
| Group delivery | Fan-out on write (instant) | Fan-out on read (cheap for huge groups) | Write for normal groups, read for large channels |
| Receipts | Per-message rows (exact per message) | Per-member watermarks (cheap) | Watermarks |
| Presence | Real-time broadcast to all contacts | Lazy and scoped to open chats | Lazy and scoped |
| Encryption | Server-readable (search, moderation) | End to end (privacy, fewer server features) | Product decision; state the consequences |

## Common mistakes

- Holding undelivered messages in gateway memory, so a gateway crash loses them. Store first, then deliver.
- Ordering by server timestamp and getting different orders on different devices.
- No client-generated message ID, so a retried send after a dropped ack shows the message twice.
- Writing a receipt row per message per recipient, which explodes write volume in groups.
- Broadcasting presence to every contact on every change.
- Treating push notifications as the delivery mechanism instead of a wake-up signal.
- Copying each group message into every member's inbox for large groups.

## Interview angle

Start with the send path and the ack order (store, ack, deliver), then the registry, then sequence numbers. Leave presence and encryption for follow-ups.

- **How does the server find which gateway Bob is on?** A connection registry in Redis, written on connect, refreshed by heartbeats, expired by TTL. Stale entries are harmless because delivery falls back to sync.
- **How do you guarantee ordering?** A per-conversation sequence number assigned at write time by a single owner or an atomic increment. No global order is needed.
- **What if Bob is offline for a week?** Messages are already stored. A push wakes his app, and on reconnect each device syncs from its last `seq` per conversation, discovering changed conversations through a per-user change feed.
- **How do read receipts scale in a 500-person group?** Store a per-member read watermark, batch receipt updates, and compute "read by all" on demand.
- **What changes with end-to-end encryption?** The server stores ciphertext only, encryption is per device, and server-side search, moderation and rich push previews go away.

## Related notes

- [Networking, APIs and protocols](../01-fundamentals/03-networking-apis-and-protocols.md)
- [Load balancing and scaling](../01-fundamentals/04-load-balancing-and-scaling.md)
- [Sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md)
- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Security, authentication and authorization](../01-fundamentals/13-security-authn-and-authz.md)
- [Notification system](05-notification-system.md)
- [News feed](04-news-feed.md)
