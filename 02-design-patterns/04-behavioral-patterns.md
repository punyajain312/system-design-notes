# Behavioral patterns

> Behavioral patterns are about who does what and who talks to whom: swapping algorithms, reacting to events, modelling state machines, passing requests along a chain, and walking through data lazily.

## Why it matters

Most bugs in business software are not in the algorithms. They are in flow control: an order that gets shipped after it was cancelled, a middleware that runs in the wrong order, an event handler that silently fails and blocks the others. Behavioral patterns give those flows a clear shape that you can read, test and extend.

They also map straight onto distributed systems. Observer becomes publish/subscribe over a message broker. Command becomes a job on a queue. State becomes the lifecycle of a payment or a ride. Chain of Responsibility becomes the middleware pipeline in every web framework and API gateway.

## Strategy

**Intent:** define a family of interchangeable algorithms behind one interface and pick one at runtime.

**When to use:** several ways to do the same job (pricing rules, load-balancing policies, compression codecs, ranking functions) chosen by configuration or context.

**When not to use:** there is only one algorithm and no realistic second one.

In Python a strategy is often just a function. Use a class when it needs state, as the round-robin picker does here.

```python
import itertools
import random
from typing import Callable

Backend = dict  # {"host": str, "active": int}
Picker = Callable[[list[Backend]], Backend]


def random_pick(backends: list[Backend]) -> Backend:
    return random.choice(backends)


def least_connections(backends: list[Backend]) -> Backend:
    return min(backends, key=lambda b: b["active"])


class RoundRobin:
    def __init__(self) -> None:
        self._counter = itertools.count()

    def __call__(self, backends: list[Backend]) -> Backend:
        return backends[next(self._counter) % len(backends)]


class LoadBalancer:
    def __init__(self, backends: list[Backend], pick: Picker) -> None:
        self.backends, self.pick = backends, pick

    def route(self) -> str:
        return self.pick(self.backends)["host"]


pool = [{"host": "10.0.0.1", "active": 7}, {"host": "10.0.0.2", "active": 2}]
print(LoadBalancer(pool, least_connections).route())
rr = LoadBalancer(pool, RoundRobin())
print([rr.route() for _ in range(3)])
```

## Observer and publish/subscribe

**Intent:** let a subject notify any number of dependents when something happens, without knowing who they are.

**When to use:** one event, many independent reactions. "Order placed" should send an email, update analytics and reserve stock, and the order code should not import any of those modules.

**When not to use:** there is exactly one reaction and the order of steps matters. A plain function call is clearer.

```python
from collections import defaultdict
from typing import Callable

Handler = Callable[[dict], None]


class EventBus:
    def __init__(self) -> None:
        self._subs: dict[str, list[Handler]] = defaultdict(list)

    def subscribe(self, event: str, handler: Handler) -> None:
        self._subs[event].append(handler)

    def publish(self, event: str, payload: dict) -> None:
        for handler in self._subs[event]:
            try:
                handler(payload)
            except Exception as e:  # One broken observer must not block the rest.
                print(f"handler {handler.__name__} failed: {e}")


def send_receipt(p: dict) -> None:
    print("email receipt for", p["order_id"])


def reserve_stock(p: dict) -> None:
    raise RuntimeError("inventory service down")


def track(p: dict) -> None:
    print("analytics event", p["order_id"])


bus = EventBus()
for h in (send_receipt, reserve_stock, track):
    bus.subscribe("order.placed", h)
bus.publish("order.placed", {"order_id": "o-1"})
```

**Observer vs publish/subscribe.** The classic Observer is in-process and synchronous: subscribers run inside `publish`, so a slow subscriber slows the publisher and a crash loses the event. Publish/subscribe puts a broker (Kafka, RabbitMQ, a cloud pub/sub service, Redis streams) between the two sides. Publishers and subscribers are then decoupled in time (the subscriber can be down), in space (different services) and in scale (many consumer instances). You pay with at-least-once delivery, so consumers must handle duplicates. See [queues and streams](../01-fundamentals/10-queues-streams-and-async-processing.md) and [the idempotent consumer pattern](05-distributed-system-patterns.md).

## Command

**Intent:** turn a request into an object that holds everything needed to execute it later, so you can queue it, log it, retry it or undo it.

**When to use:** undo and redo, job queues, audit logs, macro recording, and any "do this later, maybe on another machine" design.

**When not to use:** the action is immediate, single-use and never needs history.

