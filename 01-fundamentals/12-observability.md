# Observability

> Observability is how well you can understand what a running system is doing from the outside, using the signals it emits: logs, metrics and traces. Good observability turns "the site is slow" into "checkout p99 doubled at 14:02 because the payment provider's calls started timing out" in minutes.

## Why it matters

In a monolith on one server, you could SSH in and read a log file. In a system of dozens of services, a single user request touches many processes on many machines, and the failure you are chasing might only happen for one tenant, one region or one in ten thousand requests. You cannot debug that by guessing.

Observability also defines what "working" means. Without agreed measurements (SLIs and SLOs), teams argue about whether there is an incident, and reliability work competes with feature work on opinion instead of data.

Two terms first:

- **Monitoring** is watching known signals for known failure modes: "alert if error rate > 1%".
- **Observability** is being able to ask *new* questions about behaviour you did not predict: "which customers saw slow responses, on which version, calling which dependency?"

You need both.

## The three signals and how they fit

| Signal | What it is | Strength | Weakness | Answers |
| --- | --- | --- | --- | --- |
| Metrics | Numeric time series aggregated over time (requests per second, p99 latency) | Cheap to store and query, ideal for alerts and trends | Aggregated, so detail is gone. High cardinality explodes cost | Is something wrong? How bad? Since when? |
| Logs | Timestamped records of discrete events | Full detail and context per event | Expensive at volume, slow to query broadly | What exactly happened in this case? |
| Traces | The path of one request across services, as a tree of timed spans | Shows where time went and which hop failed | Usually sampled. Needs instrumentation everywhere | Where in the call chain is the problem? |

They work best when linked. A typical investigation:

1. A **metric** alert fires: checkout error rate is 4%.
2. A **dashboard** shows errors started at 14:02 and only on calls to the payment service.
3. An **exemplar** (a sample trace ID attached to a metric data point) or a trace search opens a failing **trace**, showing the payment span timing out after 2 s.
4. The **trace ID** finds the **logs** for that request in every service, including the payment client's "connection pool exhausted" message.

The glue is a shared **trace ID** stamped on every log line, span and (via exemplars) metric.

```mermaid
flowchart LR
    S1["Service A with OpenTelemetry SDK"] --> COL["Collector: batch, sample, enrich"]
    S2["Service B with OpenTelemetry SDK"] --> COL
    COL --> M["Metrics store"]
    COL --> L["Log store"]
    COL --> T["Trace store"]
    M --> AL["Alerting"]
    M --> D["Dashboards"]
    T --> D
    L --> D
    AL -->|"page"| OC["On-call engineer"]
```

**OpenTelemetry** is the vendor-neutral standard for producing these signals: APIs and SDKs for most languages, a common wire protocol (OTLP) and a collector that can forward to whichever backend you use (Prometheus, Grafana Tempo or Loki, Jaeger, Elasticsearch or a commercial vendor).

## Structured logging

A **structured log** is a machine-readable record (usually JSON) with named fields, rather than a sentence for humans. Compare:

```text
Payment for order o-812 failed after 2003ms (provider timeout)
{"ts": "2026-12-16T14:02:11.418Z", "level": "ERROR", "msg": "payment failed", "order_id": "o-812", "duration_ms": 2003, "error": "provider_timeout", "trace_id": "3f2a9c1e7b4d4e0f9a8b6c5d4e3f2a1b"}
```

The second can be filtered (`error = "provider_timeout" AND duration_ms > 1000`), counted and joined to traces. With Python's standard library:

```python
import json
import logging
import sys
from datetime import datetime, timezone


class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        entry = {
            "ts": datetime.fromtimestamp(record.created, tz=timezone.utc)
                          .isoformat(timespec="milliseconds"),
            "level": record.levelname,
            "logger": record.name,
            "msg": record.getMessage(),
        }
        entry.update(getattr(record, "fields", {}))
        return json.dumps(entry)


handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JsonFormatter())
log = logging.getLogger("checkout")
log.addHandler(handler)
log.setLevel(logging.INFO)

log.info("payment authorized", extra={"fields": {
    "trace_id": "3f2a9c1e7b4d4e0f9a8b6c5d4e3f2a1b",
    "order_id": "o-812", "amount_cents": 4599, "duration_ms": 182,
}})
```

Logging guidelines:

- **Log events, not narration.** One line per meaningful event with all its context beats five lines of "entering function".
- **Use consistent field names** across services (`user_id`, not `userId` here and `uid` there).
- **Never log secrets or sensitive personal data:** passwords, tokens, full card numbers. Mask or drop them in the logging layer.
- **Control volume:** keep DEBUG off in production by default, sample repetitive success logs, and keep every error.

## Metrics

Three basic metric types:

