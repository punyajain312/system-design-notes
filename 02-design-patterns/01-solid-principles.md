# SOLID principles and friends

> SOLID is five rules of thumb for arranging classes so that a change in one place does not ripple through ten others. DRY, KISS, YAGNI, composition over inheritance and dependency injection complete the toolkit.

## Why it matters

Most of the cost of software comes after the first release: new payment methods, new report formats, a database swap, a test suite that needs to run without a network. Code that follows these principles absorbs that kind of change with small, local edits. Code that ignores them turns every feature into a hunt through tangled classes.

These ideas also scale up. "One reason to change" for a class is the same idea as "one team owns one service". "Depend on an interface, not a concrete thing" is how you swap a cache or a queue in a system design without rewriting callers. Interviewers in low-level design rounds expect you to name these principles and, more importantly, to show the problem each one fixes.

A warning before you start: these are heuristics, not laws. Applied blindly they produce a forest of one-method interfaces. The goal is code that is easy to change, not code that scores well on a checklist.

## S: Single responsibility principle

A class should have one reason to change. "Reason to change" means one group of people or one kind of requirement that can force an edit.

### Before

```python
import json


class SalesReport:
    def __init__(self, orders: list[dict]):
        self.orders = orders

    def total(self) -> float:
        return sum(o["amount"] for o in self.orders)

    def to_json(self) -> str:
        return json.dumps({"total": self.total(), "count": len(self.orders)})

    def send_email(self, to: str) -> None:
        # Imagine SMTP code here.
        print(f"Sending to {to}: {self.to_json()}")


SalesReport([{"amount": 10.0}, {"amount": 5.5}]).send_email("cfo@example.com")
```

This class changes when finance changes how totals are computed, when another team wants CSV instead of JSON, and when ops moves from SMTP to an email API. Three teams editing one file means merge conflicts and accidental breakage. You also cannot test `total` without dragging in email code.

### After

```python
import json
from dataclasses import dataclass


@dataclass
class SalesSummary:
    total: float
    count: int


def summarise(orders: list[dict]) -> SalesSummary:
    return SalesSummary(total=sum(o["amount"] for o in orders), count=len(orders))


class JsonFormatter:
    def format(self, summary: SalesSummary) -> str:
        return json.dumps({"total": summary.total, "count": summary.count})


class EmailSender:
    def send(self, to: str, body: str) -> None:
        print(f"Sending to {to}: {body}")


summary = summarise([{"amount": 10.0}, {"amount": 5.5}])
EmailSender().send("cfo@example.com", JsonFormatter().format(summary))
```

Each piece now has one owner. Calculation is a pure function you can test in one line.

## O: Open/closed principle

Code should be open for extension and closed for modification: you add new behaviour by adding new code, not by editing working code.

### Before

```python
def shipping_cost(method: str, weight_kg: float) -> float:
    if method == "standard":
        return 5 + 1.0 * weight_kg
    elif method == "express":
        return 15 + 2.5 * weight_kg
    elif method == "drone":
        return 30.0
    raise ValueError(method)


print(shipping_cost("express", 2))
```

Every new shipping method means editing this function, re-testing every branch, and touching a file that other teams also edit. Similar `if` chains tend to multiply across the codebase.

### After

```python
from typing import Protocol


class ShippingMethod(Protocol):
    def cost(self, weight_kg: float) -> float: ...


class Standard:
    def cost(self, weight_kg: float) -> float:
        return 5 + 1.0 * weight_kg


class Express:
    def cost(self, weight_kg: float) -> float:
        return 15 + 2.5 * weight_kg


METHODS: dict[str, ShippingMethod] = {"standard": Standard(), "express": Express()}


def shipping_cost(method: str, weight_kg: float) -> float:
    return METHODS[method].cost(weight_kg)


# Adding a method is new code plus one registry line. shipping_cost never changes.
class Drone:
    def cost(self, weight_kg: float) -> float:
        return 30.0


METHODS["drone"] = Drone()
print(shipping_cost("express", 2), shipping_cost("drone", 1))
```

