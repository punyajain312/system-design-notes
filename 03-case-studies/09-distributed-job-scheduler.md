# Distributed job scheduler

> A distributed job scheduler runs work at a given time ("send this reminder in 24 hours") or on a recurring schedule ("every day at 02:00 in Asia/Kolkata"), across a fleet of machines, without losing jobs and without two workers running the same job at once. The core tools are a durable job store, a way to find due jobs efficiently, leases with heartbeats, and handlers written to be safely re-run.

## Requirements

### Functional

- Submit one-off **delayed jobs** (run at time T) and **recurring jobs** defined by a cron expression and a time zone.
- A job has a type (which handler runs it), a payload, a priority, a timeout and a retry policy.
- Cancel, pause and resume jobs; trigger a run manually.
- Retries with exponential backoff, a maximum number of attempts, then a failed state for inspection.
- Run history per job: when it ran, on which worker, how long it took, and the outcome.

### Non-functional

- **No lost jobs**: once accepted, a job runs at least once.
- **On time**: start within a few seconds of the scheduled time (estimate target: p99 lag under 5 s).
- **At most one active run** per scheduled occurrence under normal operation, and handlers that tolerate the rare duplicate.
- **No single point of failure**, horizontally scalable to thousands of job starts per second.
- **Fair**: one tenant scheduling a million jobs cannot starve everyone else.

## Capacity estimate

All numbers are estimates.

| Quantity | Arithmetic | Result |
|---|---|---|
| Job runs per day | assumption | 100 million |
| Average start rate | 100M / 86,400 | ~1,200/s |
| Peak at the top of the hour | cron jobs cluster at :00, ~20x | ~25,000/s for a few seconds |
| Pending future jobs | delayed jobs scheduled days ahead | ~500 million rows |
| Job row size | payload + metadata | ~1 KB |
| Pending job storage | 500M x 1 KB | ~500 GB |
| Run history per day | 100M x ~500 B | ~50 GB |
| Run history, 30 days | 50 GB x 30 | ~1.5 TB |

The average rate is easy. The spike at round times (`0 * * * *`, midnight, the first of the month) is not, which is why scheduling jitter shows up in the design.

## API

```text
POST /v1/jobs
     {"idempotency_key": "reminder:order_123", "type": "send_reminder",
      "payload": {"order_id": "order_123"}, "run_at": "2026-12-17T10:00:00Z",
      "priority": "normal", "timeout_s": 60, "max_attempts": 5}
     201 {"job_id": "job_5a1"}

POST /v1/jobs     {"type": "daily_report", "cron": "0 2 * * *", "timezone": "Asia/Kolkata", ...}
DELETE /v1/jobs/{job_id}
POST /v1/jobs/{job_id}/pause | /resume | /trigger
GET  /v1/jobs/{job_id}/runs?cursor=...
```

Worker protocol (internal, gRPC or HTTP):

```text
lease(worker_id, types, max_jobs)          -> [{run_id, job_id, payload, lease_token, lease_expires_at}]
heartbeat(run_id, lease_token)             -> extends the lease, or "lost" if it was taken away
complete(run_id, lease_token, result)
fail(run_id, lease_token, error, retryable)
```

## Data model

**`jobs`** (the definition; sharded relational database or a distributed SQL store)

| Column | Notes |
|---|---|
| `job_id`, `tenant_id`, `type`, `payload` | |
| `schedule` | null for one-off jobs, else cron expression plus time zone |
| `next_run_at` | when the next occurrence is due, in UTC |
| `bucket` | `hash(job_id) % 1024`, the unit of partitioned polling |
| `priority`, `timeout_s`, `max_attempts`, `status` | `active`, `paused`, `done`, `cancelled` |

Index on (`bucket`, `next_run_at`) where `status = 'active'`.

**`job_runs`** (one row per occurrence attempt)

| Column | Notes |
|---|---|
| `run_id`, `job_id`, `scheduled_for`, `attempt` | unique on (`job_id`, `scheduled_for`, `attempt`) |
| `state` | see the state diagram below |
| `lease_owner`, `lease_token`, `lease_expires_at` | who holds it and until when |
| `started_at`, `finished_at`, `error` | history |

`lease_token` is a **fencing token**: a number that increases every time the run is leased, so a stale worker can be told apart from the current one.

## High-level design

