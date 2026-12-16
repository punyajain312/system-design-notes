# Load balancing and scaling

> Scaling means handling more load by making machines bigger (vertical) or adding more of them (horizontal). A load balancer is what makes horizontal scaling work: it spreads requests across many servers, stops sending traffic to broken ones, and lets you add or remove servers without clients noticing.

## Why it matters

A single server has a ceiling: CPU, memory, network card, open connections. It is also a single point of failure. Running many interchangeable servers behind a load balancer gives you more capacity, fault tolerance (one dies, the others carry on), and zero-downtime deploys (drain a server, update it, put it back).

Almost every design you draw will have a load balancer in it. The interesting questions are which layer it operates at, how it chooses a server, and how it knows a server is healthy.

## Vertical vs horizontal scaling

**Vertical scaling** (scaling up) means a bigger machine: more cores, more RAM, faster disks.

**Horizontal scaling** (scaling out) means more machines sharing the work.

| | Vertical | Horizontal |
|---|---|---|
| Effort | Change the instance size | Needs load balancing, stateless design, maybe sharding |
| Ceiling | The biggest machine you can buy | Very high, add nodes |
| Fault tolerance | One machine is still one failure | Losing one node loses a fraction of capacity |
| Cost curve | Top-end hardware gets disproportionately expensive | Roughly linear with commodity machines |
| Downtime to scale | Often a restart | None, add nodes live |
| Good fit | Databases early on, anything hard to distribute | Stateless web and API tiers, caches, workers |

Do not dismiss vertical scaling. A single modern database server with hundreds of GB of RAM handles a lot of traffic, and "buy a bigger box" is often the right first answer for a stateful component. Scale stateless tiers horizontally from day one because it is cheap to do.

## Stateless services

A service is **stateless** when any instance can handle any request because no instance keeps data between requests that others lack. That is the precondition for horizontal scaling and for using a simple load balancing algorithm.

Where the state goes instead:

- **Sessions:** a shared store such as an in-memory key-value cluster, or a signed token (for example a JWT) that the client sends with each request.
- **Uploaded files:** object storage, not the local disk.
- **Caches:** a shared cache cluster. A per-instance in-memory cache is fine as long as losing it is harmless.
- **Long-running work:** a queue that any worker can pull from. See [queues, streams and async processing](10-queues-streams-and-async-processing.md).

Stateful components (databases, WebSocket gateways, caches) still need scaling, but through replication and sharding, which are harder. See [replication](07-replication.md) and [sharding and consistent hashing](08-sharding-and-consistent-hashing.md).

## Where load balancers sit

```mermaid
flowchart TD
    U["Users"] --> DNS["DNS or global load balancing"]
    DNS --> R1["Region A entry point"]
    DNS --> R2["Region B entry point"]
    R1 --> L4["L4 load balancer pair"]
    L4 --> L7a["L7 proxy 1"]
    L4 --> L7b["L7 proxy 2"]
    L7a -->|"/api/*"| API["API service pool"]
    L7a -->|"/static/*"| ST["Static content service"]
    L7b -->|"/api/*"| API
    L7b -->|"/static/*"| ST
    API --> SVC["Internal services via client-side or sidecar balancing"]
```

Load balancing happens at several levels at once:

- **Global (DNS-based or anycast):** sends users to the nearest healthy region.
- **Edge L4:** spreads TCP connections across a fleet of L7 proxies at very high throughput.
- **L7 proxies:** route each HTTP request by path, host or header to the right service pool.
- **Internal:** between services, either a central proxy, a sidecar proxy next to each service (the service mesh pattern), or a client library that picks a backend itself.

## L4 vs L7 load balancers

The numbers refer to layers of the OSI network model. Layer 4 is transport (TCP, UDP); layer 7 is application (HTTP, gRPC).

**An L4 load balancer** sees IP addresses and ports only. It picks a backend when a connection opens and forwards packets for that connection. It cannot read URLs or headers, and with TLS it just passes encrypted bytes through.

**An L7 load balancer** (often called a reverse proxy) terminates the client's connection, parses the HTTP request, and opens or reuses its own connection to a backend. It can make a decision per request.

| | L4 | L7 |
|---|---|---|
| Decides per | Connection | Request |
| Sees | IPs, ports, protocol | URL, headers, cookies, method, body |
| Features | Very fast, cheap, protocol-agnostic, can pass TLS through | Path routing, TLS termination, retries, rate limiting, auth, compression, canary splits |
| Cost | Low CPU per byte | Higher CPU, adds a little latency |
| Weak spot | Long-lived connections pin all their requests to one backend | Is itself a scaling and failure point |

That weak spot matters with HTTP/2 and gRPC: a client opens one connection and sends thousands of requests on it. An L4 balancer sends all of them to one backend, so load becomes very uneven. Use an L7 balancer or client-side balancing that spreads individual requests.