This is the Strategy pattern in disguise; see [behavioral patterns](04-behavioral-patterns.md).

## L: Liskov substitution principle

If code works with a base type, it must keep working when you hand it any subtype. A subclass may do more, but it must not demand more (stricter inputs) or promise less (weaker outputs, surprise exceptions).

### Before

```python
class FileStore:
    def __init__(self) -> None:
        self.files: dict[str, bytes] = {}

    def read(self, key: str) -> bytes:
        return self.files[key]

    def write(self, key: str, data: bytes) -> None:
        self.files[key] = data


class ArchiveStore(FileStore):
    """Archived data is immutable, so writes are refused."""

    def write(self, key: str, data: bytes) -> None:
        raise PermissionError("archive is read-only")


def save_thumbnail(store: FileStore, key: str, data: bytes) -> None:
    store.write(key, data)  # Fine for FileStore, explodes for ArchiveStore.


save_thumbnail(FileStore(), "a.png", b"...")
try:
    save_thumbnail(ArchiveStore(), "a.png", b"...")
except PermissionError as e:
    print("LSP violation:", e)
```

`ArchiveStore` "is a" `FileStore` in English but not in behaviour. Callers now need `isinstance` checks, which defeats the point of a shared base class.

### After

```python
from typing import Protocol


class Readable(Protocol):
    def read(self, key: str) -> bytes: ...


class Writable(Protocol):
    def write(self, key: str, data: bytes) -> None: ...


class FileStore:
    def __init__(self) -> None:
        self.files: dict[str, bytes] = {}

    def read(self, key: str) -> bytes:
        return self.files[key]

    def write(self, key: str, data: bytes) -> None:
        self.files[key] = data


class ArchiveStore:
    def __init__(self, files: dict[str, bytes]) -> None:
        self.files = dict(files)

    def read(self, key: str) -> bytes:
        return self.files[key]


def save_thumbnail(store: Writable, key: str, data: bytes) -> None:
    store.write(key, data)


def load(store: Readable, key: str) -> bytes:
    return store.read(key)


fs = FileStore()
save_thumbnail(fs, "a.png", b"img")
print(load(fs, "a.png"), load(ArchiveStore(fs.files), "a.png"))
```

The type checker now stops you from passing an archive to `save_thumbnail`. The classic textbook version of this problem is a `Square` that inherits from `Rectangle` and breaks code that sets width and height independently.

## I: Interface segregation principle

Clients should not be forced to depend on methods they do not use. Prefer several small, focused interfaces to one large one.

### Before

```python
from abc import ABC, abstractmethod


class UserRepository(ABC):
    @abstractmethod
    def get(self, user_id: int) -> dict: ...
    @abstractmethod
    def save(self, user: dict) -> None: ...
    @abstractmethod
    def delete(self, user_id: int) -> None: ...
    @abstractmethod
    def export_all_to_csv(self) -> str: ...


# A read-only replica client or a test fake must still implement all four,
# usually with "raise NotImplementedError", which is the LSP problem again.
```

### After

```python
from typing import Protocol


class UserReader(Protocol):
    def get(self, user_id: int) -> dict: ...


class UserWriter(Protocol):
    def save(self, user: dict) -> None: ...


def greeting(users: UserReader, user_id: int) -> str:
    return f"Hello, {users.get(user_id)['name']}"


class FakeUsers:  # A test fake only needs the one method the code under test uses.
    def get(self, user_id: int) -> dict:
        return {"id": user_id, "name": "Asha"}


print(greeting(FakeUsers(), 1))
```

`typing.Protocol` gives you structural typing: any object with a matching `get` method qualifies, no inheritance required.

## D: Dependency inversion principle

High-level policy (business rules) should not depend on low-level details (Postgres, SMTP, Stripe). Both should depend on abstractions, and the abstraction should be owned by the high-level side.

### Before