```mermaid
flowchart LR
    CL["Clients and services"] --> API["Scheduler API"]
    API --> STORE[("Job store, sharded")]
    COORD["Coordinator: assigns buckets via leases"] --> S1["Dispatcher 1"]
    COORD --> S2["Dispatcher 2"]
    S1 -->|"poll due jobs in my buckets"| STORE
    S2 -->|"poll due jobs in my buckets"| STORE
    S1 --> RQ["Ready queues per priority"]
    S2 --> RQ
    RQ --> W1["Worker pool A"]
    RQ --> W2["Worker pool B"]
    W1 -->|"heartbeat, complete, fail"| API
    W2 -->|"heartbeat, complete, fail"| API
    REAPER["Lease reaper"] --> STORE
    STORE -.->|"metrics"| OBS["Dashboards and alerts"]
```

1. **API** writes the job with its `next_run_at`.
2. **Dispatchers** each own a set of buckets (assigned through leases from a coordinator such as etcd or ZooKeeper, or through a leases table). Every second or so, a dispatcher loads the jobs that are due in its buckets, creates a `job_runs` row for each occurrence, advances `next_run_at` for recurring jobs, and pushes the runs into ready queues.
3. **Workers** take runs from the queues, hold a lease while executing, heartbeat, and report the outcome.
4. **Reaper** finds runs whose lease expired (the worker died or hung) and puts them back in the queue as a new attempt.

## Deep dives

### 1. Finding due jobs: polling, delay queues, timing wheels

The scheduler's inner loop is "what is due now?" There are four common answers.

| Approach | How it works | Pros | Cons |
|---|---|---|---|
| Partitioned polling of the database | Each dispatcher queries its buckets: due and not yet claimed | Simple, durable, the database is the truth | Polling interval adds lag; query load grows with dispatchers |
| Sorted set delay queue (Redis) | Score = run time; move items with score <= now to a ready list atomically | Fast, simple | Memory-bound, durability depends on Redis persistence |
| Hierarchical timing wheel | In-memory ring of time slots; a job goes into the slot for its time | O(1) insert and expiry, handles millions of timers | In memory only; must be rebuilt from the store after a crash |
| Broker-native delayed delivery | Message queue holds the message until its delay passes | No scheduler code | Limits on maximum delay; hard to cancel or inspect |

A robust combination: the **database is the source of truth**, dispatchers poll it for jobs due in the next minute or so, and hold those in an **in-memory timing wheel** that fires each one at the exact second. Far-future jobs stay in the database, which handles hundreds of millions of rows cheaply. If a dispatcher crashes, its buckets move to another dispatcher, which re-reads them from the database.

Claiming due rows safely in PostgreSQL uses `FOR UPDATE SKIP LOCKED`, which lets concurrent dispatchers (for example during a bucket handover) take different rows instead of blocking or double-claiming:

```python
# Sketch: requires PostgreSQL and a driver such as psycopg; shows the claim query.
CLAIM_DUE = """
WITH due AS (
    SELECT job_id, next_run_at FROM jobs
    WHERE bucket = ANY(%(buckets)s) AND status = 'active' AND next_run_at <= now() + interval '60 seconds'
    ORDER BY next_run_at
    LIMIT 500
    FOR UPDATE SKIP LOCKED
)
INSERT INTO job_runs (run_id, job_id, scheduled_for, attempt, state)
SELECT gen_random_uuid(), job_id, next_run_at, 1, 'scheduled' FROM due
ON CONFLICT (job_id, scheduled_for, attempt) DO NOTHING
RETURNING run_id, job_id, scheduled_for;
"""
# In the same transaction, advance next_run_at for recurring jobs (computed from the cron
# expression in the job's time zone) and mark one-off jobs as done.
```

The unique constraint on (`job_id`, `scheduled_for`, `attempt`) is the safety net: even if two dispatchers both think they own a bucket for a moment, only one run row per occurrence can exist.

A minimal timing wheel, to show the idea:

```python
from collections import defaultdict


class TimingWheel:
    """Single-level wheel with one slot per second. Jobs further out than one
    revolution carry a 'rounds' counter. Real systems stack several wheels."""

    def __init__(self, slots: int = 60) -> None:
        self.slots = slots
        self.wheel: dict[int, list[tuple[int, str]]] = defaultdict(list)
        self.now = 0                                  # current tick, in seconds

    def add(self, job_id: str, delay_s: int) -> None:
        delay_s = max(1, delay_s)
        slot = (self.now + delay_s) % self.slots
        rounds = (delay_s - 1) // self.slots
        self.wheel[slot].append((rounds, job_id))

    def tick(self) -> list[str]:
        """Advance one second and return the jobs that are due."""
        self.now += 1
        slot = self.now % self.slots
        due, waiting = [], []
        for rounds, job_id in self.wheel.pop(slot, []):
            if rounds == 0:
                due.append(job_id)
            else:
                waiting.append((rounds - 1, job_id))
        if waiting:
            self.wheel[slot] = waiting
        return due


if __name__ == "__main__":
    tw = TimingWheel(slots=60)
    tw.add("a", 3)
    tw.add("b", 63)                                   # more than one revolution away
    fired = {t: tw.tick() for t in range(1, 70)}
    print({t: jobs for t, jobs in fired.items() if jobs})   # {3: ['a'], 63: ['b']}
```

