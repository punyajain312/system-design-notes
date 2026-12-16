# Structural patterns

> Structural patterns describe how to wrap, combine and connect objects so they fit together: translate one interface to another, add behaviour without editing a class, hide a messy subsystem, or share data between thousands of small objects.

## Why it matters

Real systems are glued together from parts you did not design: vendor SDKs, legacy modules, a database driver, a feature another team owns. Structural patterns are the standard shapes for that glue. They let you add retries, caching, logging and authorization around existing code without rewriting it, and they keep vendor-specific details out of your business logic.

The same shapes appear at the architecture level. An API gateway is a Facade, a sidecar proxy is a Proxy, an anti-corruption layer is an Adapter, and middleware stacks are Decorators. Knowing the small version makes the big version easier to reason about.

## Adapter

**Intent:** make a class with an incompatible interface usable through the interface your code expects.

**When to use:** integrating a third-party SDK, a legacy module or a second vendor behind an interface you own. Domain-driven design calls a large version of this an anti-corruption layer.

**When not to use:** you control both sides. Change one of them instead of adding a translation layer.

```python
from typing import Protocol


class SmsSender(Protocol):
    def send(self, phone: str, text: str) -> bool: ...


class LegacyTelcoClient:
    """Vendor SDK we cannot change: different names, units and error style."""

    def transmit_message(self, msisdn: str, payload: dict) -> dict:
        return {"status_code": 0 if msisdn.startswith("+") else 17, "ref": "T-991"}


class TelcoSmsAdapter:
    def __init__(self, client: LegacyTelcoClient) -> None:
        self._client = client

    def send(self, phone: str, text: str) -> bool:
        result = self._client.transmit_message(msisdn=phone, payload={"body": text, "enc": "utf8"})
        return result["status_code"] == 0


def send_otp(sms: SmsSender, phone: str, code: str) -> None:
    ok = sms.send(phone, f"Your code is {code}")
    print("sent" if ok else "failed")


send_otp(TelcoSmsAdapter(LegacyTelcoClient()), "+919800000000", "4821")
```

Business code imports `SmsSender` only. When you add a second vendor, you write a second adapter, and failover between vendors becomes possible without touching `send_otp`.

## Decorator

**Intent:** attach extra behaviour to an object or function by wrapping it, keeping the same interface. Wrappers can be stacked.

**When to use:** cross-cutting concerns such as retries, caching, logging, metrics, timing, authorization and rate limiting, especially when you want to mix and match them.

**When not to use:** the "extra" behaviour is core logic. Hiding business rules in wrappers makes the flow hard to follow.

Note that the Gang of Four Decorator (an object that wraps an object) and Python's `@decorator` syntax (a function that wraps a function) are related but not identical. Both are shown.

### Class-based decorator

```python
import time
from typing import Protocol


class KeyValueStore(Protocol):
    def get(self, key: str) -> str | None: ...


class DictStore:
    def __init__(self, data: dict[str, str]) -> None:
        self._data = data

    def get(self, key: str) -> str | None:
        return self._data.get(key)


class TimedStore:
    """Wraps any KeyValueStore and records latency. Same interface in, same out."""

    def __init__(self, inner: KeyValueStore) -> None:
        self._inner = inner
        self.timings_ms: list[float] = []

    def get(self, key: str) -> str | None:
        start = time.perf_counter()
        try:
            return self._inner.get(key)
        finally:
            self.timings_ms.append((time.perf_counter() - start) * 1000)


store = TimedStore(DictStore({"user:1": "Asha"}))
print(store.get("user:1"), len(store.timings_ms))
```

### Python function decorators: retry and caching

