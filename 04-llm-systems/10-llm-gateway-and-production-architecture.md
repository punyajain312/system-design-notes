# LLM gateway and production architecture

> In production, application code should not call model providers directly. A shared LLM gateway handles keys, quotas, routing, retries, caching, redaction, logging and cost tracking in one place, while prompts, documents, long-running jobs and rollouts get their own components around it.

## Why it matters

The first LLM feature usually calls a provider SDK straight from the app. By the third feature, the same problems appear everywhere: provider keys copied into several services, one tenant using up the shared rate limit, no idea which feature caused last month's bill, no fallback when a provider has an outage, and prompts that change only with a full deploy. A thin platform layer solves these once.

This note describes a reference architecture. Not every product needs every box; a single feature can start with the gateway and a prompt registry and grow from there.

## Reference architecture

```mermaid
flowchart TD
    C["Clients: web, mobile, internal tools"] --> API["Product API services"]
    API --> FF["Feature flags"]
    API --> PR["Prompt registry"]
    API --> RET["Retrieval service"]
    RET --> VS["Vector and keyword index"]
    API --> GW["LLM gateway"]
    API --> Q["Job queue"]
    Q --> W["Workers for long tasks"]
    W --> GW
    W --> RET
    GW --> CA["Response cache"]
    GW --> P1["Provider A"]
    GW --> P2["Provider B"]
    GW --> SH["Self-hosted models"]
    GW --> OBS["Traces, usage and cost records"]
    SRC["Document sources"] --> ING["Ingestion pipeline: parse, chunk, embed"]
    ING --> VS
```

The product services own the business logic: which prompt to use, what to retrieve, how to present the result. The gateway owns everything about talking to models. That boundary keeps provider details out of product code.

## The LLM gateway

An **LLM gateway** is an internal service (or a library plus a service) that every model call passes through. It exposes one API to your teams and translates it to each provider.

### Authentication and identity

- Product services authenticate to the gateway with their own service credentials. **Provider API keys live only in the gateway**, in a secrets manager, so rotating a key is one change.
- Every request carries `tenant_id`, `user_id` (or a hashed form) and `feature`. Those three labels make quotas, cost attribution and debugging possible.
- The gateway enforces which features may use which models and tools, for example "the summariser may not call the expensive model".

### Quotas and rate limiting by tokens

Providers limit you in **tokens per minute** as well as requests per minute, and cost scales with tokens. A request-count limit treats a 200-token question and a 50,000-token document summary as equal, which lets one tenant exhaust the shared budget with a handful of large calls. So limit by tokens:

