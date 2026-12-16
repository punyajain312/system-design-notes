# Reliability patterns

> Remote calls fail, hang and slow down, and they do it at the worst time. A handful of patterns (timeouts, retries with backoff, idempotency keys, circuit breakers, bulkheads, rate limits and load shedding) keep one struggling component from taking the whole system down with it.

## Why it matters

In a system of many services, something is always partly broken: a slow disk, a garbage collection pause, a deploy in progress, a dependency at its limit. The danger is rarely the first failure. It is the **cascade**: callers wait on a slow service, their threads fill up, they become slow, and their callers fill up in turn. Retries pile more load onto the service that is already struggling.

The patterns below each break one link in that chain. Most of them sit in the client side of a call, so a typical outgoing request passes through several of them:

```mermaid
flowchart LR
    A["Incoming request"] --> RL["Rate limiter"]
    RL --> LS["Load shedder"]
    LS --> H["Handler"]
    H --> BH["Bulkhead: pool for dependency X"]
    BH --> CB["Circuit breaker for X"]
    CB --> RT["Retry with backoff and jitter"]
    RT --> TO["Timeout per attempt"]
    TO --> X["Dependency X"]
    CB -.->|"open: fail fast"| FB["Fallback: cache or default"]
```

## Timeouts

Every network call needs a timeout. Without one, a hung dependency holds your thread, connection or memory forever. Many client libraries default to no timeout at all.

- **Set separate connect and read timeouts.** Connecting should take milliseconds in a datacenter. A read timeout depends on the work.
- **Base the value on the dependency's latency distribution**, typically a bit above its p99 (the latency that 99% of requests beat). If p99 is 80 ms, a 250 ms timeout catches hangs without cutting off normal slow requests.
- **Propagate deadlines.** If the user's request has 2 seconds total and 1.5 have gone, the next call gets at most 0.5 seconds. gRPC carries deadlines across services for this reason. Work for a caller who has already given up is pure waste.
- **Outer timeouts must exceed inner ones.** If the load balancer gives up at 5 s while the service waits 10 s on the database, the service keeps working on requests nobody will receive.

## Retries with exponential backoff and jitter

Many failures are transient: a dropped connection, a leader election, a brief overload. Retrying turns those into successes. Done carelessly, retries turn a small overload into a large one.

Rules:

1. **Retry only what is safe and likely to help.** Timeouts, connection resets, 502/503/504 and 429 are candidates. A 400 or 403 will fail again. Non-idempotent operations (charge a card) need an idempotency key before retrying (next section).
2. **Back off exponentially:** wait 100 ms, then 200, 400, 800, up to a cap.
3. **Add jitter** (randomness). If 1,000 clients fail at the same moment and all wait exactly 200 ms, they all retry at the same moment, a **thundering herd**. **Full jitter** waits a random time between 0 and the exponential value, which spreads retries out.
4. **Cap the attempts and use a retry budget**, for example "retries may add at most 10% to request volume". When the budget is spent, stop retrying.
5. **Retry at one layer only.** If three layers each make 3 attempts, one user request can become 3 x 3 x 3 = 27 calls at the bottom.

```python
import random
import time


class TransientError(Exception):
    pass


def call_with_retries(fn, max_attempts: int = 5, base: float = 0.1, cap: float = 5.0):
    for attempt in range(max_attempts):
        try:
            return fn()
        except TransientError:
            if attempt == max_attempts - 1:
                raise
            delay = random.uniform(0, min(cap, base * 2 ** attempt))  # full jitter
            time.sleep(delay)


calls = {"n": 0}

def flaky() -> str:
    calls["n"] += 1
    if calls["n"] < 3:
        raise TransientError("connection reset")
    return "ok"

print(call_with_retries(flaky, base=0.01), "after", calls["n"], "attempts")
```

If the server sends a `Retry-After` header with a 429 or 503, respect it instead of your own schedule.

## Idempotency keys

