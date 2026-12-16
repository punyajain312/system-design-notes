# Cost, latency and caching for LLM features

> LLM cost is mostly the number of tokens you send and receive, and LLM latency is mostly the number of tokens the model has to generate. Send less context, generate shorter answers, reuse work through caches, and send easy requests to cheaper models.

## Why it matters

A prototype that costs a few cents per request looks free. At a hundred thousand requests a day, the same design can cost more than the team building it, and a 10-second answer drives users away. Unlike most backend work, the main cost and latency driver is visible in every request: the token count. That makes it measurable and fixable.

## Where the cost comes from

A **token** is the unit models read and write, roughly three quarters of an English word on average (other languages and code often use more tokens per word). Hosted providers bill per token:

- **Input tokens** are everything you send: system prompt, tool definitions, examples, conversation history, retrieved documents and the user's message.
- **Output tokens** are everything the model generates. They usually cost several times more per token than input, because generation runs one token at a time.
- **Reasoning tokens**, produced by models that "think" before answering, are generally billed as output even when you do not see them.
- **Cached input tokens** (see provider-side prompt caching below) are billed at a discount on providers that support it.

### Context bloat

Input is often the larger share of the bill, even though each input token is cheaper, because prompts are much longer than answers. Common sources of bloat:

- Retrieving 10 or 20 chunks "to be safe" when the right one is usually in the top 3.
- Sending the full conversation history on every turn.
- Long tool definitions, sent on every call whether or not the tools are used.
- Large raw JSON tool results, when the model needs three fields.
- Many few-shot examples (sample inputs and outputs in the prompt) kept after the model stopped needing them.

History is the sneaky one. If each turn adds `t` tokens and you resend everything, turn `n` sends about `n * t` tokens, so a conversation of `N` turns sends about `t * N * (N + 1) / 2` tokens in total. Cost grows with the square of conversation length. Summarise or window old turns.

### Other costs

Embedding calls for ingestion and queries, vector database storage and compute, reranker inference, retries after failures, LLM-judge evaluation runs, and logging storage. These are usually smaller than generation, but not always: re-embedding a large corpus after changing models is a real project.

## Worked cost estimate

The prices below are **placeholders chosen for easy arithmetic, not real prices**. Real prices vary by provider and model and change often. Plug in your own.

| Assumption | Value |
|---|---|
| Placeholder input price | $1.00 per million tokens |
| Placeholder output price | $4.00 per million tokens |
| Placeholder cached input price | $0.10 per million tokens |
| Requests per day (estimate) | 100,000 |
| System prompt and format rules | 1,000 tokens |
| Conversation history | 1,500 tokens |
| Retrieved context: 10 chunks of 400 tokens | 4,000 tokens |
| User question | 50 tokens |
| Answer | 350 tokens |

**Baseline per request:**

- Input: 1,000 + 1,500 + 4,000 + 50 = 6,550 tokens, so 6,550 x $1 / 1,000,000 = $0.00655
- Output: 350 x $4 / 1,000,000 = $0.0014
- Total: $0.00655 + $0.0014 = $0.00795, about $0.008 per request
- Per day: 100,000 x $0.00795 = $795. Per 30-day month: about $23,850

Input is 82% of the cost, even though each input token is a quarter of the output price, because there are 19 times more input tokens.

**After three changes:**

1. Rerank and send the best 5 chunks instead of 10: saves 2,000 tokens.
2. Replace full history with a 300-token running summary: saves 1,200 tokens.
3. Put the static 1,000-token system prompt first so the provider caches it (assume it always hits): those tokens cost a tenth.

- Input: 3,350 tokens, of which 1,000 cached: (2,350 x $1 + 1,000 x $0.10) / 1,000,000 = $0.00245
- Output unchanged: $0.0014
- Total: $0.00385 per request, about 52% less, or roughly $385 per day

**Routing on top:** if 60% of requests can go to a small model priced at a tenth of the large one, the blended cost is `0.4 x c + 0.6 x 0.1 x c = 0.46 x c`, more than halving it again. Whether 60% is achievable is a question for your eval set, not for a spreadsheet.

## Latency budget

Model latency has two parts:

- **Time to first token (TTFT):** queueing plus **prefill**, the step where the model processes the whole input. It grows with input length.
- **Generation time:** output tokens multiplied by time per token. Generation is sequential, so 500 tokens take roughly five times as long as 100.