### 2. Leases, heartbeats, and exactly one runner

A worker that takes a run gets a **lease**: exclusive ownership until `lease_expires_at` (say 30 s from now). It sends a heartbeat every 10 s to extend the lease. If the worker crashes, heartbeats stop, the lease expires, and the reaper re-queues the run as a new attempt. This is what makes execution **at-least-once**: a job is never lost, but it can run twice when a worker did the work and died before reporting success.

Can you guarantee exactly one runner? Not strictly. A worker can pause (a long garbage collection, a frozen VM) past its lease expiry, while a second worker takes over; when the first wakes up, it believes it still holds the lease. Two defences:

- **Fencing tokens.** Each new lease gets a higher `lease_token`. Workers pass it on every `heartbeat` and `complete` call, and the store rejects calls with a stale token. For side effects in other systems, pass the token along too, so the downstream system can reject writes from an older token.
- **Idempotent handlers.** Design every job so running it twice has the same effect as once (deep dive 3).

The dispatchers themselves need the same protection, one level up: each bucket must have one active dispatcher. Options are a **leader election** (one coordinator assigns buckets) or **per-bucket leases** stored in etcd, ZooKeeper or a database table, renewed by heartbeat. The database unique constraint on runs means an overlap during handover produces no duplicates, only wasted queries.

### 3. Idempotent jobs, retries and backoff

Because runs can repeat, every handler receives a stable **run key**, `job_id + scheduled_for`, and uses it to make side effects idempotent:

- Writing to a database: upsert keyed by run key, or record "processed run keys" in the same transaction as the work.
- Calling an external API: send the run key as that API's idempotency key.
- Sending an email or notification: pass the run key as the dedup key to the notification system.

**Retries.** On a retryable failure (timeout, 5xx from a dependency), schedule the next attempt with exponential backoff and jitter. Without jitter, thousands of jobs that failed together during an outage all retry at the same instant and cause a second outage.

```python
import random


def backoff_delay(attempt: int, base_s: float = 2.0, cap_s: float = 600.0) -> float:
    """'Full jitter': random delay between 0 and min(cap, base * 2^(attempt-1))."""
    return random.uniform(0, min(cap_s, base_s * 2 ** (attempt - 1)))


if __name__ == "__main__":
    random.seed(0)
    print([round(backoff_delay(a), 1) for a in range(1, 8)])
```

Non-retryable errors (invalid payload, missing record, permission denied) go straight to `failed`. After `max_attempts`, the run moves to a dead-letter state where an operator can inspect, fix and re-run it.

