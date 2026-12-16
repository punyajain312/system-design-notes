# Distributed system patterns

> The recurring solutions for problems that only exist once your system is split across processes and machines: routing requests, keeping data consistent without a shared transaction, coordinating workers, and containing failures.

## Why it matters

Inside one process you get function calls that always arrive, one database transaction that covers everything, and one clock. Split the system into services and all three disappear. Calls time out, each service owns its own database, and two machines can both believe they hold the same lock.

The patterns in this note are the vocabulary interviewers expect when you design anything with more than one service. Each one buys you something specific and costs you something specific, and naming that cost is what separates a strong answer from a list of buzzwords.

## Edge and routing patterns

### API gateway

An API gateway is a single entry point in front of your services. It handles the cross-cutting work every request needs: TLS termination, authentication, rate limiting, request routing by path, request and response transformation, and often caching and observability. Clients talk to one host instead of twenty.

The risk is that the gateway becomes a shared bottleneck that every team must change. Keep business logic out of it; it should route and enforce policy, not compute prices.

### Backend for frontend (BFF)

A BFF is a gateway-like service built for one client type. The mobile app wants small payloads and one round trip per screen; the web app wants richer data; partner integrations want a stable versioned API. Instead of one compromise API, each client gets a thin backend owned by the team that owns that client, which aggregates calls to the core services.

```mermaid
flowchart LR
    M["Mobile app"] --> GW["API gateway (TLS, auth, rate limit)"]
    W["Web app"] --> GW
    GW --> BM["Mobile BFF"]
    GW --> BW["Web BFF"]
    BM --> U["User service"]
    BM --> O["Order service"]
    BW --> U
    BW --> O
    BW --> R["Recommendation service"]
```

Cost: more services to run, and duplicated aggregation logic between BFFs if you are not careful.

### Service discovery

Instances come and go with autoscaling and deploys, so callers cannot hard-code IP addresses. Service discovery keeps a live registry of healthy instances.

- **Server-side discovery:** the client calls a stable name (a load balancer or a DNS name such as a Kubernetes Service), and the infrastructure picks an instance.
- **Client-side discovery:** the client queries a registry (Consul, etcd, Eureka-style systems) and load-balances itself. More control, more client logic.

Registries rely on health checks and heartbeats; an instance that stops reporting is removed. DNS-based discovery is simple but caching can keep traffic flowing to dead instances for the length of the record's TTL.

### Sidecar and service mesh

A sidecar is a helper process deployed next to each service instance (in Kubernetes, a second container in the same pod). It handles networking concerns so application code does not have to: mutual TLS, retries, timeouts, metrics, tracing headers.

A service mesh is a fleet of these sidecar proxies plus a control plane that configures them centrally (Istio and Linkerd are well-known examples; some newer designs use per-node proxies instead of per-pod sidecars). You get consistent security and telemetry across services written in different languages. The cost is real: extra latency per hop (usually small, on the order of a millisecond or less, as an estimate), extra memory per pod, and a complex system that your platform team must operate.

### Strangler fig

A strategy for replacing a legacy system gradually. Put a routing layer (often the gateway) in front of the old system, build new functionality as separate services, and move routes one at a time from old to new. The legacy system shrinks until it can be switched off. It avoids the big-bang rewrite, which is the most reliable way to waste a year. The cost is running two systems and keeping their data in sync during the migration.

## Data consistency across services

### Saga

A saga replaces one distributed transaction with a sequence of local transactions. Each step commits in its own service. If a later step fails, the saga runs **compensating actions** that semantically undo the earlier steps (refund the payment, release the stock). Compensation is not rollback: the payment really happened and the customer may see both the charge and the refund.

- **Orchestration:** a central coordinator tells each service what to do and tracks progress. Easy to follow and monitor; the orchestrator is extra code and a central dependency.
- **Choreography:** each service listens for events and emits its own (`OrderCreated` leads Payment to emit `PaymentCaptured`, which leads Inventory to act). No central coordinator, but the flow is spread across services and hard to see.

```mermaid
sequenceDiagram
    participant O as Order orchestrator
    participant P as Payment service
    participant I as Inventory service
    participant S as Shipping service
    O->>P: charge(order 42)
    P-->>O: charged
    O->>I: reserve(order 42)
    I-->>O: reserved
    O->>S: schedule(order 42)
    S-->>O: failed (no courier)
    O->>I: release(order 42)
    I-->>O: released
    O->>P: refund(order 42)
    P-->>O: refunded
    Note over O: order marked CANCELLED
```