1. **Before the call**, count the prompt tokens (with the model's tokenizer, or a conservative estimate) and add the maximum output tokens. Reserve that worst case from the tenant's bucket.
2. **After the call**, read the actual usage from the provider's response and return the unused part (or charge any overrun).
3. Keep separate layers: per user (abuse), per tenant (fairness and plan limits), per feature, and a global layer kept safely under the provider's limit.

A **token bucket** holds up to `capacity` units and refills at a steady rate. A request may proceed if the bucket has enough units, which allows short bursts while enforcing an average rate. Here the units are LLM tokens, not requests. A single-process sketch (standard library, runs as is):

```python
from __future__ import annotations

import threading
import time


class TokenBucket:
    """Holds up to `capacity` LLM tokens and refills at `rate` tokens per second."""

    def __init__(self, capacity: int, rate: float) -> None:
        self.capacity = capacity
        self.rate = rate
        self.level = float(capacity)
        self.updated = time.monotonic()
        self.lock = threading.Lock()

    def _refill(self) -> None:
        now = time.monotonic()
        self.level = min(self.capacity, self.level + (now - self.updated) * self.rate)
        self.updated = now

    def try_take(self, amount: int) -> bool:
        with self.lock:
            self._refill()
            if amount <= self.level:
                self.level -= amount
                return True
            return False

    def adjust(self, delta: float) -> None:
        """Return unused tokens (delta > 0) or charge an overrun (delta < 0)."""
        with self.lock:
            self._refill()
            self.level = min(self.capacity, self.level + delta)  # may go negative


class TenantTokenLimiter:
    def __init__(self, tokens_per_minute: dict[str, int]) -> None:
        self.buckets = {t: TokenBucket(tpm, tpm / 60) for t, tpm in tokens_per_minute.items()}

    def reserve(self, tenant: str, prompt_tokens: int, max_output_tokens: int) -> int | None:
        """Reserve the worst case before the call. Returns the amount, or None to reject."""
        estimate = prompt_tokens + max_output_tokens
        bucket = self.buckets[tenant]
        if estimate > bucket.capacity:
            raise ValueError("request can never fit this tenant's budget")
        return estimate if bucket.try_take(estimate) else None

    def settle(self, tenant: str, reserved: int, actual_total: int) -> None:
        """After the call, correct the reservation using the provider's usage numbers."""
        self.buckets[tenant].adjust(reserved - actual_total)


limiter = TenantTokenLimiter({"acme": 20_000, "tiny-co": 5_000})
r = limiter.reserve("acme", prompt_tokens=6_000, max_output_tokens=1_000)
print("reserved", r)                             # reserved 7000
limiter.settle("acme", r, actual_total=6_350)    # 650 tokens go back
print(limiter.reserve("tiny-co", 4_000, 1_000))  # 5000: uses the whole bucket
print(limiter.reserve("tiny-co", 500, 200))      # None: reject with HTTP 429
```

Notes on the design:

- Letting the level go negative on overruns means a tenant who underestimates pays it back from the next refill instead of getting free tokens.
- A request larger than the bucket can never pass, so reject it with a clear error instead of making it wait forever.
- With several gateway instances, keep bucket state in a shared store such as Redis and do the refill-and-take in one atomic step (a Lua script or a transaction), as in the rate limiter case study.
- Rejected requests get HTTP 429 with a retry-after hint. For background jobs, queue instead of rejecting.

### Routing and fallbacks

Product code asks for a **model alias** such as `chat-fast` or `reasoning-large`. The gateway's configuration maps each alias to a concrete provider and model version, plus an ordered fallback list. Changing models becomes a config change, rolled out behind a flag and checked with evals.

Fallbacks across providers are not free:

- Different models respond differently to the same prompt. Prompts may need per-model variants, and the fallback path needs its own eval run.
- Capabilities differ: context length, tool calling, structured output, image input. The gateway must only fall back to a model that supports what the request uses.
- Data agreements differ. A tenant whose contract forbids a given provider or region must never be routed there, even during an outage.

### Retries with backoff

- Retry only errors that can succeed on retry: rate limits (429), server errors (5xx), timeouts and dropped connections. Do not retry invalid requests (400) or content policy refusals.
- Use exponential backoff with jitter: wait about 0.5 s, 1 s, 2 s, each with a random spread, so many clients do not retry at the same moment. Honour the provider's retry-after hint.
- Keep a **retry budget**, for example retries may add at most 10% extra traffic. Without one, an outage triggers a retry storm that makes it worse.
- Do not retry a stream after tokens have reached the client. Return an error event and let the client decide.
- Model calls that trigger side effects through tools need idempotency keys on those tools, so a retried step does not refund twice.

### Caching

The gateway is the natural home for an exact-match response cache and for helping product teams use provider-side prompt caching (stable prompt prefixes). Semantic caching is riskier and is usually owned by the product service, which knows what is safe to reuse. Cache keys always include the tenant. See the cost and caching note for details.

### Logging, redaction and cost attribution

- Write one **usage record** per call: request ID, tenant, user, feature, model, prompt version, input, output and cached tokens, latency, status, retries and computed cost.
- Compute cost from a **versioned price table** in config, so historical records keep the price that applied at the time.
- Redact personal data before writing prompts and outputs to logs. Store full text only for a sample, with short retention and restricted access.
- Feed usage records into dashboards (cost per tenant per day, cost per feature) and into budget alerts. Some products also bill customers from these records.

### One API, many providers

Providers differ in message formats, tool-call formats, streaming event shapes, error codes and usage fields. The gateway normalises them into one internal schema. Keep that schema close to the common subset; when a team needs a provider-specific feature, pass it through explicitly rather than inventing an abstraction for everything.

Gateways can be built in-house or adopted from open-source projects and managed services. Whichever you choose, the responsibilities above are what to evaluate.

## Prompt registry and versioning

Prompts change more often than code and affect quality just as much. A **prompt registry** stores each prompt as a versioned artifact:

| Field | Example |
|---|---|
| Name | `support-answer` |
| Version | 14 (immutable once published) |
| Template | System and user message text with variables |
| Model alias and parameters | `chat-fast`, temperature 0.2, max output 600 |
| Output schema | JSON schema for structured output |
| Eval results | Scores on the eval set version that approved it |
| Labels | `production`, `canary` |

How it is used:

- Services fetch the template by name and label (`support-answer@production`), render it server-side, and cache it locally with a short refresh interval.
- Every call logs the prompt name and version, so any answer can be traced to the exact text that produced it.
- Promotion from `canary` to `production` requires passing the eval gate. Rollback means moving the label back, with no deploy.

Some teams keep prompts in the code repository instead, which gives code review and atomic changes with the code that parses the output. Others use a registry so non-engineers can iterate. Both work if versions are immutable, logged on every call and gated by evals.

## Async job queue for long tasks

Some LLM work takes longer than an HTTP request should wait: summarising a 300-page document, running a multi-step agent, generating a report over many files.

- The API accepts the request, writes a job record, enqueues it and returns `202 Accepted` with a job ID.
- Workers pull jobs, call the gateway and retrieval service, and write results and progress.
- The client polls `GET /jobs/{id}`, subscribes to progress events, or receives a webhook.
- Worker concurrency is capped to fit the token budget, so a burst of jobs queues up instead of tripping provider rate limits.
- Jobs are idempotent and checkpointed (for example, per document section), so a crash resumes instead of starting over and paying again.
- Failed jobs retry a limited number of times, then go to a **dead-letter queue** (a holding queue for messages that keep failing) for inspection.

## Vector store and document pipeline

RAG features need an ingestion pipeline (connectors, parsing, chunking, embedding, indexing) and a retrieval service (hybrid search, reranking, permission filtering). Run ingestion as asynchronous workers fed by change events, separate from the query path, so a large import never slows down user questions. The RAG and document Q&A notes cover this in depth.

## Observability

Trace every request across retrieval, gateway and tools with one request ID. Record prompt version, model, tokens, latency, cost and retrieved chunk IDs. Alert on error rate, latency p95, cost per hour, cache hit rate and fallback rate. The evaluation and observability note covers what to log and how to use it.

## Feature flags

**Feature flags** (runtime switches read from configuration) matter more for LLM features than usual, because behaviour depends on prompts and models that change independently of code:

- **Kill switch** per feature and per tool, to turn off a misbehaving capability in minutes.
- **Percentage rollout** of a new prompt or model, with metrics compared between groups.
- **Per-tenant enablement**, so a cautious customer can opt out or a pilot customer can opt in.
- **Model and prompt selection** by flag, so rollback does not need a deploy.

## Multi-tenant isolation

A **tenant** is a customer organisation sharing your platform. LLM features add new ways for tenants to leak into each other:

- **Retrieval:** every query carries a tenant filter added by the server from the authenticated session, never from the request body or the model. Large tenants can get their own index or namespace (a separate partition of the index); small tenants share one with a mandatory filter.
- **Caches:** every cache key includes the tenant ID and, where relevant, the permission scope.
- **Prompts:** never mix content from two tenants in one prompt. Few-shot examples must not come from real customer data of another tenant.
- **Fine-tuned models or learned memory:** if you train or adapt on customer data, keep it per tenant, or you may leak one customer's data through another's answers.
- **Noisy neighbours:** per-tenant token quotas and fair queuing in workers stop one tenant's batch job from slowing everyone.
- **Compliance:** per-tenant settings for allowed providers, data region, log retention and whether prompts may be stored. Some enterprises bring their own provider key, which the gateway must route through.
- **Encryption:** encrypt stored documents and logs, optionally with per-tenant keys so deleting a tenant's key makes its data unreadable.

## Trade-offs

| Decision | Option A | Option B |
|---|---|---|
| Gateway form | Shared library: no extra hop, harder to enforce global limits | Central service: one place for limits and keys, one more hop and a critical dependency |
| Rate limit unit | Requests: simple | Tokens: fair and matches provider limits, needs counting and reconciliation |
| Prompt storage | In code repo: reviewed with code | Registry: fast iteration and rollback without deploy |
| Multi-provider | One provider: simpler, consistent behaviour | Several: resilience and price leverage, more evals and prompt variants |
| Tenant index | Shared index with filter: cheap | Index per large tenant: stronger isolation, more operations work |
| Long tasks | Synchronous: simple | Queue and workers: reliable and rate-limit friendly, more moving parts |

## Common mistakes

- Provider keys embedded in several services or, worse, in client apps.
- Rate limiting by request count while the provider limits by tokens.
- Falling back to a different model with no eval of how prompts behave on it.
- Retrying everything, including 400 errors and partially streamed responses.
- No `feature` or `tenant` label on calls, so nobody can explain the bill.
- Prompts edited in place with no version number in the logs.
- Tenant filter taken from the request body or added by the model.
- Making the gateway a single point of failure without redundancy, health checks and a bypass plan.

## Interview angle

When designing any LLM product, draw the gateway early and list its jobs: "auth, token-based quotas per tenant, routing with fallbacks, retries with a budget, caching, redaction, and usage records for cost attribution."

Likely follow-ups:

- **Why limit by tokens rather than requests?** Cost and provider limits scale with tokens. Reserve prompt plus max output before the call and reconcile with actual usage after.
- **How do you handle a provider outage?** Timeouts and capped retries, then fallback to another provider or model that supports the needed features and has passed evals, while respecting each tenant's data agreements.
- **How do you roll out a new prompt safely?** Immutable version in a registry, eval gate, canary label to a small percentage via flag, compare metrics, then promote or roll back by moving the label.
- **How do you stop one tenant hurting others?** Per-tenant token buckets, fair queuing in workers, tenant-scoped caches and indexes, and a global budget under provider limits.
- **Is the gateway a single point of failure?** It is a critical path, so run several stateless instances behind a load balancer, keep shared state in a replicated store, and keep the logic thin.

## Related notes

- [Cost, latency and caching](09-cost-latency-and-caching.md)
- [Evaluation and observability](07-evaluation-and-observability.md)
- [Guardrails and safety](08-guardrails-and-safety.md)
- [LLM serving and inference](06-llm-serving-and-inference.md)
- [RAG systems](04-rag-systems.md)
- [Rate limiter case study](../03-case-studies/02-rate-limiter.md)
- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Reliability patterns](../01-fundamentals/11-reliability-patterns.md)
- [Distributed system patterns](../02-design-patterns/05-distributed-system-patterns.md)
