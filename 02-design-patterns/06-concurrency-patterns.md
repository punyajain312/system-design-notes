# Concurrency patterns

> Concurrency is about structuring a program to make progress on many things at once; parallelism is actually running them at the same instant. This note covers Python's three tools (threads, processes, asyncio), the patterns built on them, and the bugs that come with shared state.

## Why it matters

A web service spends most of its time waiting: on the database, on other services, on the disk. Running requests one at a time would leave the CPU idle. Concurrency lets a process overlap those waits. Get it wrong, though, and you get the worst kind of bug: a race condition that passes every test and corrupts one balance in ten thousand under production load.

The same ideas apply at every scale. A Python `threading.Lock`, a `SELECT ... FOR UPDATE` in Postgres and a distributed lock in etcd all solve the same problem with different failure modes. Interviewers use concurrency questions to check that you understand both the single-machine version and the distributed one.

## Threads, processes and async in Python

### The three models

- **Threads** share one process's memory. Switching between them is done by the operating system, at almost any moment.
- **Processes** have separate memory. They communicate by sending data (pickled) through pipes or queues. Starting one costs far more than starting a thread.
- **Async (asyncio)** runs many tasks on one thread with an event loop. A task gives up control only at an `await`, so switches happen at points you can see in the code.

### The GIL, stated correctly

CPython, the standard interpreter, has a global interpreter lock (GIL): within one interpreter, only one thread executes Python bytecode at a time. Two consequences follow:

1. Threads **do** speed up I/O-bound work. The GIL is released while a thread waits on a socket, a file or `time.sleep`, and many C extensions (compression, hashing, NumPy operations) release it during heavy computation.
2. Threads **do not** speed up CPU-bound pure Python code. Four threads computing in Python share one core's worth of bytecode execution. Use processes for that.

The GIL does **not** make your code thread-safe. It protects the interpreter's internals, not your invariants. `counter += 1` is a read, an add and a write, and a thread switch can land between them.

Recent versions change the picture, optionally. Python 3.13 introduced an experimental free-threaded build of CPython (often installed as `python3.13t`) with the GIL disabled, and Python 3.14 moved that build to officially supported status. It is still a separate, opt-in build rather than the default, single-threaded code runs somewhat slower on it, and C extensions must declare support (otherwise the GIL can be re-enabled when they are imported). Treat it as promising for CPU-bound threaded code, and check your dependencies before relying on it.

### Choosing

| Workload | Best tool | Why |
|---|---|---|
| Many network calls, modern async libraries available | asyncio | Thousands of concurrent waits on one thread, cheap tasks |
| Network or disk I/O with blocking libraries | Thread pool | Blocking calls release the GIL; no rewrite needed |
| CPU-heavy pure Python (parsing, image work in Python) | Process pool | Real parallelism across cores |
| CPU-heavy work inside NumPy or similar | Threads can be enough | The library releases the GIL in its C code |
| Isolation from crashes or memory leaks | Processes | A crash kills one worker, not the service |

```mermaid
flowchart TD
    Q["What does the work wait on?"] --> IO["Mostly I/O (network, disk)"]
    Q --> CPU["Mostly CPU"]
    IO --> LIB["Do your libraries support async?"]
    LIB -->|"yes"| A["asyncio with bounded concurrency"]
    LIB -->|"no"| T["ThreadPoolExecutor"]
    CPU --> C["Is the hot loop in C (NumPy, zlib)?"]
    C -->|"yes"| T
    C -->|"no"| P["ProcessPoolExecutor"]
```

## Producer-consumer with queue.Queue

A producer puts work items on a queue and consumers take them off. The queue decouples the two rates. `queue.Queue` is thread-safe, and a **bounded** queue gives you backpressure: when consumers fall behind, `put` blocks instead of letting memory grow without limit. This is the same shape as a message broker between services; see [queues and streams](../01-fundamentals/10-queues-streams-and-async-processing.md).

```python
import queue
import threading

work: queue.Queue = queue.Queue(maxsize=5)  # Bounded: producer blocks when full.
STOP = object()


def producer(n: int, consumers: int) -> None:
    for i in range(n):
        work.put(i)
    for _ in range(consumers):
        work.put(STOP)  # One sentinel per consumer so each one exits.


def consumer(name: str, results: list) -> None:
    while True:
        item = work.get()
        if item is STOP:
            return
        results.append((name, item * item))  # list.append is safe to call from threads.


results: list = []
workers = [threading.Thread(target=consumer, args=(f"c{i}", results)) for i in range(3)]
for w in workers:
    w.start()
producer(20, consumers=len(workers))
for w in workers:
    w.join()
print(len(results), "items processed")  # Which consumer got which item varies per run.
```