```python
from dataclasses import dataclass, field
from typing import Protocol


class Command(Protocol):
    def execute(self) -> None: ...
    def undo(self) -> None: ...


@dataclass
class Cart:
    items: dict[str, int] = field(default_factory=dict)


@dataclass
class AddItem:
    cart: Cart
    sku: str
    qty: int

    def execute(self) -> None:
        self.cart.items[self.sku] = self.cart.items.get(self.sku, 0) + self.qty

    def undo(self) -> None:
        self.cart.items[self.sku] -= self.qty
        if self.cart.items[self.sku] == 0:
            del self.cart.items[self.sku]


class History:
    def __init__(self) -> None:
        self._done: list[Command] = []
        self._undone: list[Command] = []

    def run(self, cmd: Command) -> None:
        cmd.execute()
        self._done.append(cmd)
        self._undone.clear()  # A new action invalidates the redo stack.

    def undo(self) -> None:
        if self._done:
            cmd = self._done.pop()
            cmd.undo()
            self._undone.append(cmd)

    def redo(self) -> None:
        if self._undone:
            self.run(self._undone.pop())


cart, history = Cart(), History()
history.run(AddItem(cart, "book", 1))
history.run(AddItem(cart, "pen", 3))
history.undo()
print(cart.items)  # {'book': 1}
history.redo()
print(cart.items)  # {'book': 1, 'pen': 3}
```

A job on a task queue (`{"type": "send_invoice", "order_id": 42}`) is a serialized Command. Store the data, not a live object, so any worker can execute it.

## State

**Intent:** let an object change its behaviour when its internal state changes, and make illegal transitions impossible.

**When to use:** anything with a lifecycle: orders, payments, rides, support tickets, deployments. If you see `if status == "paid" and not shipped and not cancelled`, you need an explicit state machine.

**When not to use:** two states and one transition. A boolean is fine.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Paid : pay
    Created --> Cancelled : cancel
    Paid --> Shipped : ship
    Paid --> Refunded : cancel
    Shipped --> Delivered : deliver
    Delivered --> Refunded : refund
    Cancelled --> [*]
    Refunded --> [*]
    Delivered --> [*]
```

A transition table is the most readable Python implementation. Every legal move is in one place and everything else is rejected.

```python
from enum import Enum


class S(str, Enum):
    CREATED = "created"
    PAID = "paid"
    SHIPPED = "shipped"
    DELIVERED = "delivered"
    CANCELLED = "cancelled"
    REFUNDED = "refunded"


TRANSITIONS: dict[tuple[S, str], S] = {
    (S.CREATED, "pay"): S.PAID,
    (S.CREATED, "cancel"): S.CANCELLED,
    (S.PAID, "ship"): S.SHIPPED,
    (S.PAID, "cancel"): S.REFUNDED,
    (S.SHIPPED, "deliver"): S.DELIVERED,
    (S.DELIVERED, "refund"): S.REFUNDED,
}


class IllegalTransition(Exception):
    pass


class Order:
    def __init__(self, order_id: str) -> None:
        self.order_id, self.state = order_id, S.CREATED

    def apply(self, event: str) -> None:
        nxt = TRANSITIONS.get((self.state, event))
        if nxt is None:
            raise IllegalTransition(f"{event!r} not allowed in state {self.state.value}")
        print(f"{self.order_id}: {self.state.value} -> {nxt.value}")
        self.state = nxt


o = Order("o-7")
for e in ("pay", "ship", "cancel"):
    try:
        o.apply(e)
    except IllegalTransition as err:
        print("rejected:", err)
```

In a database, back this with a conditional update so two concurrent requests cannot both move the order: `UPDATE orders SET state = 'shipped' WHERE id = 7 AND state = 'paid'`, then check that one row changed. The Gang of Four version uses one class per state, each with its own methods; that is worth it when each state has substantial, different behaviour rather than just different allowed transitions.

## Template Method

**Intent:** fix the skeleton of an algorithm in a base class and let subclasses fill in specific steps.

**When to use:** several jobs share the same overall flow (validate, extract, transform, load, report) but differ in a few steps.

**When not to use:** the variation is large or you need to combine variations freely. Prefer Strategy (composition) in that case.

```python
from abc import ABC, abstractmethod


class Importer(ABC):
    def run(self, source: str) -> int:  # The template: subclasses do not override this.
        rows = self.extract(source)
        clean = [self.transform(r) for r in rows if self.is_valid(r)]
        self.load(clean)
        return len(clean)

    @abstractmethod
    def extract(self, source: str) -> list[dict]: ...

    @abstractmethod
    def transform(self, row: dict) -> dict: ...

    def is_valid(self, row: dict) -> bool:  # Hook with a sensible default.
        return True

    def load(self, rows: list[dict]) -> None:
        print(f"loaded {len(rows)} row(s)")