- **Counter:** only goes up (total requests, total errors). You graph its rate.
- **Gauge:** a value that goes up and down (queue depth, memory in use, open connections).
- **Histogram:** counts observations in buckets (latency 0 to 10 ms, 10 to 50 ms, and so on) so you can estimate percentiles across many servers.

Two rules that catch people out:

- **Percentiles cannot be averaged.** The average of each server's p99 is not the fleet's p99. Aggregate histogram buckets first, then compute the percentile.
- **Watch cardinality.** Each unique combination of label values is a separate time series. Labelling by `status_code` and `endpoint` is fine. Labelling by `user_id` creates millions of series and can take down the metrics system. High-cardinality detail belongs in logs and traces.

## RED and USE

Two checklists tell you which metrics to collect first.

**RED** is for request-driven services (APIs, web servers). For each service and endpoint:

- **Rate:** requests per second.
- **Errors:** failed requests per second, or the error ratio.
- **Duration:** latency distribution (p50, p95, p99).

**USE** is for resources (CPU, memory, disks, network, connection pools, queues). For each resource:

- **Utilization:** fraction of time or capacity in use (CPU 70%).
- **Saturation:** extra work waiting that the resource cannot serve yet (run queue length, pool wait time, queue depth).
- **Errors:** error events (disk errors, dropped packets, pool timeouts).

RED tells you users are suffering. USE helps you find which resource is the cause.

## SLIs, SLOs, SLAs and error budgets

- **SLI (service level indicator):** a measured ratio of good events to total events. Example: the fraction of HTTP requests to the checkout API that return a non-5xx response within 500 ms.
- **SLO (service level objective):** your internal target for an SLI over a window. Example: 99.9% of checkout requests are good, measured over a rolling 30 days.
- **SLA (service level agreement):** a contract with customers that has consequences (usually service credits) if missed. SLAs are set looser than SLOs so you find out about problems before they cost money.
- **Error budget:** 100% minus the SLO, the amount of unreliability you are allowed. It turns reliability into a quantity you can spend.

### Worked example

An SLO of 99.9% availability over 30 days, for a service handling 50 million requests in that window (an estimate for illustration):

- Error budget = 0.1% of 50,000,000 = **50,000 failed requests**.
- In time terms, 0.1% of 30 days (43,200 minutes) = **43.2 minutes** of full outage.
- Average traffic = 50,000,000 / 43,200 minutes, about 1,160 requests per minute.
- An incident where 30% of requests fail for 20 minutes costs about 1,160 x 20 x 0.3, roughly 7,000 failed requests, which is **about 14% of the month's budget**.

How teams use the budget: while budget remains, ship features and take calculated risks. When it is exhausted, freeze risky launches and spend engineering time on reliability until it recovers. The SLO makes that trade-off a pre-agreed rule instead of a negotiation.

### Alerting on burn rate

**Burn rate** is how fast you are spending the budget relative to the allowed pace: burn rate = observed error rate / (1 - SLO). A burn rate of 1 uses exactly the whole budget by the end of the window. A burn rate of 14.4 sustained for one hour uses 14.4 / 720 hours = 2% of a 30-day budget, which is worth a page.

```python
def burn_rate(error_ratio: float, slo: float) -> float:
    return error_ratio / (1 - slo)


def budget_used(error_ratio: float, slo: float, hours: float, window_hours: float = 720) -> float:
    return burn_rate(error_ratio, slo) * hours / window_hours


print(round(burn_rate(0.0144, 0.999), 1))            # 14.4
print(f"{budget_used(0.0144, 0.999, hours=1):.0%}")  # 2%
print(f"{budget_used(0.006, 0.999, hours=6):.0%}")   # 5%
```

A common policy pairs a long window with a short one: page if burn rate exceeds 14.4 over both the last hour and the last 5 minutes, page if it exceeds 6 over both 6 hours and 30 minutes, and open a ticket for slower burns over days. The short window makes the alert stop quickly once the problem is fixed.

## Distributed tracing

A **trace** records one request's journey through the system. It is made of **spans**. A span is one timed operation (an HTTP handler, a database query, a call to another service) with:

- a **trace ID** shared by every span in the request,
- its own **span ID**,
- a **parent span ID**, which arranges spans into a tree,
- a start time, a duration, a status and **attributes** (key-value details such as `http.route` or `db.statement`).

### Context propagation

For spans in different services to join one trace, the trace context must travel with the request. The W3C Trace Context standard defines a `traceparent` HTTP header:

```text
traceparent: 00-3f2a9c1e7b4d4e0f9a8b6c5d4e3f2a1b-7c1e2d3f4a5b6c7d-01
             version - trace ID (32 hex) - parent span ID (16 hex) - flags (01 = sampled)
```

Each service reads the incoming header, creates its span as a child of that parent, and sends a new header (same trace ID, its own span ID) on every outgoing call. For asynchronous work, the context goes into message headers so a consumer's span links back to the producer's.

