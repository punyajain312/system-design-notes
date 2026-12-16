# Queues, streams and async processing

> Instead of doing every piece of work inside the user's request, you write a message describing the work and let other processes handle it later. Queues and logs are the two main ways to hold those messages, and they differ in how messages are consumed, retained and ordered.

## Why it matters

Synchronous calls chain the fate of services together. If checkout calls email, analytics and fraud services in sequence, checkout is as slow as their sum and as fragile as the weakest one. Moving work behind a message broker gives you:

- **Lower latency** for the user: respond as soon as the essential work is done, then send the receipt email in the background.
- **Load levelling:** a burst of 50,000 uploads in a minute sits in the queue while workers process them at a steady rate, instead of overwhelming the transcoder.
- **Decoupling:** the producer does not know or care how many consumers exist. Adding a new consumer (say, a recommendation service) needs no change to the producer.
- **Failure isolation:** if a consumer is down, messages wait. Nothing is lost and the producer keeps working.

The price is that the system becomes **eventually consistent** (the email goes out a few seconds later), harder to debug, and you must think about duplicates, ordering and messages that never succeed.

## Queues versus logs

There are two families of broker. They look similar from the producer side and behave very differently on the consumer side.

A **message queue** (RabbitMQ, Amazon SQS, ActiveMQ) hands each message to one consumer. When the consumer acknowledges it, the broker deletes it. Think of a to-do list shared by workers.

A **log** or **stream** (Apache Kafka, Amazon Kinesis, Apache Pulsar, Redpanda) appends messages to an ordered, durable, partitioned log and keeps them for a retention period whether or not anyone has read them. Each consumer tracks its own position, called an **offset**. Think of a ledger that many readers can read at their own pace, and re-read.

| Aspect | Queue (RabbitMQ-style) | Log (Kafka-style) |
| --- | --- | --- |
| After consumption | Message deleted on ack | Message kept until retention expires |
| Multiple consumers of one message | Needs one queue per consumer (fan-out exchange) | Free: each consumer group has its own offset |
| Replay old messages | No | Yes, rewind the offset |
| Ordering | Roughly FIFO, weakened by redelivery and parallel workers | Strict within a partition |
| Unit of parallelism | Any number of workers per queue | At most one consumer per partition per group |
| Per-message routing | Rich (topics, headers, priorities) | Only by topic and partition key |
| Per-message ack and delay | Yes, plus per-message retries and TTLs | No, the consumer commits an offset |
| Best for | Task distribution, jobs, RPC-like work | Event streams, event sourcing, analytics, CDC, many independent readers |

The line is blurring: RabbitMQ now offers append-only streams, and recent Kafka versions add share groups for queue-style consumption with per-message acknowledgement. The table still describes the default model of each family.

A rule of thumb: if the message is a *command* ("resize this image") a queue fits. If it is a *fact* ("order 812 was placed") that several teams want to react to, a log fits.

## Delivery semantics

Networks and processes fail between "consumer did the work" and "broker recorded that it was done". Where that gap falls decides the guarantee.

- **At-most-once:** the consumer acknowledges first, then processes. A crash in between loses the message. Acceptable for metrics samples or non-critical notifications.
- **At-least-once:** the consumer processes first, then acknowledges. A crash in between means the broker redelivers and the work happens twice. This is the default for almost every real system.
- **Exactly-once:** cannot be achieved for arbitrary side effects across a network. What you can achieve is **effectively-once**: at-least-once delivery plus an **idempotent consumer**, so a duplicate has no additional effect.

Kafka does offer exactly-once semantics within Kafka itself: idempotent producers (the broker discards retried duplicates by producer ID and sequence number) plus transactions that atomically write output messages and commit input offsets. That covers "read from Kafka, process, write to Kafka". The moment you call an external API or a separate database, you are back to needing idempotency on your side.

### An idempotent consumer