```python
import functools
import random
import time


def retry(attempts: int = 3, base_delay_s: float = 0.05, on: tuple = (ConnectionError, TimeoutError)):
    """Retry on transient errors with exponential backoff and full jitter."""

    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, attempts + 1):
                try:
                    return func(*args, **kwargs)
                except on:
                    if attempt == attempts:
                        raise
                    time.sleep(random.uniform(0, base_delay_s * 2 ** (attempt - 1)))
        return wrapper
    return decorator


def ttl_cache(ttl_s: float):
    """Cache results per argument tuple for ttl_s seconds."""

    def decorator(func):
        cache: dict[tuple, tuple[float, object]] = {}

        @functools.wraps(func)
        def wrapper(*args):
            now = time.monotonic()
            hit = cache.get(args)
            if hit and now - hit[0] < ttl_s:
                return hit[1]
            value = func(*args)
            cache[args] = (now, value)
            return value
        return wrapper
    return decorator


calls = {"n": 0}


@ttl_cache(ttl_s=60)
@retry(attempts=4, base_delay_s=0.01)
def fetch_exchange_rate(pair: str) -> float:
    calls["n"] += 1
    if calls["n"] < 3:
        raise ConnectionError("upstream flaked")
    return 83.2


print(fetch_exchange_rate("USD/INR"), fetch_exchange_rate("USD/INR"), "upstream calls:", calls["n"])
```

Order matters: here the cache sits outside the retry, so a cache hit never triggers a network call. Only retry operations that are safe to repeat (idempotent); retrying a non-idempotent payment call can charge twice. For in-process caching of pure functions, the standard library already has `functools.lru_cache` and `functools.cache`. See [reliability patterns](../01-fundamentals/11-reliability-patterns.md) for backoff and jitter in depth.

## Facade

**Intent:** give a simple, high-level entry point to a complex subsystem.

**When to use:** callers need one common workflow ("publish a video") that touches many components (storage, transcoder, metadata, search index, notifications).

**When not to use:** the facade becomes a god object that every feature routes through. Keep facades thin and focused on one workflow.

```python
class BlobStorage:
    def upload(self, key: str, data: bytes) -> str:
        return f"blob://{key}"


class Transcoder:
    def enqueue(self, blob_url: str, profiles: list[str]) -> str:
        return "job-17"


class MetadataDb:
    def insert(self, video_id: str, title: str, job_id: str) -> None:
        print(f"saved {video_id} ({title}) pending {job_id}")


class VideoPublishing:
    """Facade: one call for the controller, three subsystems behind it."""

    def __init__(self, storage: BlobStorage, transcoder: Transcoder, db: MetadataDb) -> None:
        self.storage, self.transcoder, self.db = storage, transcoder, db

    def publish(self, video_id: str, title: str, data: bytes) -> str:
        url = self.storage.upload(f"raw/{video_id}", data)
        job = self.transcoder.enqueue(url, ["1080p", "720p", "360p"])
        self.db.insert(video_id, title, job)
        return job


print(VideoPublishing(BlobStorage(), Transcoder(), MetadataDb()).publish("v9", "Demo", b"..."))
```

The subsystems are still available to code that needs fine control; the facade does not hide them, it just offers a shortcut.

## Proxy

**Intent:** stand in for another object with the same interface and control access to it.

Proxy and Decorator have the same structure. The difference is purpose: a decorator adds behaviour, a proxy controls access (when, whether, or from where the real object is reached). Three common kinds:

- **Caching proxy:** serves repeated reads from memory and only calls the real object on a miss.
- **Virtual (lazy) proxy:** delays creating an expensive object until first use.
- **Protection proxy:** checks permissions before forwarding.

Remote proxies (an RPC client stub that looks like a local object) and sidecar proxies in a service mesh are the distributed versions.

```python
from typing import Protocol


class DocumentStore(Protocol):
    def read(self, doc_id: str) -> str: ...


class S3LikeStore:
    def __init__(self) -> None:
        print("expensive client created")  # e.g. credentials, connection setup
        self.reads = 0

    def read(self, doc_id: str) -> str:
        self.reads += 1
        return f"contents of {doc_id}"


class LazyStore:
    """Virtual proxy: builds the real store on first use."""

    def __init__(self) -> None:
        self._real: S3LikeStore | None = None

    def read(self, doc_id: str) -> str:
        if self._real is None:
            self._real = S3LikeStore()
        return self._real.read(doc_id)


class CachingStore:
    def __init__(self, inner: DocumentStore) -> None:
        self._inner, self._cache = inner, {}

    def read(self, doc_id: str) -> str:
        if doc_id not in self._cache:
            self._cache[doc_id] = self._inner.read(doc_id)
        return self._cache[doc_id]


class ProtectedStore:
    def __init__(self, inner: DocumentStore, user_roles: set[str]) -> None:
        self._inner, self._roles = inner, user_roles

    def read(self, doc_id: str) -> str:
        if doc_id.startswith("hr/") and "hr" not in self._roles:
            raise PermissionError(f"not allowed to read {doc_id}")
        return self._inner.read(doc_id)


print("proxy built, no client yet")
store = ProtectedStore(CachingStore(LazyStore()), user_roles={"engineer"})
print(store.read("design/doc1"), store.read("design/doc1"))
try:
    store.read("hr/salaries")
except PermissionError as e:
    print(e)
```