```python
class PostgresOrderRepo:
    def save(self, order: dict) -> None:
        print("INSERT INTO orders ...", order)


class SmtpMailer:
    def send(self, to: str, body: str) -> None:
        print("SMTP ->", to, body)


class OrderService:
    def __init__(self) -> None:
        self.repo = PostgresOrderRepo()  # Hard-wired.
        self.mailer = SmtpMailer()       # Hard-wired.

    def place(self, order: dict) -> None:
        self.repo.save(order)
        self.mailer.send(order["email"], "Thanks for your order")


OrderService().place({"id": 1, "email": "a@example.com"})
```

You cannot unit test `place` without a database and a mail server, and swapping SMTP for an email API means editing business logic.

### After

```mermaid
classDiagram
    class OrderService {
        +place(order)
    }
    class OrderRepository {
        <<interface>>
        +save(order)
    }
    class Notifier {
        <<interface>>
        +send(to, body)
    }
    class PostgresOrderRepo
    class InMemoryOrderRepo
    class EmailNotifier
    OrderService --> OrderRepository : depends on
    OrderService --> Notifier : depends on
    PostgresOrderRepo ..|> OrderRepository
    InMemoryOrderRepo ..|> OrderRepository
    EmailNotifier ..|> Notifier
```

```python
from typing import Protocol


class OrderRepository(Protocol):
    def save(self, order: dict) -> None: ...


class Notifier(Protocol):
    def send(self, to: str, body: str) -> None: ...


class OrderService:
    def __init__(self, repo: OrderRepository, notifier: Notifier) -> None:
        self.repo = repo
        self.notifier = notifier

    def place(self, order: dict) -> None:
        self.repo.save(order)
        self.notifier.send(order["email"], "Thanks for your order")


class InMemoryOrderRepo:
    def __init__(self) -> None:
        self.saved: list[dict] = []

    def save(self, order: dict) -> None:
        self.saved.append(order)


class RecordingNotifier:
    def __init__(self) -> None:
        self.sent: list[tuple[str, str]] = []

    def send(self, to: str, body: str) -> None:
        self.sent.append((to, body))


repo, notifier = InMemoryOrderRepo(), RecordingNotifier()
OrderService(repo, notifier).place({"id": 1, "email": "a@example.com"})
assert repo.saved[0]["id"] == 1 and notifier.sent[0][0] == "a@example.com"
print("order placed and verified without a database")
```

The arrows in the diagram now point from the details towards the abstractions. That is the "inversion".

## Beyond SOLID

### DRY: Don't repeat yourself

Every piece of knowledge should have one authoritative home. The key word is knowledge, not text. Two functions that happen to look alike today but encode different business rules (a tax calculation and a discount calculation) should stay separate, because they will change for different reasons. Merging them creates a shared helper full of flags. A useful rule: tolerate duplication until the third copy, then extract.

### KISS: Keep it simple

Choose the most direct solution that meets the requirement. A dictionary beats a plugin framework, a cron job beats a workflow engine, a single Postgres instance beats a sharded cluster, until the numbers say otherwise. Simple code has fewer places for bugs and is faster for the next engineer to read.

### YAGNI: You aren't gonna need it

Do not build for requirements you only imagine. A `PaymentProvider` interface with one implementation and no second one planned is speculative. You pay for every abstraction in reading time, indirection and tests. Add the seam when the second case actually arrives; with good tests, that refactor is cheap.

### Composition over inheritance

Inheritance couples a subclass to its parent's internals. Deep hierarchies (`Animal -> Bird -> FlyingBird -> ...`) break as soon as a new combination appears. Composition builds behaviour from parts the object holds.

```python
class RetryPolicy:
    def __init__(self, attempts: int) -> None:
        self.attempts = attempts


class JsonCodec:
    def encode(self, data: dict) -> str:
        import json
        return json.dumps(data)


class ApiClient:
    """Holds a codec and a retry policy instead of inheriting from JsonClient or RetryingClient."""

    def __init__(self, codec: JsonCodec, retry: RetryPolicy) -> None:
        self.codec = codec
        self.retry = retry

    def describe(self, payload: dict) -> str:
        return f"{self.codec.encode(payload)} with {self.retry.attempts} attempts"


print(ApiClient(JsonCodec(), RetryPolicy(3)).describe({"q": "hi"}))
```