## Thread pools and concurrent.futures

Creating a thread per task is wasteful and unbounded. `concurrent.futures` gives you a fixed pool of workers and a `Future` for each submitted task, with the same API for threads and processes.

```python
import time
from concurrent.futures import ThreadPoolExecutor, as_completed


def fetch(url: str) -> str:
    time.sleep(0.2)  # Stands in for a blocking HTTP call; the GIL is released while waiting.
    if url.endswith("/7"):
        raise ConnectionError(f"{url} unreachable")
    return f"{url}: 200"


urls = [f"https://api.example.com/items/{i}" for i in range(10)]
start = time.perf_counter()
with ThreadPoolExecutor(max_workers=10) as pool:
    futures = {pool.submit(fetch, u): u for u in urls}
    ok = failed = 0
    for fut in as_completed(futures, timeout=5):
        try:
            fut.result()
            ok += 1
        except ConnectionError:
            failed += 1
print(f"{ok} ok, {failed} failed in {time.perf_counter() - start:.1f}s (sequential would be about 2s)")
```

For CPU-bound work, swap in `ProcessPoolExecutor`. Child processes may re-import your module, so the entry point must be guarded.

```python
from concurrent.futures import ProcessPoolExecutor


def count_primes(limit: int) -> int:
    return sum(all(n % d for d in range(2, int(n ** 0.5) + 1)) for n in range(2, limit))


if __name__ == "__main__":
    with ProcessPoolExecutor() as pool:  # Defaults to one worker per CPU core.
        print(list(pool.map(count_primes, [20_000, 30_000, 40_000])))
```

Arguments and results are pickled between processes, so send small inputs and return small outputs. Sending a 1 GB dataframe to each worker can cost more than the work itself.

## asyncio: gather and bounded concurrency

`asyncio.gather` runs many coroutines concurrently and collects their results. Without a limit, though, gathering 10,000 requests opens 10,000 connections at once, which gets you rate-limited or exhausts sockets. An `asyncio.Semaphore` caps how many run at the same time.

```python
import asyncio
import time

in_flight = peak = 0


async def fetch(i: int, sem: asyncio.Semaphore) -> int:
    global in_flight, peak
    async with sem:  # At most N tasks get past this line at once.
        in_flight += 1
        peak = max(peak, in_flight)
        try:
            await asyncio.sleep(0.1)  # Stands in for an async HTTP call.
            if i == 7:
                raise ConnectionError(f"item {i} failed")
            return i
        finally:
            in_flight -= 1


async def main() -> None:
    sem = asyncio.Semaphore(5)
    start = time.perf_counter()
    results = await asyncio.gather(*(fetch(i, sem) for i in range(20)), return_exceptions=True)
    errors = [r for r in results if isinstance(r, Exception)]
    print(f"{len(results) - len(errors)} ok, {len(errors)} failed, peak concurrency {peak}, "
          f"{time.perf_counter() - start:.1f}s")

    try:
        async with asyncio.timeout(0.05):  # Python 3.11+. Older: asyncio.wait_for.
            await asyncio.sleep(1)
    except TimeoutError:
        print("slow call cancelled by timeout")


asyncio.run(main())
```

Rules that keep async code healthy:

- Never call blocking functions (`time.sleep`, `requests.get`, a synchronous database driver) inside a coroutine. They freeze the whole event loop. Wrap unavoidable ones with `await asyncio.to_thread(func, ...)`.
- Without `return_exceptions=True`, the first exception propagates out of `gather` while the other tasks keep running. Python 3.11's `asyncio.TaskGroup` cancels the siblings when one fails, which is usually what you want.
- Always put a timeout on network awaits.

## Locks and race conditions

A race condition is a bug whose outcome depends on the timing of concurrent operations. The most common shape is **check-then-act**: you check a condition, something else changes it, then you act on the stale result.