An operation is **idempotent** if doing it twice has the same effect as doing it once. `GET`, `PUT` and `DELETE` are meant to be idempotent. `POST /payments` is not: a retried request after a lost response could charge the customer twice.

An **idempotency key** fixes this. The client generates a unique ID (a UUID) per logical operation and sends it in a header such as `Idempotency-Key`. The server stores the key with the result. If the same key arrives again, the server returns the stored result instead of doing the work again.

The sketch below shows the logic in memory. It runs as written. In production the store is a database table with a unique constraint on the key (written in the same transaction as the payment when possible) or Redis with `SET NX` and a TTL.

```python
import hashlib
import json
import threading

_store: dict = {}
_lock = threading.Lock()


def create_payment(idem_key: str, body: dict):
    fingerprint = hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()
    with _lock:  # the check-and-insert must be atomic
        row = _store.get(idem_key)
        if row is None:
            _store[idem_key] = {"fingerprint": fingerprint, "status": "in_progress"}
        elif row["fingerprint"] != fingerprint:
            return 422, {"error": "idempotency key reused with a different body"}
        elif row["status"] == "in_progress":
            return 409, {"error": "original request still in progress, retry later"}
        else:
            return row["response"]  # replay the stored result

    try:  # the real work (charging the card) happens here
        response = (201, {"payment_id": f"pay_{len(_store)}", "amount": body["amount"]})
    except Exception:
        with _lock:
            del _store[idem_key]  # let the client retry a failed attempt
        raise
    with _lock:
        _store[idem_key].update(status="done", response=response)
    return response


print(create_payment("k-123", {"amount": 500}))  # (201, {...}) does the work
print(create_payment("k-123", {"amount": 500}))  # same result, no second charge
print(create_payment("k-123", {"amount": 900}))  # 422, key misuse
```

Details that matter:

- **Fingerprint the request** so a reused key with a different body is rejected instead of silently returning an unrelated result.
- **Handle the in-progress case.** A retry can arrive while the first attempt is still running.
- **Expire keys** after a window longer than any client retries (24 hours is common).
- **Pass the key downstream.** If your service calls a payment provider, forward an idempotency key there too.

## Circuit breakers

When a dependency is failing, continuing to call it wastes your threads on timeouts and adds load to something that needs to recover. A **circuit breaker** watches calls to one dependency and, once failures pass a threshold, fails fast without calling it at all.

```mermaid
stateDiagram-v2
    state "Closed: calls pass through" as Closed
    state "Open: fail fast" as Open
    state "Half-open: trial calls" as HalfOpen
    [*] --> Closed
    Closed --> Open : failures reach threshold
    Open --> HalfOpen : reset timeout elapsed
    HalfOpen --> Closed : trial call succeeds
    HalfOpen --> Open : trial call fails
```

- **Closed:** normal. Count failures.
- **Open:** reject immediately (and use a fallback). After a reset timeout, move to half-open.
- **Half-open:** let a few trial calls through. Success closes the circuit. Failure opens it again.

```python
import time


class CircuitOpenError(Exception):
    pass


class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, reset_timeout: float = 30.0,
                 clock=time.monotonic) -> None:
        self.failure_threshold = failure_threshold
        self.reset_timeout = reset_timeout
        self.clock = clock
        self.state = "closed"
        self.failures = 0
        self.opened_at = 0.0

    def call(self, fn, *args, **kwargs):
        if self.state == "open":
            if self.clock() - self.opened_at < self.reset_timeout:
                raise CircuitOpenError("dependency marked down, failing fast")
            self.state = "half_open"
        try:
            result = fn(*args, **kwargs)
        except Exception:
            self.failures += 1
            if self.state == "half_open" or self.failures >= self.failure_threshold:
                self.state, self.opened_at = "open", self.clock()
            raise
        self.state, self.failures = "closed", 0
        return result


now = [0.0]
breaker = CircuitBreaker(failure_threshold=3, reset_timeout=10, clock=lambda: now[0])

def broken():
    raise ConnectionError("down")

for _ in range(4):
    try:
        breaker.call(broken)
    except (ConnectionError, CircuitOpenError) as e:
        print(breaker.state, type(e).__name__)
now[0] = 11.0  # reset timeout has passed
print(breaker.call(lambda: "recovered"), breaker.state)
```