A rough budget for a RAG answer (all figures are order-of-magnitude estimates; measure your own):

| Step | Estimate |
|---|---|
| Client to server, auth, gateway | 20 to 50 ms |
| Embed the query (hosted API) | 20 to 100 ms |
| Hybrid vector and keyword search | 10 to 50 ms |
| Rerank 30 to 50 candidates on a GPU | 50 to 200 ms |
| Build the prompt | under 5 ms |
| Model time to first token | 300 ms to 2 s |
| Generate 350 tokens at 30 to 100 tokens per second | 3.5 to 12 s |

Everything before the model is well under half a second. Generation dominates. That is why the biggest latency wins are shorter answers, streaming and smaller models, not a faster vector database.

## Techniques

```mermaid
flowchart LR
    Q["Request"] --> EC{"Exact-match cache hit?"}
    EC -->|"yes"| A["Answer"]
    EC -->|"no"| SC{"Semantic cache hit above threshold?"}
    SC -->|"yes"| A
    SC -->|"no"| T["Trim prompt: top chunks, summarised history"]
    T --> RT{"Router: simple request?"}
    RT -->|"yes"| SM["Small model"]
    RT -->|"no"| LM["Large model"]
    SM --> CK{"Confident and valid?"}
    CK -->|"no"| LM
    CK -->|"yes"| ST["Stream to user and write caches"]
    LM --> ST
    ST --> A
```

### Prompt trimming

- Retrieve widely, rerank, then send only the top few chunks. Measure recall at the smaller `k` before cutting.
- Summarise or drop old conversation turns. Keep facts the user stated ("my order is A17") in a small structured memory instead of raw history.
- Send only the tools relevant to the current step, and keep their descriptions short.
- Post-process tool results into the fields the model needs.
- Ask for concise answers and set a sensible maximum output length. Output tokens are the most expensive and the slowest.

### Model routing

Route each request to the cheapest model that handles it well:

- **By task:** classification, extraction and short rewrites go to a small model; multi-step reasoning goes to a large one.
- **By a router:** a cheap classifier (or a small model) labels request difficulty.
- **By cascade:** try the small model first, check the result (schema valid, cites a source, confidence signal, no refusal), and escalate to the large model if the check fails. Escalations pay for both calls, so a cascade only saves money when most requests stop at the first step.

Validate routing with the eval set split by slice. A router that sends 70% of traffic to a small model but fails the hardest 10% of questions may still be a bad trade.

### Exact-match response cache

Store the full response keyed by a hash of everything that affects it: normalised user input, prompt template version, model identifier, parameters, tenant, and the version of the retrieved content. If any of those change, the key changes.

It is cheap, safe and simple, but hit rates are low for free-text chat because people phrase things differently. It works well for repeated programmatic calls, suggested or example questions, and identical batch inputs. Invalidate by bumping the content version when documents change, rather than trying to find affected entries.

### Semantic cache

A **semantic cache** returns a stored answer when a new question *means* the same as an earlier one, even if the wording differs. It embeds the question (turns it into a vector), finds the nearest cached question, and returns that answer if the similarity is above a threshold.

The risk is a wrong hit, which is worse than a miss because it looks like a confident, fast, correct answer:

- **Negation and small words:** "how do I cancel my order" and "how do I not get charged if I cancel" can embed close together.
- **Different entities:** "refund policy for India" vs "refund policy for Germany" differ in one word that matters.
- **Personal or time-sensitive questions:** "where is my order" has a different answer for every user and every hour. Never cache these.
- **Permissions:** an answer built from documents one user can see must not be served to a user who cannot.

Guidelines: scope the cache by tenant, permission group, prompt version and content version; use a high threshold tuned on labelled pairs of "same meaning" and "different meaning" questions, measuring the false-hit rate; set a time-to-live; log every hit so you can audit it. A safer variant caches *retrieval results* rather than answers, so the model still writes a fresh answer from the right documents.

A sketch (standard library; the toy embedding stands in for a real model, and the linear scan stands in for a vector index):