```mermaid
flowchart LR
    C["Caller"] --> P["ProtectedStore (checks roles)"]
    P --> K["CachingStore (memory hit or miss)"]
    K --> L["LazyStore (creates client on first use)"]
    L --> R["S3LikeStore (real object)"]
```

## Composite

**Intent:** treat a single object and a group of objects uniformly through one interface, forming a tree.

**When to use:** naturally recursive structures: file systems, organisation charts, UI component trees, nested permission groups, product bundles that contain products and other bundles.

**When not to use:** the structure is flat, or leaves and groups need very different operations.

```python
from dataclasses import dataclass, field


@dataclass
class Product:
    name: str
    price_cents: int

    def price(self) -> int:
        return self.price_cents


@dataclass
class Bundle:
    name: str
    items: list = field(default_factory=list)  # Products or Bundles
    discount_pct: int = 0

    def price(self) -> int:
        subtotal = sum(item.price() for item in self.items)
        return subtotal * (100 - self.discount_pct) // 100


desk_setup = Bundle("Desk setup", [Product("Monitor", 15000), Product("Arm", 3000)], discount_pct=10)
office = Bundle("Office kit", [desk_setup, Product("Chair", 12000)])
print(office.price())  # (18000 * 0.9) + 12000 = 28200
```

The checkout code calls `item.price()` without caring whether `item` is one product or a nested bundle.

## Bridge

**Intent:** split one dimension of variation from another so they can change independently. One hierarchy (the abstraction) holds a reference to the other (the implementation).

**When to use:** you see a class explosion from combining two axes, such as `UrgentEmailNotification`, `UrgentSmsNotification`, `DigestEmailNotification`, `DigestSmsNotification`. With M kinds and N channels, inheritance needs M times N classes; Bridge needs M plus N.

**When not to use:** only one axis actually varies.

```python
from typing import Protocol


class Channel(Protocol):  # Implementation axis
    def deliver(self, to: str, text: str) -> None: ...


class EmailChannel:
    def deliver(self, to: str, text: str) -> None:
        print(f"[email to {to}] {text}")


class SmsChannel:
    def deliver(self, to: str, text: str) -> None:
        print(f"[sms to {to}] {text[:160]}")


class Notification:  # Abstraction axis
    def __init__(self, channel: Channel) -> None:
        self.channel = channel

    def notify(self, to: str, message: str) -> None:
        self.channel.deliver(to, message)


class UrgentNotification(Notification):
    def notify(self, to: str, message: str) -> None:
        self.channel.deliver(to, f"URGENT: {message}")


class DigestNotification(Notification):
    def notify_many(self, to: str, messages: list[str]) -> None:
        self.channel.deliver(to, f"{len(messages)} updates: " + "; ".join(messages))


UrgentNotification(SmsChannel()).notify("+15550100", "Card used abroad")
DigestNotification(EmailChannel()).notify_many("a@example.com", ["New follower", "PR merged"])
```

Bridge is usually designed up front, while Adapter is retrofitted to make existing things fit.

## Flyweight

**Intent:** share the common, immutable part of many objects (intrinsic state) and keep only the varying part (extrinsic state) per object.

**When to use:** you have huge numbers of similar objects and memory is the bottleneck: map markers, glyphs in a text editor, particles in a game, repeated strings in a parsed log.

**When not to use:** object counts are modest. Measure before optimising.