This version counts consecutive failures and is single-threaded. Production libraries (resilience4j in Java, or Envoy's outlier detection at the proxy layer) use a failure *rate* over a sliding window with a minimum number of calls, count slow calls as failures, and allow only a limited number of concurrent trial calls in half-open.

## Bulkheads

A ship's bulkheads stop one flooded compartment from sinking the ship. In software, a **bulkhead** gives each dependency or workload its own limited pool of resources (threads, connections, concurrency slots), so exhausting one does not starve the rest.

Example: a service calls a fast user service and a slow recommendations service from one shared pool of 200 threads. When recommendations slows down, all 200 threads end up waiting on it and user lookups fail too. With separate pools (say 150 and 50) the slowdown is contained to the recommendations feature.

Bulkheads also apply at larger scales: separate clusters for internal batch jobs versus customer traffic, or per-tenant concurrency limits so one noisy customer cannot consume everything.

## Rate limiting

A **rate limiter** caps how many requests a client (user, API key, IP) can make in a period. It protects capacity, enforces fairness and pricing tiers, and blunts abuse. Rejected requests get `429 Too Many Requests`, ideally with a `Retry-After` header.

| Algorithm | How it works | Bursts | Memory per client | Notes |
| --- | --- | --- | --- | --- |
| Token bucket | Bucket refills at rate r up to capacity b, each request takes a token | Allows bursts up to b | Two numbers | Most common, used by many API gateways |
| Leaky bucket | Requests join a queue that drains at a fixed rate | Smooths bursts into a steady flow | Queue or counter | Good when the downstream needs a constant rate |
| Fixed window counter | Count requests per clock window, such as per minute | Up to 2x the limit at a window boundary | One counter | Simplest, one `INCR` with expiry in Redis |
| Sliding window log | Store a timestamp per request, count those in the last window | Exact | One entry per request | Accurate but memory-heavy |
| Sliding window counter | Weighted blend of current and previous window counts | Close to exact | Two counters | Good accuracy at low cost |

A token bucket in Python:

```python
import time


class TokenBucket:
    def __init__(self, rate: float, capacity: float, clock=time.monotonic) -> None:
        self.rate, self.capacity, self.clock = rate, capacity, clock
        self.tokens = capacity
        self.last = clock()

    def allow(self, cost: float = 1.0) -> bool:
        now = self.clock()
        self.tokens = min(self.capacity, self.tokens + (now - self.last) * self.rate)
        self.last = now
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        return False


t = [0.0]
bucket = TokenBucket(rate=5, capacity=10, clock=lambda: t[0])
print(sum(bucket.allow() for _ in range(15)))  # 10: the burst capacity
t[0] = 1.0
print(sum(bucket.allow() for _ in range(15)))  # 5: one second of refill
```

Across many servers, the counters live in a shared store such as Redis, updated atomically with a Lua script, or each server enforces a share of the limit locally. The [rate limiter case study](../03-case-studies/02-rate-limiter.md) covers the distributed design.

## Graceful degradation

When a dependency is down, return something useful rather than an error page:

- Serve **stale data from cache** (an hour-old product price is better than none for browsing, though not for checkout).
- **Hide optional features:** no recommendations, no "people also bought", while the core page works.
- Fall back to a **simpler algorithm:** popular items instead of personalised ranking.
- Use **kill switches** (feature flags) to turn off expensive features during an incident.

Decide ahead of time which features are critical and which are optional, and test the degraded mode. A fallback path that is never exercised tends to be broken when you need it.

## Load shedding

**Load shedding** means deliberately rejecting some work when you are over capacity, so the work you accept still finishes in time. Past saturation, latency rises for everyone, clients time out and retry, and **goodput** (useful completed work) collapses even though the servers are busy.

- **Reject early and cheaply,** before parsing or hitting the database, with a 503.
- **Limit concurrency, not just rate.** Cap in-flight requests. By Little's law (in-flight = arrival rate x latency), rising latency at the same rate means more in flight, which is the signal of overload. Adaptive concurrency limiters adjust the cap from observed latency.
- **Drop requests that waited too long.** If a request sat in a queue longer than the client's timeout, the client has gone. Skip it.
- **Prioritise:** shed analytics, prefetches and batch traffic before checkout and login.

## Health checks

Load balancers and orchestrators need to know which instances should get traffic. Two different questions:

- **Liveness:** is the process stuck beyond repair? If it fails, restart it. Keep it shallow (the process can respond at all). Never check dependencies here, or a database blip restarts your entire fleet.
- **Readiness:** can this instance serve traffic right now? If it fails, stop routing to it, but do not restart it. It can check warm-up state, local resources and critical dependencies.

Kubernetes has both as separate probes, plus a startup probe for slow-booting apps. Health check failures should require a few consecutive misses, so one slow response does not flap an instance in and out.

## Trade-offs

| Pattern | Protects against | Cost or risk |
| --- | --- | --- |
| Timeout | Hung dependencies | Too short cuts off legitimate slow requests |
| Retry with jitter | Transient failures | Extra load, duplicates without idempotency |
| Idempotency key | Duplicate side effects | Storage, careful in-progress handling |
| Circuit breaker | Wasting resources on a dead dependency | Tuning thresholds, needs a fallback |
| Bulkhead | One dependency exhausting shared resources | Idle capacity in each pool |
| Rate limiter | Abuse and unfair usage | Legitimate bursts get 429s |
| Load shedding | Overload collapse | Some users get errors by design |

## Common mistakes

- Calling remote services with no timeout, or with the library default of "forever".
- Retrying at every layer, multiplying load during an outage.
- Retrying without jitter, so all clients retry in lockstep.
- Retrying non-idempotent writes without an idempotency key.
- Putting dependency checks in liveness probes.
- Building fallbacks that are never tested.
- Rate limiting per server instance when the limit is meant to be global, so the real limit scales with instance count.

## Interview angle

When you draw a call between two services, say what happens when it fails: "the call has a 300 ms timeout, retries twice with jittered backoff, sits behind a circuit breaker, and the page falls back to cached recommendations". That one sentence shows you think about failure by default.

Likely follow-ups:

- **Why jitter?** Without it, clients that failed together retry together and re-create the spike.
- **How do you make a payment API safe to retry?** Client-generated idempotency key, stored atomically with the result, replayed on duplicates.
- **Circuit breaker versus retry?** Retries handle brief, random failures. A breaker handles sustained failure by stopping calls. Use both, with the breaker outside the retries.
- **Token bucket versus fixed window?** Token bucket allows controlled bursts and has no boundary spike. Fixed window is simpler but can allow double the limit across a boundary.
- **Liveness versus readiness?** Liveness restarts a broken process. Readiness removes a temporarily unable instance from the load balancer.

## Related notes

- [Load balancing and scaling](04-load-balancing-and-scaling.md)
- [Queues, streams and async processing](10-queues-streams-and-async-processing.md)
- [Observability](12-observability.md)
- [Rate limiter case study](../03-case-studies/02-rate-limiter.md)
- [Payment system case study](../03-case-studies/06-payment-system.md)
- [Distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md)

## Further reading

- Release It!, Michael T. Nygard
- Site Reliability Engineering, Beyer, Jones, Petoff and Murphy (chapters on handling overload and cascading failures)
- Exponential Backoff and Jitter, AWS Architecture Blog, Marc Brooker