A load balancer must not be a single point of failure itself. Common approaches: an active-passive pair sharing a floating IP address, a fleet behind anycast routing, or several load balancer IPs published in DNS. Managed cloud load balancers handle this for you.

## Load balancing algorithms

| Algorithm | How it picks | Good for | Watch out for |
|---|---|---|---|
| Round robin | Next server in order | Identical servers, similar request costs | Ignores current load |
| Weighted round robin | Round robin, bigger weight gets more turns | Mixed instance sizes, canary at 5% | Static weights drift from reality |
| Least connections | Fewest in-flight requests | Variable request durations, long-lived connections | Needs accurate counts, new servers get flooded |
| Least response time | Lowest recent latency (often combined with connections) | Heterogeneous backends | Feedback loops if latency is noisy |
| Power of two choices | Sample two at random, pick the less loaded | Large fleets, many independent balancers | Slightly worse than global least connections, but far cheaper |
| IP hash | Hash of client IP | Crude affinity without cookies | Users behind one NAT all land on one server |
| Consistent hashing | Hash of a key onto a ring of servers | Routing the same key to the same cache or shard | Hot keys still hot, needs virtual nodes for balance |

**Consistent hashing** deserves a note. With plain `hash(key) % N`, changing N from 10 to 11 remaps about 90% of keys, wiping out every server's local cache. Consistent hashing places servers and keys on a ring; adding a server moves only about 1/N of keys. Use it when servers hold per-key state, such as a cache tier or sharded WebSocket gateways. Details in [sharding and consistent hashing](08-sharding-and-consistent-hashing.md).

**Slow start:** when a new server joins, least connections sends it a flood because it has zero connections, while its caches and JIT compiler are still cold. Many balancers ramp traffic to new servers over a configurable period.

### Python sketches

These run as-is. They show the selection logic only; a real balancer also tracks health and timeouts.

```python
import itertools
import random
import threading
from collections import Counter


class RoundRobin:
    def __init__(self, servers: list[str]) -> None:
        self._cycle = itertools.cycle(servers)
        self._lock = threading.Lock()

    def pick(self) -> str:
        with self._lock:
            return next(self._cycle)


class SmoothWeightedRoundRobin:
    """Interleaves picks in proportion to weight instead of sending bursts."""

    def __init__(self, weights: dict[str, int]) -> None:
        self._weights = weights
        self._current = {s: 0 for s in weights}
        self._total = sum(weights.values())

    def pick(self) -> str:
        for s, w in self._weights.items():
            self._current[s] += w
        best = max(self._current, key=self._current.get)
        self._current[best] -= self._total
        return best


class LeastConnections:
    def __init__(self, servers: list[str]) -> None:
        self._active = {s: 0 for s in servers}
        self._lock = threading.Lock()

    def acquire(self) -> str:
        with self._lock:
            server = min(self._active, key=self._active.get)
            self._active[server] += 1
            return server

    def release(self, server: str) -> None:
        with self._lock:
            self._active[server] -= 1


def power_of_two_choices(active: dict[str, int]) -> str:
    """Sample two servers at random and take the less loaded one."""
    a, b = random.sample(list(active), 2)
    return a if active[a] <= active[b] else b


if __name__ == "__main__":
    rr = RoundRobin(["a", "b", "c"])
    print([rr.pick() for _ in range(6)])           # a b c a b c

    wrr = SmoothWeightedRoundRobin({"big": 5, "small1": 1, "small2": 1})
    print([wrr.pick() for _ in range(7)])          # big 5 times, spread out

    lc = LeastConnections(["a", "b", "c"])
    first, second = lc.acquire(), lc.acquire()     # a, then b
    lc.release(first)                              # a finishes quickly
    print(lc.acquire())                            # a again: fewest active
    print(Counter(power_of_two_choices({"a": 9, "b": 1, "c": 2}) for _ in range(1000)))
```

The last line shows power of two choices never picking the busiest server `a`: any pair containing `a` also contains a less loaded server.

## Health checks

A load balancer must stop routing to broken instances quickly, and must not remove healthy ones by mistake.

- **Active checks:** the balancer calls an endpoint such as `GET /healthz` every few seconds. An instance is marked unhealthy after, say, 3 consecutive failures, and healthy again after 2 successes. Thresholds prevent flapping.
- **Passive checks (outlier detection):** the balancer watches real traffic and ejects an instance that returns many errors or timeouts in a row, then retries it later.
- **Liveness vs readiness:** liveness asks "is the process alive or should it be restarted?"; readiness asks "should it receive traffic right now?". A server warming its cache is alive but not ready.
- **Shallow vs deep checks:** a deep check that also queries the database sounds thorough, but if the database blips, every instance fails its check at once and the balancer has nothing to route to. Keep readiness checks focused on the instance itself, and handle dependency failures with timeouts and circuit breakers. Some balancers fail open (route to all instances) when every instance looks unhealthy, for exactly this reason.

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> Healthy: readiness passes
    Healthy --> Unhealthy: N consecutive check failures
    Unhealthy --> Healthy: M consecutive successes
    Healthy --> Draining: deploy or scale-in
    Draining --> Removed: in-flight requests done or timeout
    Removed --> [*]