```python
from typing import Callable

Step = tuple[str, Callable[[dict], None], Callable[[dict], None]]


def run_saga(steps: list[Step], ctx: dict) -> bool:
    done: list[Step] = []
    for step in steps:
        name, action, _ = step
        try:
            action(ctx)
            done.append(step)
        except Exception as e:
            print(f"step {name} failed: {e}; compensating")
            for cname, _, compensate in reversed(done):
                compensate(ctx)  # Must be idempotent and retried until it succeeds.
                print(f"compensated {cname}")
            return False
    return True


def charge(c): c["charged"] = True
def refund(c): c["charged"] = False
def reserve(c): c["reserved"] = True
def release(c): c["reserved"] = False
def schedule(c): raise RuntimeError("no courier available")
def cancel_shipment(c): pass


ok = run_saga([("payment", charge, refund), ("inventory", reserve, release),
               ("shipping", schedule, cancel_shipment)], {"order_id": 42})
print("saga succeeded" if ok else "saga compensated")
```

A real orchestrator persists the saga's progress after every step (so it can resume after a crash) and retries compensations until they succeed. Workflow engines such as Temporal or AWS Step Functions exist largely to do this bookkeeping for you.

### Transactional outbox

The dual-write problem: you update your database and then publish an event to a broker. If the process crashes between the two, the database says "order placed" but no event ever goes out, or the reverse if you publish first.

The outbox pattern writes the event into an `outbox` table **in the same local transaction** as the business change. A separate relay process reads unpublished rows and publishes them, marking each as sent. Either both the order and its event are committed or neither is. Change data capture tools (Debezium-style log tailing) can replace the polling relay.

```python
import json
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE orders (id INTEGER PRIMARY KEY, total_cents INTEGER);
CREATE TABLE outbox (id INTEGER PRIMARY KEY AUTOINCREMENT, topic TEXT,
                     payload TEXT, published INTEGER DEFAULT 0);
""")


def place_order(order_id: int, total: int) -> None:
    with db:  # One transaction: both rows commit or neither does.
        db.execute("INSERT INTO orders VALUES (?, ?)", (order_id, total))
        db.execute("INSERT INTO outbox (topic, payload) VALUES (?, ?)",
                   ("order.placed", json.dumps({"order_id": order_id, "total": total})))


def relay_once(publish) -> int:
    rows = db.execute("SELECT id, topic, payload FROM outbox WHERE published = 0 ORDER BY id").fetchall()
    for row_id, topic, payload in rows:
        publish(topic, payload)  # If we crash here, the row is re-sent later: at-least-once.
        with db:
            db.execute("UPDATE outbox SET published = 1 WHERE id = ?", (row_id,))
    return len(rows)


place_order(1, 2599)
place_order(2, 899)
print("published", relay_once(lambda t, p: print("->", t, p)))
```

Because the relay can publish and then crash before marking the row, consumers see duplicates. That is why the outbox and the idempotent consumer travel together.

### Idempotent consumer