```python
import threading
import time


class Wallet:
    def __init__(self, balance: int) -> None:
        self.balance = balance
        self.lock = threading.Lock()

    def withdraw_unsafe(self, amount: int) -> bool:
        if self.balance >= amount:  # Check...
            time.sleep(0.01)        # ...a DB call or plain bad luck lets another thread in...
            self.balance -= amount  # ...act on a stale check.
            return True
        return False

    def withdraw_safe(self, amount: int) -> bool:
        with self.lock:  # Check and act become one atomic step.
            if self.balance >= amount:
                time.sleep(0.01)
                self.balance -= amount
                return True
            return False


def race(method_name: str) -> None:
    w = Wallet(100)
    results: list[bool] = []
    threads = [threading.Thread(target=lambda: results.append(getattr(w, method_name)(100)))
               for _ in range(2)]
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    print(f"{method_name}: withdrawals={results}, balance={w.balance}")


race("withdraw_unsafe")  # Both succeed, balance -100.
race("withdraw_safe")    # One succeeds, balance 0.
```

Guidelines: keep critical sections short, never do slow I/O while holding a lock if you can avoid it (the sleep above is there to make the race visible), prefer `with lock:` over manual acquire and release, and prefer designs that avoid shared mutable state altogether (queues, immutable data, one owner per piece of state). `threading.RLock` allows the same thread to re-acquire; `threading.Condition` and `threading.Event` coordinate waiting.

## Optimistic vs pessimistic concurrency

The same race happens between two app servers sharing a database row, and a Python lock cannot help across machines. Two classic answers:

- **Pessimistic:** lock the row before reading it, so others wait. In Postgres or MySQL: `SELECT stock FROM products WHERE id = 1 FOR UPDATE;` inside a transaction, then update and commit. Simple and safe under heavy contention, but holds locks across round trips and can deadlock.
- **Optimistic:** read without locking, then make the write conditional on nothing having changed, usually with a version column. If the update touches zero rows, someone else won; re-read and retry. No locks held while the user or the app thinks, best when conflicts are rare.