Record each processed message ID in the same database transaction as the business change. A redelivered message fails the uniqueness check and is skipped.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
    CREATE TABLE processed (message_id TEXT PRIMARY KEY);
    CREATE TABLE wallets (user_id TEXT PRIMARY KEY, balance INTEGER);
    INSERT INTO wallets VALUES ('u1', 0);
""")


def handle(message: dict) -> str:
    try:
        with db:  # one transaction: both statements commit, or neither does
            db.execute("INSERT INTO processed VALUES (?)", (message["id"],))
            db.execute(
                "UPDATE wallets SET balance = balance + ? WHERE user_id = ?",
                (message["amount"], message["user_id"]),
            )
        return "applied"
    except sqlite3.IntegrityError:
        return "duplicate, skipped"


msg = {"id": "evt-1", "user_id": "u1", "amount": 100}
print(handle(msg), handle(msg))  # applied duplicate, skipped
print(db.execute("SELECT balance FROM wallets").fetchone())  # (100,)
```

Other ways to be idempotent: make the operation naturally idempotent (`SET status = 'shipped'` rather than `INCREMENT`), or use a version check (`UPDATE ... WHERE version = 7`).

## Partitions, consumer groups and ordering

A Kafka **topic** is split into **partitions**. Each partition is an independent ordered log. The producer picks a partition by hashing the message key, so all messages with the same key (say, the same `order_id`) land in the same partition, in order.

A **consumer group** is a set of consumers that share the work for one application. Each partition is assigned to exactly one consumer in the group, so:

- Ordering is guaranteed **per partition**, which means per key. There is no global order across partitions.
- Maximum parallelism equals the number of partitions. Six partitions and ten consumers means four consumers sit idle.
- Different groups (billing, analytics) each read every message independently, with their own offsets.

```mermaid
flowchart LR
    P["Producer: key = order_id"] --> T0["Partition 0"]
    P --> T1["Partition 1"]
    P --> T2["Partition 2"]
    subgraph GA["Consumer group: billing"]
        A1["Consumer A1"]
        A2["Consumer A2"]
    end
    subgraph GB["Consumer group: analytics"]
        B1["Consumer B1"]
    end
    T0 --> A1
    T1 --> A1
    T2 --> A2
    T0 --> B1
    T1 --> B1
    T2 --> B1
```

When a consumer joins or leaves, the group **rebalances**: partitions are reassigned. Messages processed but not yet committed by the old owner are delivered again to the new one, which is another reason consumers must be idempotent.

Ordering pitfalls to watch for:

- **Retries reorder.** If message 5 fails and you push it to a retry topic while 6 and 7 succeed, the key is now out of order. If order matters per key, block that key (or the partition) until 5 succeeds, or design operations to tolerate reordering using version numbers.
- **Changing the partition count** remaps keys to different partitions, breaking per-key order across the change.
- **Parallel processing inside one consumer** (a thread pool per partition) loses ordering unless you shard the work by key inside the consumer too.

## Dead-letter queues

Some messages will never succeed: malformed JSON, a reference to a deleted user, a bug triggered by one specific payload. These are **poison messages**. With infinite retries, one of them blocks a partition or burns CPU forever.

A **dead-letter queue (DLQ)** is where messages go after a fixed number of failed attempts. A typical setup:

1. Retry a few times quickly in process for transient errors.
2. Move the message to one or more **delay topics** (retry after 1 minute, then 10 minutes) for errors that may clear on their own, such as a downstream outage.
3. After the last attempt, write it to the DLQ with the error, the attempt count and the original topic and offset.
4. Alert on DLQ depth. Fix the bug, then **redrive** (replay) the DLQ messages.

Distinguish retryable errors (timeouts, 503s) from non-retryable ones (validation failures). Sending the latter straight to the DLQ saves time and noise.

## Backpressure

**Backpressure** is how a system tells upstream to slow down when downstream cannot keep up. Without it, buffers grow until memory runs out or latency becomes useless.

- **Bounded queues:** a full in-memory queue blocks or rejects the producer instead of growing forever.
- **Pull-based consumption:** Kafka consumers fetch at their own pace, so the broker never pushes more than they can handle. With push-based brokers, a **prefetch limit** (RabbitMQ's QoS setting) caps unacknowledged messages per consumer.
- **Watch consumer lag:** lag is the gap between the latest offset and the group's committed offset. Growing lag is the main health signal for a stream consumer, and a common autoscaling trigger.
- **Shed or degrade at the edge:** if the backlog passes a threshold, reject low-priority work at the API with 429 or 503 rather than accepting work you will process hours late. See [reliability patterns](11-reliability-patterns.md).

A durable broker turns spikes into lag instead of failures, but it does not create capacity. If producers outpace consumers on average, the lag grows without bound.

## The transactional outbox

A service often needs to update its database *and* publish an event: "save the order, then publish OrderPlaced". Doing both as separate steps is the **dual-write problem**. If the database commit succeeds and the publish fails (or the process crashes in between), downstream services never hear about the order. Publishing first has the opposite failure.

The **transactional outbox** fixes this: in the same local transaction that saves the order, insert the event into an `outbox` table. A separate **relay** reads the outbox and publishes to the broker, marking rows as sent.

```mermaid
flowchart LR
    S["Order service"] -->|"one transaction"| DB["Database"]
    DB --- O["orders table"]
    DB --- X["outbox table"]
    R["Relay: polling or CDC"] -->|"read unsent rows"| X
    R -->|"publish"| K["Broker topic: orders"]
    K --> C1["Email consumer"]
    K --> C2["Inventory consumer"]
```

- The relay can **poll** the table (simple) or tail the database's change log with **change data capture** (lower latency, no polling load). Debezium is a common open-source CDC tool.
- The relay can crash after publishing but before marking the row sent, so it may publish twice. Outbox gives at-least-once, so consumers stay idempotent, usually by the event ID.
- The mirror pattern on the consumer side is the **inbox**: store received message IDs to de-duplicate, as in the consumer code above.

## Stream processing basics

**Stream processing** computes results continuously over unbounded data: counts per minute, fraud scores, joins between click and purchase streams. Engines include Apache Flink, Kafka Streams and Spark Structured Streaming.

### Event time versus processing time

- **Event time:** when the thing actually happened, stamped by the device or service that produced it.
- **Processing time:** when your processor sees it.

They differ because of network delays, retries and mobile devices that buffer events offline. A phone in airplane mode might deliver an event hours late. If you group by processing time, a delay changes your answer. Correct analytics group by event time.

### Windows

A **window** groups an unbounded stream into finite chunks you can aggregate.

| Window | Shape | Example |
| --- | --- | --- |
| Tumbling | Fixed size, no overlap: 12:00-12:01, 12:01-12:02 | Requests per minute |
| Sliding (hopping) | Fixed size, overlapping, advances by a step: 5-minute windows every 1 minute | Moving average of error rate |
| Session | Per key, closes after a gap of inactivity | One user's browsing session ending after 30 minutes idle |

### Watermarks and late data

In event time, how do you know a window is complete? Some events for 12:00-12:01 might still be in flight. A **watermark** is the processor's estimate that "no more events older than time T are expected". When the watermark passes a window's end, the window is emitted. Events that arrive after that are **late**: you drop them, send them to a side output, or update the already-emitted result.

A simple heuristic watermark is "largest event time seen minus an allowed lateness". A bigger allowance gives more complete results and more delay.

The sketch below counts events per key in tumbling windows using that heuristic. It runs as written. Real engines add state checkpointing, per-partition watermarks and parallelism.

```python
from collections import defaultdict


class TumblingCounter:
    def __init__(self, window: int, lateness: int) -> None:
        self.window, self.lateness = window, lateness
        self.open = defaultdict(lambda: defaultdict(int))  # start -> key -> count
        self.max_event_time = 0
        self.closed_until = 0  # every window ending at or before this is emitted

    def on_event(self, event_time: int, key: str) -> list:
        start = event_time - event_time % self.window
        if start + self.window <= self.closed_until:
            return [("late", event_time, key)]
        self.open[start][key] += 1
        self.max_event_time = max(self.max_event_time, event_time)
        watermark = self.max_event_time - self.lateness
        emitted = []
        for s in sorted(self.open):
            if s + self.window <= watermark:
                emitted.append(("window", s, s + self.window, dict(self.open.pop(s))))
                self.closed_until = s + self.window
        return emitted


counter = TumblingCounter(window=60, lateness=10)
events = [(5, "click"), (42, "view"), (61, "click"), (30, "click"),
          (75, "click"), (58, "view"), (130, "click")]
for t, key in events:
    for out in counter.on_event(t, key):
        print(f"at event t={t}: {out}")
```

Output:

```text
at event t=75: ('window', 0, 60, {'click': 2, 'view': 1})
at event t=58: ('late', 58, 'view')
at event t=130: ('window', 60, 120, {'click': 2})
```

Reading it event by event: the event at t=30 arrives after t=61 but is still counted, because the watermark (61 - 10 = 51) has not passed the window's end at 60. The event at t=75 moves the watermark to 65 and closes window 0-60 with two clicks and one view. The event at t=58 then arrives too late and is reported as late. Finally t=130 moves the watermark to 120 and emits window 60-120 with two clicks.

## Trade-offs

| Decision | Option A | Option B |
| --- | --- | --- |
| Broker type | Queue: per-message acks, flexible routing, no replay | Log: replay, many readers, per-partition order, coarser acks |
| Delivery | At-most-once: no duplicates, may lose | At-least-once plus idempotency: no loss, must de-duplicate |
| Partition count | Few: simpler, less parallelism | Many: more parallelism, more overhead, painful to change later |
| Allowed lateness | Small: fresh results, more dropped events | Large: complete results, more delay and state |
| Publishing events | Direct publish: simple, dual-write risk | Outbox: reliable, extra table and relay |

## Common mistakes

- Assuming "exactly-once" in a broker's marketing means your side effects happen once. Make consumers idempotent anyway.
- Writing to the database and publishing to the broker as two independent steps.
- Unbounded retries with no DLQ, letting one poison message stall a partition.
- Using a random partition key, then being surprised that events for one order arrive out of order.
- Creating fewer partitions than the consumer parallelism you will need next year.
- Grouping analytics by processing time, so the numbers change whenever the pipeline is slow.
- Treating a queue as a database: long retention, ad hoc queries, depending on messages staying forever.

## Interview angle

Introduce a queue when part of the work is slow, bursty or optional for the user's response. Say which broker style you want and why, what the message key is, what the delivery guarantee is and how consumers handle duplicates.

Likely follow-ups:

- **Kafka or RabbitMQ here?** Kafka if several consumers need the same events, you want replay or high throughput with per-key order. RabbitMQ or SQS for task distribution with per-message retries and routing.
- **How do you guarantee ordering?** Partition by the entity key and process each partition sequentially. There is no cheap global order.
- **How do you avoid losing events when the DB commit succeeds but publishing fails?** Transactional outbox with a relay or CDC.
- **What happens when consumers fall behind?** Lag grows. Scale consumers up to the partition count, then add partitions, and shed low-priority work at the edge.
- **How do you handle late events in a per-minute count?** Event-time windows with a watermark and an allowed lateness, plus a policy for events that arrive after it.

## Related notes

- [Reliability patterns](11-reliability-patterns.md)
- [Consistency, CAP and consensus](09-consistency-cap-and-consensus.md)
- [Distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md)
- [Notification system case study](../03-case-studies/05-notification-system.md)
- [Payment system case study](../03-case-studies/06-payment-system.md)
- [News feed case study](../03-case-studies/04-news-feed.md)

## Further reading

- Designing Data-Intensive Applications, Martin Kleppmann (chapters on stream processing)
- Streaming Systems, Tyler Akidau, Slava Chernyak and Reuven Lax
- The Log: What every software engineer should know about real-time data's unifying abstraction, Jay Kreps
- Kafka: The Definitive Guide, Gwen Shapira et al.