```python
from __future__ import annotations

import math
import time
from dataclasses import dataclass
from typing import Callable

Vector = list[float]


def cosine(a: Vector, b: Vector) -> float:
    dot = sum(x * y for x, y in zip(a, b))
    norm = math.sqrt(sum(x * x for x in a)) * math.sqrt(sum(y * y for y in b))
    return dot / norm if norm else 0.0


@dataclass
class Entry:
    vector: Vector
    answer: str
    created: float


class SemanticCache:
    def __init__(self, embed: Callable[[str], Vector], threshold: float = 0.95,
                 ttl_s: float = 3600.0) -> None:
        self.embed = embed
        self.threshold = threshold
        self.ttl_s = ttl_s
        self.entries: dict[str, list[Entry]] = {}  # scope key -> entries

    def lookup(self, scope: str, question: str) -> str | None:
        q, now = self.embed(question), time.time()
        best, best_sim = None, -1.0
        for e in self.entries.get(scope, []):  # use an ANN index in production
            if now - e.created > self.ttl_s:
                continue
            sim = cosine(q, e.vector)
            if sim > best_sim:
                best, best_sim = e, sim
        return best.answer if best and best_sim >= self.threshold else None

    def store(self, scope: str, question: str, answer: str) -> None:
        entry = Entry(self.embed(question), answer, time.time())
        self.entries.setdefault(scope, []).append(entry)


def toy_embed(text: str) -> Vector:  # stand-in for a real embedding model
    vocab = ["refund", "policy", "return", "days", "shipping", "cancel", "not"]
    words = text.lower().replace("?", "").split()
    return [float(words.count(w)) for w in vocab]


cache = SemanticCache(toy_embed, threshold=0.9)
scope = "tenant-42|kb-v17|prompt-v3"  # tenant, content version, prompt version
cache.store(scope, "What is the refund policy?", "Refunds within 30 days.")
print(cache.lookup(scope, "refund policy?"))                # hit
print(cache.lookup(scope, "What is the shipping policy?"))  # None
print(cache.lookup("tenant-7|kb-v2|prompt-v3", "What is the refund policy?"))  # None
```

The scope string is the important design choice: it makes cross-tenant hits and stale-content hits impossible by construction. The threshold depends entirely on the embedding model; a value that is safe for one model is reckless for another.

### Provider-side prompt caching

During prefill the model computes internal state (the key-value cache, or KV cache) for every input token. Many providers can keep that state for a **prefix** of the prompt and reuse it when a later request starts with exactly the same tokens. Cached tokens are billed at a discount and skip most of the prefill work, so time to first token drops too.

To benefit:

- **Order the prompt from most static to most dynamic:** tool definitions and system prompt, then long shared documents, then conversation history, then the new message.
- **Keep the prefix byte-identical.** A timestamp, request ID or reordered tool list at the top changes the prefix and turns every request into a miss.
- **Know the rules of your provider.** Some cache automatically, some need explicit cache markers; there is often a minimum prefix length; entries expire after minutes of inactivity; some charge extra to write the cache.
- **Measure the cached token count** returned in usage data. It is the only proof the cache is working.

This is different from a response cache: the model still generates a new answer each time. It is most valuable for long shared prefixes, such as a large manual many users ask about, or an agent loop that resends the same tools and history every step.

### Batching offline jobs

Work that nobody is waiting for, such as summarising a corpus, backfilling classifications, generating eval answers or re-embedding documents, should not use the interactive path:

- Many providers offer **batch APIs**: you upload many requests, results come back within hours, at a substantial discount (often around half price as of 2026; check your provider).
- Batch jobs use separate rate limits, so they do not starve live traffic.
- If you host models yourself, larger batches raise GPU throughput at the cost of per-request latency.

Design batch jobs to be idempotent and resumable, keyed by input ID, because some items will fail and need a retry.

### Streaming

**Streaming** sends tokens to the client as they are generated, usually over Server-Sent Events (a long-lived HTTP response carrying a stream of events). Total time is unchanged, but the user starts reading after the time to first token instead of waiting for the whole answer, which feels much faster.

Costs of streaming: output filters must work on partial text; structured output arrives as incomplete JSON; an error after half the answer is shown needs a clear in-stream error event; and you cannot transparently retry once tokens have reached the user.

### Parallel tool calls and parallel stages

When an agent needs several independent pieces of information, call the tools concurrently. Many models can request several tool calls in one turn. The same applies to pipeline stages: keyword and vector search can run in parallel.