```python
import sys
from dataclasses import dataclass


@dataclass(frozen=True)
class VehicleIcon:  # Intrinsic: shared, immutable, potentially large
    kind: str
    svg: str


class IconFactory:
    _cache: dict[str, VehicleIcon] = {}

    @classmethod
    def get(cls, kind: str) -> VehicleIcon:
        if kind not in cls._cache:
            cls._cache[kind] = VehicleIcon(kind, "<svg>" + "x" * 2000 + "</svg>")
        return cls._cache[kind]


class Marker:  # Extrinsic: per vehicle
    __slots__ = ("lat", "lng", "icon")

    def __init__(self, lat: float, lng: float, icon: VehicleIcon) -> None:
        self.lat, self.lng, self.icon = lat, lng, icon


markers = [Marker(12.97 + i * 1e-4, 77.59, IconFactory.get("car" if i % 3 else "bike")) for i in range(100_000)]
print(len(markers), "markers share", len(IconFactory._cache), "icons")
print("one marker is about", sys.getsizeof(markers[0]), "bytes (excluding the shared icon)")
```

Python already applies the idea internally: small integers are cached, and `sys.intern` lets you share identical strings. `__slots__` is a complementary trick that removes the per-instance dictionary.

## Summary table

| Pattern | One-line purpose | Realistic example | Large-scale cousin |
|---|---|---|---|
| Adapter | Translate one interface to another | Vendor SMS SDK behind `SmsSender` | Anti-corruption layer, protocol translation in a gateway |
| Decorator | Add behaviour by wrapping, same interface | `@retry`, `@ttl_cache`, timing wrapper | Middleware stack, sidecar adding mTLS and metrics |
| Facade | One simple entry to a complex subsystem | `VideoPublishing.publish()` | API gateway, backend-for-frontend |
| Proxy | Control access to an object | Lazy client, caching reader, permission check | Reverse proxy, CDN, service mesh sidecar |
| Composite | Treat items and groups the same | Product bundles, folder trees | Hierarchical config, org permission trees |
| Bridge | Vary two dimensions independently | Notification kind times channel | Driver layers (database dialects, storage backends) |
| Flyweight | Share immutable state across many objects | Map marker icons | String interning, dictionary encoding in columnar stores |

## Trade-offs

| Concern | Benefit | Cost |
|---|---|---|
| Wrapping (Decorator, Proxy) | Add concerns without editing the core class | Deep stacks obscure what actually runs; stack traces get longer |
| Translation (Adapter) | Vendor details isolated in one place | Lowest-common-denominator interfaces can hide useful vendor features |
| Simplification (Facade) | Callers learn one call instead of five | Risk of a god object that everything depends on |
| Sharing (Flyweight) | Large memory savings | Shared state must be immutable; code is less obvious |

## Common mistakes

- Retrying non-idempotent operations in a `@retry` decorator, producing duplicate charges or duplicate emails.
- Forgetting `functools.wraps`, which loses the wrapped function's name and docstring and confuses logs and debuggers.
- Unbounded caches in a decorator. A dict that never evicts is a memory leak; bound the size or use a TTL.
- Letting an Adapter leak vendor types (exceptions, response objects) back to callers, which defeats its purpose.
- Building a Facade that also contains business rules, so it slowly becomes the whole application.
- Mutable flyweights. If one marker changes the shared icon, every marker changes.

## Interview angle

In low-level design, mention Adapter when a question involves third-party providers ("design a notification service with several SMS vendors"), Decorator or Proxy when adding caching and retries, and Composite for tree-shaped data. In system design, name the large-scale cousins: API gateway as a facade, sidecars as proxies.

Likely follow-ups:

- **Decorator vs Proxy?** Same structure. A decorator adds responsibilities and is usually chosen by the client; a proxy controls access to the subject and often manages its lifecycle.
- **Adapter vs Facade?** An adapter makes one interface match another that already exists; a facade defines a new, simpler interface over many classes.
- **How would you add caching to a slow service client without changing it?** Wrap it in a caching proxy with the same interface, with a TTL and size bound, and invalidate on writes you control.
- **Where can a retry decorator go wrong?** Non-idempotent calls, retries at every layer multiplying load (three layers of three retries is 27 calls), and missing jitter causing synchronized retry storms.
- **When does Flyweight matter in practice?** Rendering and in-memory indexes with millions of entries, and storage formats that dictionary-encode repeated values.

## Related notes

- [Creational patterns](02-creational-patterns.md)
- [Behavioral patterns](04-behavioral-patterns.md)
- [Distributed system patterns](05-distributed-system-patterns.md)
- [Reliability patterns](../01-fundamentals/11-reliability-patterns.md)
- [Caching and CDNs](../01-fundamentals/05-caching-and-cdns.md)