Almost every broker gives at-least-once delivery. An idempotent consumer records the ID of each message it has processed, in the same transaction as its side effect, and skips IDs it has already seen.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE processed (message_id TEXT PRIMARY KEY);
CREATE TABLE balances (account TEXT PRIMARY KEY, cents INTEGER);
INSERT INTO balances VALUES ('acc-1', 0);
""")


def handle(message_id: str, account: str, amount: int) -> None:
    try:
        with db:
            db.execute("INSERT INTO processed VALUES (?)", (message_id,))  # Fails on a duplicate.
            db.execute("UPDATE balances SET cents = cents + ? WHERE account = ?", (amount, account))
    except sqlite3.IntegrityError:
        print(f"duplicate {message_id} ignored")


for mid in ("m-1", "m-2", "m-1"):  # The broker redelivers m-1.
    handle(mid, "acc-1", 500)
print(db.execute("SELECT cents FROM balances").fetchone()[0])  # 1000, not 1500
```

The same idea powers idempotency keys on payment APIs: the client sends a unique key, and the server returns the stored result for a repeated key instead of charging again.

### CQRS

Command Query Responsibility Segregation separates the write model (commands that change state, validated against business rules, usually normalised) from one or more read models (denormalised views shaped for specific queries). The write side publishes changes; projectors update read stores such as a search index, a cache or a reporting table.

Use it when reads and writes have very different shapes or scale (a product catalogue written by a few admins and read millions of times through search and filters). The cost is eventual consistency between the two sides, so a user may not see their own change immediately, plus the extra infrastructure. Plain read replicas or a cache solve many problems that people reach for CQRS to fix.

### Event sourcing

Instead of storing the current state, store the append-only sequence of events that led to it. Current state is a fold over the events. You get a complete audit trail, the ability to rebuild state as of any moment, and new read models built by replaying history. It pairs naturally with CQRS.

```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class Event:
    kind: str  # "opened", "deposited", "withdrawn"
    amount: int = 0


class InsufficientFunds(Exception):
    pass


@dataclass
class Account:
    events: list[Event] = field(default_factory=list)
    balance: int = 0
    version: int = 0

    @classmethod
    def replay(cls, history: list[Event]) -> "Account":
        acc = cls()
        for e in history:
            acc._apply(e)
        acc.events = list(history)
        return acc

    def _apply(self, e: Event) -> None:
        if e.kind == "deposited":
            self.balance += e.amount
        elif e.kind == "withdrawn":
            self.balance -= e.amount
        self.version += 1

    def _record(self, e: Event) -> None:
        self._apply(e)
        self.events.append(e)

    def open(self) -> None:
        self._record(Event("opened"))

    def deposit(self, amount: int) -> None:
        self._record(Event("deposited", amount))

    def withdraw(self, amount: int) -> None:
        if amount > self.balance:  # Rules check current state; only valid events are recorded.
            raise InsufficientFunds(f"balance {self.balance}, asked {amount}")
        self._record(Event("withdrawn", amount))


acc = Account()
acc.open()
acc.deposit(1000)
acc.withdraw(300)
stored = list(acc.events)  # In production: an append-only table keyed by (account_id, version).
rebuilt = Account.replay(stored)
print(rebuilt.balance, rebuilt.version, [e.kind for e in stored])
```

When saving, append events with an expected version (`INSERT ... (account_id, version)` with a unique constraint) so two concurrent writers cannot both append version 4. Costs: events are a permanent schema you must version forever, replaying long histories needs periodic snapshots, "delete this user's data" requests need care (often crypto-shredding: encrypt per user and delete the key), and the model is unfamiliar to most teams.

## Coordination patterns

### Distributed lock with fencing tokens

A distributed lock lets one worker at a time touch a shared resource across machines. Locks must expire (a lease), otherwise a crashed holder blocks everyone forever. Expiry creates the classic bug: worker A acquires the lock, pauses (a long garbage collection, a VM migration, a network stall), its lease expires, worker B acquires the lock, then A wakes up and writes, believing it still holds the lock.

The fix is a **fencing token**: the lock service hands out a number that increases with every grant. Each write to the protected resource carries the token, and the resource rejects any token lower than the highest it has seen. This needs a lock service that can produce such monotonic numbers (etcd revisions and ZooKeeper sequence numbers can serve), and a resource that checks them.

```mermaid
sequenceDiagram
    participant A as Worker A
    participant L as Lock service
    participant B as Worker B
    participant S as Storage
    A->>L: acquire
    L-->>A: granted, token 33
    Note over A: long pause, lease expires
    B->>L: acquire
    L-->>B: granted, token 34
    B->>S: write(token 34)
    S-->>B: ok, highest seen is 34
    A->>S: write(token 33)
    S-->>A: rejected, 33 is stale
```

```python
class FencedStorage:
    def __init__(self) -> None:
        self.highest_token = 0
        self.value: str | None = None

    def write(self, token: int, value: str) -> bool:
        if token < self.highest_token:
            return False  # A newer lock holder has already written.
        self.highest_token, self.value = token, value
        return True


s = FencedStorage()
print(s.write(34, "from B"), s.write(33, "from A (stale)"), s.value)
```

Better still, avoid the lock: a conditional write (compare-and-set on a version column) often gives you the same safety with no lock service at all. See [concurrency patterns](06-concurrency-patterns.md).

### Leader election

Some jobs need exactly one active instance: a scheduler, a shard coordinator, the primary in a replicated database. Leader election picks one and replaces it when it fails. Practical options:

- Use a consensus-backed store (etcd, ZooKeeper, Consul) to hold a lease; the holder is leader and renews it periodically. Kubernetes uses lease objects for this.
- Use a consensus protocol (Raft, Paxos) directly, as databases and the coordination stores themselves do.

Leader election has the same pause problem as locks, so a deposed leader must be fenced: include the leader's term or epoch number in its writes so followers and storage reject an old leader. See [consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md).

## Scaling and isolation patterns

### Sharding

Split data horizontally by a key (user ID, tenant ID) so each shard holds a subset and handles a subset of traffic. Choosing the key is the whole game: it must spread load evenly and keep most queries on a single shard. Cross-shard queries and transactions become expensive. Details in [sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md).

### Cell-based architecture

Go one step further and shard the **whole stack**. A cell is a complete, independent copy of your service (app servers, databases, caches, queues) serving a fixed subset of customers. A thin routing layer maps each customer to a cell. A bad deploy, a poison message or a noisy tenant takes down one cell, not everyone, which limits the blast radius. Deploys roll out cell by cell. The costs are more infrastructure, a critical routing layer, and hard work when a customer must move between cells or when features need data from all cells.

### Bulkhead and circuit breaker

A **bulkhead** isolates resources (separate thread pools, connection pools or even clusters per dependency or per customer tier) so one failing dependency cannot exhaust everything. A **circuit breaker** stops calling a dependency that keeps failing, fails fast for a cool-off period, then lets a trial request through to test recovery. Both, with code, are in [reliability patterns](../01-fundamentals/11-reliability-patterns.md).

## Summary table

| Pattern | Problem it solves | Main cost |
|---|---|---|
| API gateway | One entry point for auth, routing, rate limits | Shared bottleneck and single point of failure if not scaled |
| Backend for frontend | Each client needs a differently shaped API | More services; duplicated aggregation |
| Service discovery | Finding healthy instances that come and go | Registry to operate; stale entries |
| Sidecar and service mesh | Consistent mTLS, retries, telemetry across languages | Latency per hop, memory, operational complexity |
| Strangler fig | Replacing a legacy system safely | Two systems running in parallel for a long time |
| Saga | Multi-service business transaction without 2PC | Compensation logic, intermediate states visible to users |
| Transactional outbox | Atomically saving state and publishing an event | Relay process, duplicates downstream |
| Idempotent consumer | At-least-once delivery causing double effects | Dedup storage and its retention |
| CQRS | Reads and writes with very different shapes or scale | Eventual consistency, more stores |
| Event sourcing | Audit trail, history, rebuildable views | Event schema forever, snapshots, unfamiliar model |
| Lock with fencing tokens | Mutual exclusion that survives pauses | Lock service plus storage that checks tokens |
| Leader election | Exactly one active coordinator | Consensus store; failover delay |
| Sharding | Data or traffic too big for one node | Cross-shard queries, rebalancing |
| Cell-based architecture | Limiting blast radius at large scale | Duplicate infrastructure, routing layer |
| Bulkhead and circuit breaker | Cascading failures | Tuning, partially degraded responses |

## Trade-offs

| Decision | Choose the first when | Choose the second when |
|---|---|---|
| Orchestration vs choreography | The flow has many steps and needs visibility and timeouts | Few steps, loosely related teams, simple reactions |
| Saga vs two-phase commit | Services own separate databases and must stay available | All participants support XA-style transactions and you can accept blocking |
| Outbox relay vs change data capture | Simple setup, modest volume | High volume, you already run CDC infrastructure |
| CQRS vs read replicas | Read shapes differ from the write model | Same shape, you just need more read capacity |
| Distributed lock vs conditional write | The protected thing has no compare-and-set | You can put a version check in the write itself |

## Common mistakes

- Writing to the database and then publishing to Kafka in the same request handler, and calling it reliable.
- Assuming exactly-once delivery from a broker. Plan for duplicates and reordering everywhere.
- Compensations that can fail permanently. They must be idempotent and retried until they succeed, with alerts if they cannot.
- Using a Redis key with a TTL as a lock for correctness-critical work without fencing tokens.
- Putting business logic into the API gateway or the service mesh configuration.
- Adopting event sourcing for a CRUD app because it sounds advanced.
- Choosing a shard key that creates hot spots (a timestamp, or a celebrity's user ID).

## Interview angle

When a design crosses service boundaries, say out loud how the data stays consistent. "Order service writes the order and an outbox row in one transaction; a relay publishes `OrderPlaced`; payment consumes it idempotently using the order ID; if payment fails, the order saga cancels the order." That one sentence covers four patterns and shows you know the failure modes.

Likely follow-ups:

- **Why not a distributed transaction (two-phase commit)?** It blocks if the coordinator fails, couples availability of all participants, and many brokers and cloud databases do not support it. Sagas trade isolation for availability.
- **How does a consumer stay idempotent if the side effect is an external API call?** Pass an idempotency key derived from the message ID to that API, or record intent in your database first and reconcile.
- **What is the difference between event sourcing and an event-driven architecture?** Event-driven means services communicate with events. Event sourcing means the events are the system of record for one service's state. You can do either without the other.
- **Why are fencing tokens needed if the lock has a TTL?** A paused client cannot know its lease expired, so the resource itself must reject stale writers.
- **When would you choose cells over plain sharding?** When the risk you are managing is correlated failure (bad deploys, noisy neighbours, regional incidents), not just data size.

## Related notes

- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Reliability patterns](../01-fundamentals/11-reliability-patterns.md)
- [Consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md)
- [Sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md)
- [Concurrency patterns](06-concurrency-patterns.md)
- [Payment system case study](../03-case-studies/06-payment-system.md)
- [Distributed job scheduler case study](../03-case-studies/09-distributed-job-scheduler.md)