class CsvUserImporter(Importer):
    def extract(self, source: str) -> list[dict]:
        header, *lines = source.strip().splitlines()
        keys = header.split(",")
        return [dict(zip(keys, line.split(","))) for line in lines]

    def transform(self, row: dict) -> dict:
        return {"email": row["email"].lower(), "name": row["name"].title()}

    def is_valid(self, row: dict) -> bool:
        return "@" in row["email"]


print(CsvUserImporter().run("email,name\nA@X.COM,asha rao\nbad,bob"))
```

## Chain of Responsibility

**Intent:** pass a request along a chain of handlers. Each one either handles it, modifies it and passes it on, or stops the chain.

**When to use:** request middleware (authentication, rate limiting, logging, compression), validation pipelines, support escalation, approval workflows.

**When not to use:** every handler must always run in a fixed order with no short-circuiting. A simple list of function calls is clearer.

```mermaid
flowchart LR
    R["Incoming request"] --> L["Logging"]
    L --> A["Auth check"]
    A -->|"no token"| E1["401 response"]
    A --> RL["Rate limiter"]
    RL -->|"over limit"| E2["429 response"]
    RL --> H["Route handler"]
```

```python
from typing import Callable

Request = dict
Response = tuple[int, str]
Handler = Callable[[Request], Response]
Middleware = Callable[[Handler], Handler]


def logging_mw(next_h: Handler) -> Handler:
    def h(req: Request) -> Response:
        resp = next_h(req)
        print(f"{req['path']} -> {resp[0]}")
        return resp
    return h


def auth_mw(next_h: Handler) -> Handler:
    def h(req: Request) -> Response:
        if req.get("token") != "valid":
            return 401, "unauthorized"  # Short-circuit: the chain stops here.
        return next_h({**req, "user": "u-1"})
    return h


def rate_limit_mw(limit: int) -> Middleware:
    counts: dict[str, int] = {}

    def mw(next_h: Handler) -> Handler:
        def h(req: Request) -> Response:
            counts[req["user"]] = counts.get(req["user"], 0) + 1
            if counts[req["user"]] > limit:
                return 429, "too many requests"
            return next_h(req)
        return h
    return mw


def handler(req: Request) -> Response:
    return 200, f"hello {req['user']}"


def build(h: Handler, middlewares: list[Middleware]) -> Handler:
    for mw in reversed(middlewares):  # First in the list runs first.
        h = mw(h)
    return h


app = build(handler, [logging_mw, auth_mw, rate_limit_mw(limit=2)])
for token in ("valid", "nope", "valid", "valid"):
    app({"path": "/me", "token": token})
```

This is exactly how WSGI and ASGI middleware, Express handlers and gateway filter chains work.

## Iterator and generators

**Intent:** walk through a collection without exposing how it is stored, and produce items lazily.

**When to use:** paginated APIs, large files, database cursors, streams. Python generators make this a one-keyword pattern: `yield`.

**When not to use:** the data is small and you need random access; a list is fine.

```python
from itertools import islice
from typing import Iterator


def fake_api(cursor: int | None, page_size: int = 3) -> dict:
    data = list(range(1, 9))
    start = cursor or 0
    nxt = start + page_size
    return {"items": data[start:nxt], "next": nxt if nxt < len(data) else None}


def all_items() -> Iterator[int]:
    cursor = None
    while True:
        page = fake_api(cursor)
        yield from page["items"]  # Callers see one flat stream.
        cursor = page["next"]
        if cursor is None:
            return


def batched(items: Iterator[int], size: int) -> Iterator[list[int]]:
    while batch := list(islice(items, size)):
        yield batch


print(list(islice(all_items(), 4)))  # Only fetches the pages it needs.
print(list(batched(all_items(), 5)))
```

Memory stays constant no matter how many pages exist, and callers can stop early. Python 3.12 added `itertools.batched`; the hand-written version above works on older versions.

## Mediator

**Intent:** route communication between many objects through one coordinator, so they do not reference each other directly.

**When to use:** N components that would otherwise need N times N connections: chat rooms, UI forms where fields affect each other, a workflow coordinator. In distributed systems, a saga orchestrator plays this role.

**When not to use:** the mediator would end up holding all the business logic. That is a god object with a new name.

```python
class ChatRoom:
    def __init__(self) -> None:
        self.members: dict[str, "Member"] = {}

    def join(self, m: "Member") -> None:
        self.members[m.name] = m

    def relay(self, sender: str, text: str) -> None:
        for name, m in self.members.items():
            if name != sender:
                m.receive(sender, text)


class Member:
    def __init__(self, name: str, room: ChatRoom) -> None:
        self.name, self.room = name, room
        room.join(self)

    def say(self, text: str) -> None:
        self.room.relay(self.name, text)  # Members only know the room.

    def receive(self, sender: str, text: str) -> None:
        print(f"{self.name} got from {sender}: {text}")