```mermaid
sequenceDiagram
    participant U as Browser
    participant G as API gateway
    participant O as Order service
    participant P as Payment service
    participant DB as Orders DB
    U->>G: POST /checkout
    Note over G: start trace T1, span S1
    G->>O: create order, traceparent T1 parent S1
    Note over O: span S2, child of S1
    O->>DB: INSERT order (span S3, child of S2)
    DB-->>O: ok, 4 ms
    O->>P: authorize, traceparent T1 parent S2
    Note over P: span S4, child of S2, 1.9 s, timeout
    P-->>O: 504
    O-->>G: 502
    G-->>U: error, all four spans share trace T1
```

### Sampling

Tracing every request is expensive at high volume. Two approaches:

- **Head sampling:** decide at the start (keep 1% of traces) and propagate the decision in the flags. Cheap and simple, but you may discard the one failing request you needed.
- **Tail sampling:** buffer all spans briefly, decide once the trace is complete. Keep all errors and slow traces plus a small sample of normal ones. Better data, but the collector must hold traces in memory.

## Alerting on symptoms, not causes

A **symptom** is something users experience: errors, slowness, missing data. A **cause** is an internal condition that might lead to one: high CPU, a replica lagging, a full disk queue.

Page on symptoms, ideally on SLO burn rate. CPU at 90% might be perfectly fine, and paging on it trains people to ignore alerts. Cause-based signals belong on dashboards and in lower-urgency tickets, except where a cause predicts certain user impact soon (disk will be full in 4 hours).

Every page should be:

- **Urgent:** someone must act now, not tomorrow.
- **Actionable:** the responder can do something about it, guided by a linked **runbook**.
- **Real:** if an alert fires often without anyone needing to act, fix or delete it. **Alert fatigue** is how real incidents get missed.

## Dashboards

Good dashboards answer a question at a glance, top to bottom:

1. **Service overview:** the SLIs and RED metrics, with the SLO threshold drawn on the graph and remaining error budget.
2. **Dependencies:** RED for each downstream call (database, cache, other services), so you can see which one changed.
3. **Resources:** USE metrics for CPU, memory, pools and queues.
4. **Change markers:** deploys, config changes and feature-flag flips overlaid on the graphs. Most incidents start with a change.

Prefer a few consistent dashboards per service, built from the same template, over hundreds of one-off panels nobody understands.

## Trade-offs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Log everything at DEBUG | Maximum detail | Storage cost, slow queries, risk of logging secrets |
| High-cardinality metric labels | Fine-grained slicing | Time-series explosion, metric store outages |
| Head sampling traces | Cheap, simple | Misses rare failures |
| Tail sampling traces | Keeps errors and slow requests | Collector memory and complexity |
| Tight SLO (99.99%) | Better user experience | About 4 minutes of budget per month, slower feature delivery |
| Loose SLO (99%) | Freedom to move fast | About 7 hours of budget per month, users notice |

## Common mistakes

- Averaging latency or averaging per-host percentiles instead of using histograms.
- Using user IDs or request IDs as metric labels.
- Free-text logs with no trace ID, so logs from different services cannot be joined.
- Setting an SLO of 100%, which leaves no budget for deploys, maintenance or any change at all.
- Paging on causes (CPU, memory) rather than user-facing symptoms.
- Instrumenting only the edge, so traces stop at the first service.
- Dashboards with no deploy markers, making the most common root cause invisible.

## Interview angle

At the end of a design, spend a minute on observability: name the SLIs for the main user journeys, propose an SLO, say you will collect RED metrics per service with OpenTelemetry, propagate trace context through HTTP and message headers, and page on SLO burn rate.

Likely follow-ups:

- **Difference between SLI, SLO and SLA?** Measurement, internal target, external contract with penalties.
- **How much downtime is 99.9% per month?** About 43 minutes in 30 days. 99.99% is about 4.3 minutes.
- **How does a trace cross a message queue?** Put the trace context in the message headers and start the consumer's span from it (usually as a linked span).
- **Why not alert on CPU?** It is a cause, not a symptom. High CPU without user impact is not an emergency.
- **How do you keep metrics costs under control?** Bound label cardinality, use histograms rather than per-request data, and push per-request detail to sampled traces and logs.

## Related notes

- [Reliability patterns](11-reliability-patterns.md)
- [Queues, streams and async processing](10-queues-streams-and-async-processing.md)
- [Load balancing and scaling](04-load-balancing-and-scaling.md)
- [LLM evaluation and observability](../04-llm-systems/07-evaluation-and-observability.md)
- [Notification system case study](../03-case-studies/05-notification-system.md)

## Further reading

- Site Reliability Engineering and The Site Reliability Workbook, Google (chapters on SLOs and alerting)
- Observability Engineering, Charity Majors, Liz Fong-Jones and George Miranda
- Systems Performance, Brendan Gregg (the USE method)
- Distributed Systems Observability, Cindy Sridharan