```

**Connection draining** (deregistration delay): when removing an instance, stop sending it new requests but let in-flight ones finish, for up to a configured timeout. Without it, every deploy produces a burst of errors.

## Sticky sessions

**Session affinity** (sticky sessions) sends all requests from one client to the same backend, usually via a cookie the balancer sets, or by hashing the client IP.

Use it when a server genuinely holds per-client state that is expensive to move, such as a WebSocket connection or an in-memory game session.

Avoid it as a substitute for stateless design:

- Load becomes uneven when some users are heavier than others.
- When the server dies, those users lose their session.
- Adding servers does not help existing users, because they stay pinned to old servers.
- IP-based stickiness lumps everyone behind a corporate NAT onto one server.

The better fix is almost always to move session state into a shared store.

## Autoscaling

Autoscaling adds or removes instances automatically based on a signal.

- **Target tracking:** keep a metric near a target, for example average CPU at 60% or 500 requests per second per instance. The most common and easiest policy.
- **Step scaling:** add 2 instances when CPU is above 70%, add 5 when above 85%.
- **Scheduled:** scale up before a known daily peak or event.
- **Predictive:** forecast from historical patterns and scale ahead of demand.
- **Queue-based:** for workers, scale on queue depth or the age of the oldest message, not CPU.

Practical rules:

- Scale out fast and scale in slowly. Removing capacity too eagerly causes oscillation.
- Account for warm-up. If a new instance takes 3 minutes to boot and warm caches, autoscaling cannot save you from a spike that peaks in 30 seconds. Keep headroom or use scheduled scaling for known events.
- Set a minimum that survives losing one availability zone, and a maximum that protects your budget and your database.
- Make sure downstream dependencies can take the extra load. Scaling the API tier from 10 to 100 instances also multiplies database connections; use connection pooling.

## Trade-offs

| Decision | Choose this | When |
|---|---|---|
| Vertical vs horizontal | Vertical | Stateful component, moderate load, want simplicity |
| | Horizontal | Stateless tier, need fault tolerance or very high load |
| L4 vs L7 | L4 | Raw TCP/UDP, extreme throughput, TLS passthrough |
| | L7 | HTTP routing, per-request balancing for HTTP/2 and gRPC |
| Algorithm | Round robin | Uniform servers and requests |
| | Least connections or two choices | Variable request durations |
| | Consistent hashing | Servers hold per-key cached state |
| Session handling | Shared session store | Default |
| | Sticky sessions | Connection-bound state like WebSockets |

## Common mistakes

- Putting a single load balancer in front of a redundant fleet and calling it highly available.
- Using an L4 balancer for gRPC and wondering why one backend is at 100% CPU.
- Health checks that depend on shared downstream services, turning a database blip into a full outage.
- No connection draining, so every deploy drops requests.
- Sticky sessions hiding the fact that the service is stateful.
- Autoscaling on CPU for I/O-bound services, where CPU stays low while latency explodes. Scale on request rate, latency or queue depth instead.
- Forgetting that more app instances mean more database connections.

## Interview angle

Mention the load balancer early, then add detail when asked: "Stateless API servers behind an L7 load balancer across three availability zones, least-connections routing, health checks on a readiness endpoint, and autoscaling on request rate."

Likely follow-ups:

- **"What happens when a server dies mid-request?"** Health checks or outlier detection remove it within seconds. In-flight requests fail; idempotent requests can be retried by the balancer or client, non-idempotent ones need idempotency keys.
- **"How is the load balancer not a single point of failure?"** Run several: an active-passive pair with a floating IP, an anycast fleet, or multiple IPs in DNS. Managed cloud balancers are already redundant.
- **"L4 or L7?"** L7 when you need path routing, TLS termination or per-request balancing; L4 for raw speed or non-HTTP protocols. Large systems use both in layers.
- **"How do you handle a traffic spike?"** Autoscaling for gradual growth, headroom or scheduled scaling for predictable events, and rate limiting plus load shedding for sudden spikes. See [rate limiter](../03-case-studies/02-rate-limiter.md).
- **"When would you use consistent hashing for load balancing?"** When backends cache data per key and you want the same key to keep hitting the same server even as servers are added or removed.

## Related notes

- [Networking, APIs and protocols](03-networking-apis-and-protocols.md)
- [Caching and CDNs](05-caching-and-cdns.md)
- [Replication](07-replication.md)
- [Sharding and consistent hashing](08-sharding-and-consistent-hashing.md)
- [Reliability patterns](11-reliability-patterns.md)
- [Distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md)