room = ChatRoom()
a, b, c = Member("asha", room), Member("ben", room), Member("chen", room)
a.say("standup in 5")
```

## Memento

**Intent:** capture an object's state as an opaque snapshot so it can be restored later, without exposing its internals.

**When to use:** undo by snapshot (simpler than per-command undo when changes are complex), checkpoints in long-running jobs, "discard changes" in editors. Large-scale cousins are database snapshots and stream-processing checkpoints.

```python
from dataclasses import dataclass, replace


@dataclass(frozen=True)
class EditorState:
    text: str
    cursor: int


class Editor:
    def __init__(self) -> None:
        self._state = EditorState("", 0)

    def type(self, s: str) -> None:
        self._state = EditorState(self._state.text + s, self._state.cursor + len(s))

    def save(self) -> EditorState:
        return replace(self._state)  # The memento. Immutable, so safe to hand out.

    def restore(self, m: EditorState) -> None:
        self._state = m


ed = Editor()
ed.type("Hello")
checkpoint = ed.save()
ed.type(", wrold")
ed.restore(checkpoint)
print(ed.save().text)  # Hello
```

Snapshots cost memory proportional to state size, so keep a bounded number or store diffs.

## Summary table

| Pattern | Problem it solves | Python idiom | Distributed cousin |
|---|---|---|---|
| Strategy | Swap algorithms at runtime | Pass a function | Pluggable load-balancing or sharding policy |
| Observer | Many reactions to one event | Callback list | Pub/sub over a broker |
| Command | Queue, log, retry or undo actions | Dataclass with `execute` | Job on a task queue |
| State | Enforce a lifecycle | Transition table with an Enum | Conditional `UPDATE ... WHERE state = ?` |
| Template Method | Shared skeleton, varying steps | Abstract base class with hooks | Pipeline framework with plug-in stages |
| Chain of Responsibility | Pass a request through filters | Middleware closures | Gateway filters, service mesh policies |
| Iterator | Lazy traversal | Generators, `yield from` | Cursor pagination, stream consumers |
| Mediator | Remove many-to-many coupling | Coordinator object | Saga orchestrator |
| Memento | Snapshot and restore | Frozen dataclass | Checkpoints and database snapshots |

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Observer instead of direct calls | Publisher does not know subscribers; easy to add reactions | Harder to trace what happens on an event; ordering and error handling are implicit |
| Command objects | History, retries, serialization | More classes for simple actions |
| Explicit state machine | Illegal transitions are impossible | Up-front modelling; schema changes when states change |
| Template Method (inheritance) | Flow enforced in one place | Subclasses coupled to the base class |
| Strategy (composition) | Mix and match freely | Callers must choose and wire the strategy |

## Common mistakes

- Running observers synchronously inside a request and letting one slow subscriber add latency to every order.
- Using in-process observers for work that must not be lost. If the process crashes, the event is gone; use a durable queue or the [transactional outbox](05-distributed-system-patterns.md).
- Updating status columns with free-form strings and no transition rules, which lets orders go from "cancelled" to "shipped".
- Middleware in the wrong order, for example rate limiting before authentication (you cannot limit per user before you know the user) or logging after a short-circuit that skips it.
- Generators that hold open database cursors or files and are never exhausted. Use context managers or close them explicitly.
- A Mediator or orchestrator that accumulates every rule in the system.

## Interview angle

State machines are the most valuable pattern here for interviews. In a payment, ride-sharing or order design, draw the lifecycle early and say how transitions are enforced (a transition table in code plus a conditional update in the database). Mention Observer or pub/sub when one event fans out to several services, and Chain of Responsibility when you describe the request path through a gateway.

Likely follow-ups:

- **Strategy vs State?** Both swap behaviour behind an interface. With Strategy the client chooses; with State the object changes itself as transitions happen.
- **How do you make the order state machine safe under concurrency?** Compare-and-set in the database: update only if the current state is the expected one, and treat zero updated rows as a conflict.
- **What breaks when you move from Observer to a message broker?** Delivery becomes at-least-once and possibly out of order, so consumers must be idempotent and tolerate reordering.
- **How would you implement undo for a collaborative editor?** Per-user Command history with inverse operations; collaborative cases need operational transforms or CRDTs so undo does not clobber others' edits.
- **Why use generators for pagination?** Constant memory, early exit, and callers do not need to know about cursors.

## Related notes

- [Creational patterns](02-creational-patterns.md)
- [Structural patterns](03-structural-patterns.md)
- [Distributed system patterns](05-distributed-system-patterns.md)
- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Payment system case study](../03-case-studies/06-payment-system.md)
- [Load balancing and scaling](../01-fundamentals/04-load-balancing-and-scaling.md)