Inheritance is still fine for true "is-a" relationships with a stable base, such as exception hierarchies or a framework base class you are meant to extend.

### Dependency injection

Dependency injection (DI) means an object receives its collaborators from outside instead of constructing them. The `OrderService` above uses constructor injection, the most common and clearest form. In Python you rarely need a DI framework: build the real object graph in one place at startup (the "composition root", often `main.py` or an app factory) and pass fakes in tests.

```python
def build_app():  # Composition root. Sketch: real classes would open connections here.
    repo = InMemoryOrderRepo()      # swap for PostgresOrderRepo(dsn) in production
    notifier = RecordingNotifier()  # swap for EmailNotifier(api_key)
    return OrderService(repo, notifier)
```

The snippet above is a sketch that reuses the classes from the dependency inversion example.

## Trade-offs

| Principle | What you gain | What it costs | Skip it when |
|---|---|---|---|
| Single responsibility | Small, testable units, fewer merge conflicts | More files and names to navigate | Throwaway scripts |
| Open/closed | New behaviour without touching tested code | An extra layer of indirection | Only one variant exists and no second is planned |
| Liskov substitution | Safe polymorphism, no `isinstance` checks | Forces you to rethink hierarchies | Never really; just avoid the hierarchy |
| Interface segregation | Easy fakes, minimal coupling | Many tiny interfaces if overdone | Interfaces with one consumer |
| Dependency inversion | Testability, swappable infrastructure | Wiring code, harder "go to definition" | Small apps with one database forever |
| DRY | One place to fix a rule | Wrong abstractions if applied to look-alikes | Two pieces of code change for different reasons |
| YAGNI and KISS | Less code, faster delivery | Some later refactoring | Public APIs and data formats that are hard to change later |

## Common mistakes

- Creating an interface for every class "for SOLID". An interface with one implementation and no test fake is noise.
- Splitting a class into ten micro-classes that always change together. That violates the spirit of single responsibility in the other direction.
- Overriding a method to raise `NotImplementedError` in a subclass. This is almost always an LSP violation; split the interface instead.
- Treating DRY as "no two lines may look alike" and producing a helper with five boolean flags.
- Reaching for a DI container in Python when plain constructor arguments would do.
- Using inheritance to share utility code (`class OrderService(LoggingMixin, DbMixin, CacheMixin)`), which makes the method resolution order part of your business logic.

## Interview angle

In a low-level design round, apply the principles visibly rather than reciting them. When you sketch classes, say "I'll keep pricing separate from persistence so each changes independently" or "the service depends on a `PaymentGateway` interface so we can add a provider without touching checkout".

Likely follow-ups:

- **What is the difference between dependency inversion and dependency injection?** Inversion is a design rule about which way dependencies point (towards abstractions). Injection is a technique for supplying the concrete objects from outside. You usually use injection to achieve inversion.
- **Give a real LSP violation.** A read-only subclass that raises on `write`, or a subclass that returns `None` where the base promised a list. Both force callers to special-case the subtype.
- **Does SOLID apply to Python, which has duck typing?** Yes. `typing.Protocol` gives you interfaces without inheritance, and the problems (coupling, untestable code) are language-independent.
- **When would you break DRY on purpose?** When two pieces of code look the same but encode different rules owned by different people, or across service boundaries where sharing a library would couple deployments.
- **How do these relate to microservices?** Single responsibility maps to service boundaries, interface segregation maps to narrow APIs, and dependency inversion maps to depending on contracts (an API schema, an event format) rather than another team's internals.

## Related notes

- [Creational patterns](02-creational-patterns.md)
- [Structural patterns](03-structural-patterns.md)
- [Behavioral patterns](04-behavioral-patterns.md)
- [Distributed system patterns](05-distributed-system-patterns.md)
- [How to approach system design](../01-fundamentals/01-how-to-approach-system-design.md)