```mermaid
sequenceDiagram
    participant A as App server A
    participant DB as Database
    participant B as App server B
    A->>DB: SELECT stock, version (10, v1)
    B->>DB: SELECT stock, version (10, v1)
    A->>DB: UPDATE stock=7, version=2 WHERE version=1
    DB-->>A: 1 row updated
    B->>DB: UPDATE stock=6, version=2 WHERE version=1
    DB-->>B: 0 rows updated, conflict
    B->>DB: re-read (7, v2) and retry
```

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE products (id INTEGER PRIMARY KEY, stock INTEGER NOT NULL, version INTEGER NOT NULL);
INSERT INTO products VALUES (1, 10, 1);
""")


def read(pid: int) -> tuple[int, int]:
    return db.execute("SELECT stock, version FROM products WHERE id = ?", (pid,)).fetchone()


def try_reserve(pid: int, qty: int, stock: int, version: int) -> bool:
    if stock < qty:
        raise ValueError("out of stock")
    with db:
        cur = db.execute(
            "UPDATE products SET stock = ?, version = version + 1 WHERE id = ? AND version = ?",
            (stock - qty, pid, version),
        )
    return cur.rowcount == 1  # 0 means someone else changed the row first.


def reserve_with_retry(pid: int, qty: int, attempts: int = 3) -> bool:
    for _ in range(attempts):
        if try_reserve(pid, qty, *read(pid)):
            return True
    return False


a_view, b_view = read(1), read(1)  # Both servers read (10, version 1).
print("A:", try_reserve(1, 3, *a_view))  # True
print("B:", try_reserve(1, 4, *b_view))  # False: stale version
print("B retry:", reserve_with_retry(1, 4), "final:", read(1))  # True, (3, 3)
```

For a simple counter you can skip both and let the database do the arithmetic atomically: `UPDATE products SET stock = stock - 4 WHERE id = 1 AND stock >= 4`. HTTP has the same idea built in: `ETag` with `If-Match` is optimistic concurrency for APIs.

## Actor model, briefly

An actor is an object that owns its state privately and communicates only by messages placed in its mailbox. It processes one message at a time, so its state needs no locks. Actors can create other actors and send messages across machines. Erlang and Elixir are built on this model, and Akka (JVM) and Orleans (.NET) bring it to other platforms. In Python you can approximate an actor with an `asyncio.Queue` per object and a task that loops over it. The cost: request-reply becomes asynchronous message passing, mailboxes can grow without bound, and debugging means tracing messages rather than call stacks.

## Deadlock and how to avoid it

A deadlock is two or more workers each holding a resource and waiting for one the other holds, forever. It requires four conditions at once (the Coffman conditions): mutual exclusion, hold and wait, no preemption, and circular wait. Break any one and deadlock is impossible.

The classic case is two transfers in opposite directions: thread 1 locks account A then waits for B, while thread 2 locks B then waits for A. The standard fix breaks circular wait by **always acquiring locks in a global order**.

```python
import threading


class Account:
    def __init__(self, acc_id: int, balance: int) -> None:
        self.id, self.balance, self.lock = acc_id, balance, threading.Lock()


def transfer(src: Account, dst: Account, amount: int) -> None:
    first, second = sorted((src, dst), key=lambda a: a.id)  # Same order for every caller.
    with first.lock, second.lock:
        if src.balance >= amount:
            src.balance -= amount
            dst.balance += amount


a, b = Account(1, 1000), Account(2, 1000)
threads = [threading.Thread(target=transfer, args=(a, b, 1)) for _ in range(500)]
threads += [threading.Thread(target=transfer, args=(b, a, 1)) for _ in range(500)]
for t in threads:
    t.start()
for t in threads:
    t.join()
print(a.balance, b.balance, "total", a.balance + b.balance)  # Total stays 2000, no hang.
```

Other tools: lock timeouts (`lock.acquire(timeout=1)`, then back off and retry), holding only one lock at a time, and coarser locks when contention is low. Databases detect deadlocks themselves and abort one transaction with an error; your code should catch that error and retry the transaction, and should touch rows in a consistent order (for example, by primary key) to make it rare.

## Trade-offs

| Approach | Strengths | Weaknesses |
|---|---|---|
| Threads | Easy with blocking libraries, shared memory | Races, GIL limits CPU-bound work in the default build |
| Processes | True parallelism, crash isolation | Startup and memory cost, pickling overhead |
| asyncio | Very high concurrency for I/O, explicit switch points | Needs async libraries end to end; one blocking call stalls everything |
| Pessimistic locking | Simple, correct under heavy contention | Waiting, lock holding across round trips, deadlocks |
| Optimistic concurrency | No locks held, scales when conflicts are rare | Retries and wasted work under contention |
| Actors | No shared state, natural distribution | Async messaging everywhere, unbounded mailboxes |

## Common mistakes

- Believing the GIL makes `+=`, check-then-act or dictionary read-modify-write sequences atomic.
- Using threads to speed up CPU-bound Python and seeing no gain, or using processes for I/O-bound work and paying for nothing.
- Calling a blocking library inside `async def`, which silently serializes the whole service.
- Unbounded fan-out: `gather` over every item, or a thread per request, with no semaphore or pool.
- Unbounded queues that hide a slow consumer until the process runs out of memory.
- Locking in different orders in different code paths.
- Read-modify-write on a database row without a lock, a version check or an atomic update.

## Interview angle

Concurrency shows up in two places: "what happens when two requests hit this at once?" in any system design, and direct Python questions about the GIL and asyncio. Answer the first by naming the race (lost update, double booking, oversell) and the fix at the right layer: an atomic conditional update, optimistic versioning, or a lock with fencing for distributed cases.

Likely follow-ups:

- **Why can two threads still corrupt data in Python if there is a GIL?** The GIL switches between bytecode instructions, and your logical operation spans many instructions.
- **How would you call 10,000 URLs quickly without getting blocked?** asyncio or a thread pool with a semaphore limiting concurrency, per-host limits, timeouts, and retries with backoff.
- **Optimistic or pessimistic for a ticket booking system?** Optimistic or an atomic conditional update for normal traffic; for a hot on-sale event with heavy contention, queue requests per event or use short pessimistic locks.
- **How do you detect and handle a database deadlock?** The database detects it and aborts one transaction; catch the error, retry with backoff, and order row access consistently.
- **What does the free-threaded build change?** CPU-bound threads can run in parallel, but you need thread-safe code and compatible extensions; it does not fix races.

## Related notes

- [Distributed system patterns](05-distributed-system-patterns.md)
- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Databases and indexes](../01-fundamentals/06-databases-and-indexes.md)
- [Consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md)
- [Rate limiter case study](../03-case-studies/02-rate-limiter.md)