```python
import asyncio


async def get_order(order_id: str) -> dict:
    await asyncio.sleep(0.3)  # pretend network call
    return {"order": order_id, "status": "shipped"}


async def get_shipping(order_id: str) -> dict:
    await asyncio.sleep(0.4)
    return {"order": order_id, "eta": "2 days"}


async def with_timeout(coro, seconds: float, fallback: dict) -> dict:
    try:
        return await asyncio.wait_for(coro, timeout=seconds)
    except asyncio.TimeoutError:
        return fallback


async def main() -> None:
    # Independent calls run together: about 0.4 s in total, not 0.7 s.
    order, shipping = await asyncio.gather(
        with_timeout(get_order("A17"), 2.0, {"error": "order service timeout"}),
        with_timeout(get_shipping("A17"), 2.0, {"error": "shipping service timeout"}),
    )
    print(order, shipping)


asyncio.run(main())
```

Returning a structured error instead of raising lets the model explain the gap to the user ("I could not reach the shipping service") rather than failing the whole turn.

### Timeouts and fallbacks

- **Use several timeouts:** one for time to first token (catches a stuck queue quickly), one for the gap between tokens (catches a stalled stream), and an overall ceiling.
- **Fallback chain:** another region or provider for the same model class, then a different model, then a degraded mode, such as showing the most relevant documents with no generated answer.
- **Retry carefully:** retry rate-limit errors and server errors with exponential backoff and jitter (random spread so clients do not retry in lockstep), honour any retry-after hint, and cap retries with a budget. Do not retry invalid requests.
- **Hedged requests** (sending a second copy if the first is slow) cut tail latency but can double cost. Use them only for short, cheap calls.
- **Test the fallback path** with the eval set. A fallback model that answers worse is a fallback you need to know about.

## Trade-offs

| Technique | Saves | Risk |
|---|---|---|
| Fewer retrieved chunks | Input cost, prefill time | Lower recall if cut too far |
| History summarisation | Input cost on long chats | Lost details from early turns |
| Model routing or cascade | Cost, often latency | Quality drop on misrouted hard requests |
| Exact-match cache | Full call cost and latency | Stale answers if keys miss a version |
| Semantic cache | Full call on paraphrases | Wrong hits, cross-user leakage if badly scoped |
| Provider prompt caching | Input cost and TTFT on shared prefixes | Little, if prompt order is disciplined |
| Batch APIs | Cost on offline work | Hours of delay |
| Streaming | Perceived latency | Harder filtering and error handling |
| Hedged requests | Tail latency | Extra cost |

## Common mistakes

- Estimating cost from output tokens only and ignoring a prompt that is ten times longer.
- Putting a timestamp or request ID at the top of the prompt, defeating prompt caching.
- A semantic cache with one global namespace, serving one tenant's answer to another.
- Caching personalised or time-sensitive answers.
- Optimising the vector database by 20 ms while the model takes 8 s to generate.
- Routing to a cheap model without measuring quality on the hard slice.
- Retrying failed calls without a budget, multiplying cost during a provider outage.
- No maximum output length, so a rare runaway answer costs a hundred times the average.

## Interview angle

Open with numbers: "Let me estimate tokens per request and requests per day first, because that drives both cost and latency." Then name the levers: trim context, route by difficulty, cache at three levels, stream, batch offline work.

Likely follow-ups:

- **Why is generation slow even on a fast GPU?** Output tokens are produced one at a time, each depending on the previous one, so time scales with output length.
- **How does a semantic cache go wrong?** It returns an answer for a question that is similar in wording but different in meaning or context. Scope by tenant and content version, use a high tuned threshold, and never cache personal answers.
- **What is prompt caching and how do you benefit?** The provider reuses prefill work for an identical prompt prefix. Put static content first and keep it byte-identical.
- **How would you cut cost by half without hurting quality?** Measure where tokens go, rerank and send fewer chunks, summarise history, cache the static prefix, then route easy traffic to a smaller model, checking each step against the eval set.
- **What happens when the provider is down?** Timeouts fire, retries are capped, the gateway falls back to another provider or model, and the product degrades to showing sources without a generated answer.

## Related notes

- [LLM fundamentals for engineers](01-llm-fundamentals-for-engineers.md)
- [LLM serving and inference](06-llm-serving-and-inference.md)
- [RAG systems](04-rag-systems.md)
- [Evaluation and observability](07-evaluation-and-observability.md)
- [LLM gateway and production architecture](10-llm-gateway-and-production-architecture.md)
- [Caching and CDNs](../01-fundamentals/05-caching-and-cdns.md)
- [Back-of-the-envelope estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md)
- [Reliability patterns](../01-fundamentals/11-reliability-patterns.md)
