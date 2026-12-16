# Creational patterns

> Creational patterns control how objects get made, so the code that uses an object does not have to know which concrete class it is, how it is configured, or whether it is shared.

## Why it matters

`PostgresConnection(host, port, user, password, ssl=True, timeout=5)` scattered across forty files is a problem waiting to happen. When you add a read replica, switch providers or need a fake in tests, you have forty places to change. Creational patterns put object creation behind one seam.

They also matter for resources that are expensive to create. Opening a TLS database connection can take several network round trips (an estimate of a few milliseconds in the same datacenter, far more across regions). A service handling thousands of requests per second cannot afford that on every request, which is why connection pools exist in every serious driver.

Python changes the picture a little. Functions and classes are first-class values, modules are natural singletons, and keyword arguments cover much of what Builder does in Java. This note shows the classic pattern and the Pythonic version side by side.

## Singleton

**Intent:** guarantee one instance of a class and give global access to it.

**When to use:** genuinely process-wide resources where two copies would be a bug, such as a metrics registry or a process-wide connection pool.

**When not to use:** almost everything else. A Singleton is a global variable with a nicer name. It hides dependencies (a function's signature no longer tells you it talks to the database), makes tests share state, and complicates concurrency.

### The classic version

```python
import threading


class Settings:
    _instance = None
    _lock = threading.Lock()

    def __new__(cls):
        if cls._instance is None:
            with cls._lock:  # Double-checked so two threads cannot both create one.
                if cls._instance is None:
                    inst = super().__new__(cls)
                    inst.values = {"db_url": "postgres://localhost/app"}
                    cls._instance = inst
        return cls._instance


assert Settings() is Settings()
print(Settings().values["db_url"])
```

### Why it is often a smell

- **Hidden coupling.** `def charge(order)` that secretly calls `Settings()` cannot be understood or tested from its signature.
- **Test pollution.** One test mutates the singleton and the next test sees it.
- **Lifecycle problems.** It is created on first use, at an unpredictable time, and in a forked worker process it is copied with whatever state the parent had (including open sockets).
- **It is per process anyway.** With four Gunicorn workers on three machines you have twelve "singletons". It never gives you a cluster-wide single instance; for that you need [leader election or a distributed lock](05-distributed-system-patterns.md).

### The Pythonic alternative

A module is imported once per process, so a module-level object already is a singleton. Combine it with dependency injection: create the shared object once at startup and pass it in.

```python
# settings.py (shown inline here)
from dataclasses import dataclass
from functools import lru_cache
import os


@dataclass(frozen=True)
class AppSettings:
    db_url: str
    request_timeout_s: float


@lru_cache(maxsize=1)
def get_settings() -> AppSettings:
    """Built once, lazily. Tests can call get_settings.cache_clear()."""
    return AppSettings(
        db_url=os.environ.get("DB_URL", "postgres://localhost/app"),
        request_timeout_s=float(os.environ.get("TIMEOUT_S", "5")),
    )


assert get_settings() is get_settings()
print(get_settings())
```

The frozen dataclass removes the mutable-global problem, and `cache_clear()` gives tests a clean slate.

## Factory Method

**Intent:** let a function or subclass decide which concrete class to create, so callers depend only on a common interface.

**When to use:** you choose between several implementations at runtime (by config, by country, by tenant) and want the choice in one place.

**When not to use:** there is one implementation. Call the constructor.

The textbook Factory Method is an overridable method on a base class. In Python the everyday form is a factory function backed by a registry, shown here for payment providers.

```python
from typing import Protocol


class PaymentGateway(Protocol):
    def charge(self, amount_cents: int, token: str) -> str: ...


class StripeLikeGateway:
    def __init__(self, api_key: str) -> None:
        self.api_key = api_key

    def charge(self, amount_cents: int, token: str) -> str:
        return f"card-charge:{amount_cents}"


class UpiGateway:
    def __init__(self, merchant_id: str) -> None:
        self.merchant_id = merchant_id

    def charge(self, amount_cents: int, token: str) -> str:
        return f"upi-collect:{amount_cents}"


_REGISTRY = {
    "card": lambda cfg: StripeLikeGateway(cfg["card_api_key"]),
    "upi": lambda cfg: UpiGateway(cfg["upi_merchant_id"]),
}


def create_gateway(method: str, cfg: dict) -> PaymentGateway:
    try:
        return _REGISTRY[method](cfg)
    except KeyError:
        raise ValueError(f"unsupported payment method: {method}") from None


cfg = {"card_api_key": "sk_test", "upi_merchant_id": "m-42"}
print(create_gateway("upi", cfg).charge(49900, "tok"))
```

Checkout code calls `create_gateway(method, cfg)` and never imports a provider class. Adding a wallet provider is one class and one registry line.

```mermaid
classDiagram
    class PaymentGateway {
        <<interface>>
        +charge(amount_cents, token) str
    }
    class StripeLikeGateway
    class UpiGateway
    class Checkout {
        +pay(order)
    }
    class GatewayFactory {
        +create_gateway(method, cfg) PaymentGateway
    }
    StripeLikeGateway ..|> PaymentGateway
    UpiGateway ..|> PaymentGateway
    Checkout --> PaymentGateway : uses
    Checkout ..> GatewayFactory : asks for one
    GatewayFactory ..> PaymentGateway : creates
```

## Abstract Factory

**Intent:** create families of related objects that must be used together, without naming their concrete classes.

**When to use:** you have several parallel families, and mixing members across families is a bug. Common examples: cloud providers (blob store plus queue for AWS, or for GCP, or local fakes for tests), UI themes, database dialects.

**When not to use:** objects do not come in families. A single Factory Method is enough.

```python
from typing import Protocol


class BlobStore(Protocol):
    def put(self, key: str, data: bytes) -> None: ...


class Queue(Protocol):
    def publish(self, msg: str) -> None: ...


class InfraFactory(Protocol):
    def blob_store(self) -> BlobStore: ...
    def queue(self) -> Queue: ...


class LocalBlobStore:
    def __init__(self) -> None:
        self.data: dict[str, bytes] = {}

    def put(self, key: str, data: bytes) -> None:
        self.data[key] = data


class LocalQueue:
    def __init__(self) -> None:
        self.messages: list[str] = []

    def publish(self, msg: str) -> None:
        self.messages.append(msg)


class LocalInfra:
    """Used in tests and local dev. A CloudInfra would return SDK-backed objects."""

    def blob_store(self) -> BlobStore:
        return LocalBlobStore()

    def queue(self) -> Queue:
        return LocalQueue()


def upload_video(infra: InfraFactory, video_id: str, data: bytes) -> None:
    store, q = infra.blob_store(), infra.queue()
    store.put(f"raw/{video_id}", data)
    q.publish(f"transcode:{video_id}")


upload_video(LocalInfra(), "v1", b"\x00\x01")
print("uploaded with local infrastructure")
```

## Builder

**Intent:** construct a complex object step by step, validate it at the end, and return an immutable result.

**When to use:** many optional parts, parts that depend on each other, or construction that must be validated as a whole. HTTP requests, SQL queries, test fixtures and LLM prompt payloads are typical.

**When not to use:** a constructor with keyword arguments and defaults is clear enough. In Python that covers most cases that need Builder in Java.

```python
from __future__ import annotations

import json
from dataclasses import dataclass, field


@dataclass(frozen=True)
class HttpRequest:
    method: str
    url: str
    headers: dict[str, str] = field(default_factory=dict)
    body: bytes | None = None
    timeout_s: float = 5.0


class RequestBuilder:
    def __init__(self, method: str, url: str) -> None:
        self._method, self._url = method.upper(), url
        self._headers: dict[str, str] = {}
        self._body: bytes | None = None
        self._timeout = 5.0

    def header(self, name: str, value: str) -> RequestBuilder:
        self._headers[name] = value
        return self

    def bearer(self, token: str) -> RequestBuilder:
        return self.header("Authorization", f"Bearer {token}")

    def json(self, payload: dict) -> RequestBuilder:
        self._body = json.dumps(payload).encode()
        return self.header("Content-Type", "application/json")

    def timeout(self, seconds: float) -> RequestBuilder:
        self._timeout = seconds
        return self

    def build(self) -> HttpRequest:
        if self._method == "GET" and self._body is not None:
            raise ValueError("GET requests should not carry a body")
        if self._timeout <= 0:
            raise ValueError("timeout must be positive")
        return HttpRequest(self._method, self._url, dict(self._headers), self._body, self._timeout)


req = (
    RequestBuilder("post", "https://api.example.com/v1/orders")
    .bearer("abc123")
    .json({"sku": "X1", "qty": 2})
    .timeout(2.5)
    .build()
)
print(req.method, req.headers["Content-Type"], req.timeout_s)
```

The builder holds mutable state while you assemble; the product is frozen, so it can be shared across threads safely.

## Prototype

**Intent:** create new objects by copying a configured existing one instead of building from scratch.

**When to use:** objects are expensive to configure (parsed templates, loaded config trees) and you need many slightly different copies. Also useful for per-tenant defaults: copy the base, then tweak.

**When not to use:** objects are cheap to build, or contain resources that must not be copied (sockets, locks, file handles).

```python
import copy
from dataclasses import dataclass, field


@dataclass
class NotificationTemplate:
    channel: str
    subject: str
    body: str
    tags: list[str] = field(default_factory=list)

    def clone(self, **changes) -> "NotificationTemplate":
        new = copy.deepcopy(self)  # Deep copy: the tags list must not be shared.
        for k, v in changes.items():
            setattr(new, k, v)
        return new


base = NotificationTemplate("email", "Your order", "Hi {name}, ...", tags=["transactional"])
shipped = base.clone(subject="Your order has shipped")
shipped.tags.append("shipping")
print(base.tags, shipped.tags)  # ['transactional'] ['transactional', 'shipping']
```

The classic bug is a shallow copy (`copy.copy`) where both objects end up sharing the same list.

## Object Pool

**Intent:** keep a set of expensive, reusable objects ready, lend one out per use, and take it back afterwards.

**When to use:** creation is slow and the number of live objects must be capped. Database connections are the canonical example; also HTTP keep-alive connections, threads and GPU contexts.

**When not to use:** objects are cheap (pooling small Python objects is slower than allocating them), or they carry state that is hard to reset between users.

```mermaid
sequenceDiagram
    participant H as Request handler
    participant P as Connection pool
    participant D as Database
    H->>P: acquire(timeout=2s)
    alt idle connection available
        P-->>H: existing connection
    else below max size
        P->>D: open new connection
        D-->>P: connected
        P-->>H: new connection
    else pool exhausted
        P-->>H: wait, then timeout error
    end
    H->>D: run query
    H->>P: release(connection)
```

```python
import queue
import threading
from contextlib import contextmanager


class FakeConnection:
    _ids = 0

    def __init__(self) -> None:
        FakeConnection._ids += 1
        self.id = FakeConnection._ids
        self.healthy = True

    def execute(self, sql: str) -> str:
        return f"conn {self.id}: {sql}"


class ConnectionPool:
    def __init__(self, max_size: int, timeout_s: float = 2.0) -> None:
        self._idle: queue.LifoQueue[FakeConnection] = queue.LifoQueue()
        self._max, self._timeout = max_size, timeout_s
        self._created = 0
        self._lock = threading.Lock()

    def _acquire(self) -> FakeConnection:
        try:
            return self._idle.get_nowait()
        except queue.Empty:
            pass
        with self._lock:
            if self._created < self._max:
                self._created += 1
                return FakeConnection()
        try:  # At the cap: wait for someone to give one back.
            return self._idle.get(timeout=self._timeout)
        except queue.Empty:
            raise TimeoutError("connection pool exhausted") from None

    def _release(self, conn: FakeConnection) -> None:
        if conn.healthy:
            self._idle.put(conn)
        else:
            with self._lock:
                self._created -= 1  # Drop broken connections so a fresh one can be made.

    @contextmanager
    def connection(self):
        conn = self._acquire()
        try:
            yield conn
        except Exception:
            conn.healthy = False  # Conservative: an error may have left it mid-transaction.
            raise
        finally:
            self._release(conn)


pool = ConnectionPool(max_size=2, timeout_s=0.1)
with pool.connection() as c1, pool.connection() as c2:
    print(c1.execute("SELECT 1"), "|", c2.execute("SELECT 2"))
    try:
        with pool.connection():
            pass
    except TimeoutError as e:
        print("third caller:", e)
with pool.connection() as c:
    print("reused:", c.execute("SELECT 3"))
```

A LIFO queue hands out the most recently used connection, which keeps a warm set active and lets idle ones age out. Production pools (SQLAlchemy's pool, psycopg's pool, HikariCP on the JVM) add health checks on checkout, maximum connection lifetime and idle eviction. Pool size matters at the system level too: 50 app instances with 20 connections each is 1,000 database connections, which is why tools like PgBouncer exist. See [databases and indexes](../01-fundamentals/06-databases-and-indexes.md).

## Summary table

| Pattern | Problem it solves | Pythonic shortcut | Watch out for |
|---|---|---|---|
| Singleton | Exactly one shared instance | Module-level object or `lru_cache` getter, injected | Hidden global state, test pollution, per-process only |
| Factory Method | Choose a concrete class at runtime | Function plus dict registry | Factories for classes with one implementation |
| Abstract Factory | Create matching families of objects | A small class or module per family | Growing the interface every time a family needs one more product |
| Builder | Step-by-step construction with validation | Keyword arguments and a frozen dataclass | Builders for objects with three fields |
| Prototype | Many variants of an expensive-to-configure object | `copy.deepcopy`, `dataclasses.replace` | Shallow copies sharing mutable fields |
| Object Pool | Reuse expensive resources with a hard cap | Use your driver's pool | Leaked objects, stale connections, oversized pools |

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Direct constructor call | Obvious, greppable, zero indirection | Every call site changes when construction changes |
| Factory or registry | One place to choose and configure | One more hop when reading code |
| Injected shared instance | Testable, explicit dependencies | Wiring code at startup |
| Global singleton | Convenient access anywhere | Hidden coupling and fragile tests |

## Common mistakes

- Using Singleton to "save memory" for a cheap object. It saves nothing and adds global state.
- Assuming a Python singleton is shared across Gunicorn or Celery worker processes. It is not.
- Creating database connections at import time, before the process forks. Child processes then share one socket and corrupt each other's traffic.
- Not returning pooled objects on error paths. Always use a context manager or `try/finally`.
- Sizing the pool larger than the database can handle. More connections often means more lock contention and lower throughput.
- Writing a Builder whose `build()` does no validation. Then it is just a verbose constructor.

## Interview angle

Creational patterns come up in low-level design ("design a payment module", "design a logging library") and indirectly in system design when you talk about connection pooling. Mention a factory when you introduce multiple providers, and mention pool sizing when you scale out app servers in front of a database.

Likely follow-ups:

- **How do you make a Singleton thread-safe?** Use a lock with double-checked creation, or create it eagerly at import time. In Python the simplest safe option is a module-level instance created at import.
- **Why are singletons hard to test?** State leaks between tests and the dependency is invisible, so you cannot substitute a fake without monkeypatching. Injecting the instance fixes both.
- **Factory Method vs Abstract Factory?** Factory Method creates one product; Abstract Factory creates a family of products that must match.
- **How would you size a database connection pool?** Start small (often near the number of database CPU cores times a small factor), measure wait time on the pool and database load, and remember the total across all app instances.
- **What happens when the pool is exhausted?** Callers wait up to a timeout, then fail fast. Failing fast is better than an unbounded wait that piles up requests; see [reliability patterns](../01-fundamentals/11-reliability-patterns.md).

## Related notes

- [SOLID principles](01-solid-principles.md)
- [Structural patterns](03-structural-patterns.md)
- [Concurrency patterns](06-concurrency-patterns.md)
- [Databases and indexes](../01-fundamentals/06-databases-and-indexes.md)
- [Load balancing and scaling](../01-fundamentals/04-load-balancing-and-scaling.md)