```mermaid
stateDiagram-v2
    state "Scheduled" as Scheduled
    state "Queued" as Queued
    state "Running" as Running
    state "Succeeded" as Succeeded
    state "Retry wait" as RetryWait
    state "Failed (dead letter)" as Failed
    state "Cancelled" as Cancelled
    [*] --> Scheduled
    Scheduled --> Queued : due time reached
    Scheduled --> Cancelled : cancelled by user
    Queued --> Running : worker takes lease
    Running --> Succeeded : complete
    Running --> RetryWait : retryable error or lease expired
    Running --> Failed : permanent error
    RetryWait --> Queued : backoff elapsed
    RetryWait --> Failed : attempts exhausted
    Succeeded --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

### 4. Cron semantics, priorities and fairness

**Cron in a time zone.** "02:00 every day in America/New_York" is a different UTC time in summer and winter. Store the time zone with the schedule and compute the next occurrence in local time. Daylight-saving transitions create a missing hour (02:30 does not exist on the spring-forward day) and a repeated hour (01:30 happens twice in autumn); decide and document the rule, typically "run once, at the next valid time".

**Missed runs.** After an outage, a job that should have run every minute has 30 missed occurrences. A per-job policy decides: run all of them (catch-up), run only the latest, or skip. Most report and cleanup jobs want "run once now".

**Thundering herd at round times.** Thousands of tenants schedule `0 * * * *`. Allow jobs to declare a jitter window (run within 0-300 s of the hour) and spread them across it.

**Priorities.** Separate ready queues per priority, with workers taking from higher priorities more often (weighted, for example 6:3:1) rather than strictly, so low-priority work is never starved forever. Long-running batch jobs get their own worker pool so they cannot occupy every worker.

**Fairness between tenants.** Cap concurrent runs per tenant and per job type, and rate limit how fast each tenant's due jobs are released. A tenant who schedules a million jobs for 09:00 waits behind their own backlog, not in front of everyone else's.

## Scaling and failure handling

- **Job store**: shard by `bucket` (or `tenant_id`); dispatchers scale by owning fewer buckets each. 1,024 buckets let you rebalance in small steps.
- **Dispatcher crash**: its bucket leases expire within seconds and another dispatcher takes over, re-reading due jobs from the store. Lag rises briefly; nothing is lost.
- **Worker crash**: lease expiry and the reaper re-queue the run; the attempt counter increases.
- **Queue outage**: runs stay in `scheduled` or `queued` in the store; dispatchers re-push when the queue recovers.
- **Overload**: if lag grows, add workers; if the store is the bottleneck, reduce polling frequency for far-future windows and lean on the in-memory timing wheels.
- **Long jobs**: jobs longer than a few minutes should checkpoint progress, so a retry resumes instead of starting over.

**Observability** is how you know the scheduler keeps its promises:

| Metric | Why |
|---|---|
| Schedule lag (actual start minus scheduled time), p50 and p99 | The core promise; alert when p99 exceeds the target |
| Ready queue depth per priority | Shows worker shortage before lag explodes |
| Lease expirations per minute | Worker crashes, hangs, or timeouts set too short |
| Retry rate and dead-letter count per job type | A failing dependency or a bad deploy |
| Run duration per job type | Regressions and jobs approaching their timeout |
| Duplicate-run detections | Should be near zero; a rise means lease or fencing bugs |

Every run carries `job_id`, `run_id` and attempt in logs and traces, so "what happened to my 02:00 report?" is one query.

## Trade-offs

| Decision | Option A | Option B | Usual choice |
|---|---|---|---|
| Due-job detection | Poll the database (durable, simple) | In-memory timing wheel (precise, volatile) | Poll near-term jobs into a wheel |
| Execution guarantee | At-most-once (never twice, may skip) | At-least-once (never lost, may repeat) | At-least-once plus idempotent handlers |
| Single runner | Leases with fencing tokens | Global leader runs everything | Leases; leader election only for bucket assignment |
| Priority | Strict (simple, starvation) | Weighted (fair) | Weighted |
| Missed cron runs | Catch up all | Run latest only | Per-job policy, default latest only |

## Common mistakes

- One scheduler process with a cron table in memory, so a crash or deploy silently skips jobs.
- Assuming a lease guarantees a single runner, with no fencing token and non-idempotent handlers.
- Storing cron times in UTC only, so daily jobs shift by an hour twice a year.
- Retrying immediately and in lockstep, turning a dependency blip into an outage.
- No per-tenant limits, so one tenant's backlog delays everyone.
- Scanning the whole jobs table every second instead of using an index on (`bucket`, `next_run_at`).
- No lag metric, so the first sign of trouble is a customer asking why their job did not run.

## Interview angle

Lead with the guarantees: at-least-once, near-on-time, no single point of failure. Then describe store, dispatchers, queues, workers and leases, and be explicit that exactly-once execution is achieved as at-least-once plus idempotency.

- **How do you make sure a job is not run twice?** You cannot fully guarantee it; leases with fencing tokens prevent concurrent runs in normal operation, and idempotent handlers keyed by `job_id + scheduled_for` make the rare repeat harmless.
- **How do you find due jobs among 500 million?** Partition into buckets, index on (`bucket`, `next_run_at`), let each dispatcher poll only its buckets for the next minute, and fire precisely from an in-memory timing wheel.
- **What happens when a worker dies mid-job?** Its heartbeats stop, the lease expires, the reaper re-queues the run as the next attempt.
- **How do you handle 25,000 jobs due at exactly midnight?** Jitter windows, enough dispatcher buckets to parallelise the claim, and per-tenant rate limits on release.
- **What would you monitor?** Schedule lag, queue depth, lease expirations, retries and dead letters per job type.

## Related notes

- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Reliability patterns](../01-fundamentals/11-reliability-patterns.md)
- [Observability](../01-fundamentals/12-observability.md)
- [Consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md)
- [Distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md)
- [Concurrency patterns](../02-design-patterns/06-concurrency-patterns.md)
- [Notification system](05-notification-system.md)
