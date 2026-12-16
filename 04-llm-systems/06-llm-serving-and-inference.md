# LLM serving and inference

> Serving an LLM means running two very different phases on GPUs: prefill, which reads the whole prompt in parallel and is limited by compute, and decode, which writes one token at a time and is limited by memory bandwidth. Nearly every serving optimisation (KV caching, continuous batching, paged attention, quantisation, speculative decoding) attacks one of those two limits.

## Why it matters

Whether you self-host a model or call an API, inference mechanics explain the numbers you see: why the first token takes longer than the rest, why output tokens cost more than input tokens, why throughput rises with load until it falls off a cliff, and why a model that "fits" on a GPU can still serve only a handful of users. If you self-host, these mechanics decide your hardware bill. If you use an API, they explain its pricing, rate limits and latency behaviour, and help you design around them.

## What happens during one request

A **transformer** model is a stack of identical **layers**. Each layer has an **attention** block, which lets every token look at earlier tokens, and a feed-forward block. To process a token, its vector passes through every layer, which means multiplying it by every weight matrix in the model.

### Prefill

The server runs the entire prompt through the model in **one parallel pass**. Thousands of tokens are processed together as large matrix multiplications, which keeps the GPU's arithmetic units busy: prefill is **compute-bound**. It produces two things: the first output token, and the **KV cache** for every prompt token (explained below). Prefill time drives **time to first token (TTFT)**.

Rough cost: a forward pass costs about 2 floating-point operations (FLOPs) per model parameter per token, ignoring the attention term, which grows with context length.

Worked estimate. Assumptions: a 70-billion-parameter dense model, a 3,000-token prompt, and two GPUs delivering an effective 800 TFLOP/s together (well below their peak).

```
prefill FLOPs ≈ 2 × 70e9 × 3,000 = 4.2e14
prefill time  ≈ 4.2e14 / 8e14 per second ≈ 0.5 s
```

### Decode

Then the model generates output **one token per step**. Each step pushes just one new token per sequence through every layer. The arithmetic is small, but the GPU must still **read every weight from memory** for each step, plus the KV cache of the sequence. Decode is therefore **memory-bandwidth-bound**, and it determines tokens per second.

## The KV cache

In attention, each token produces three vectors per layer: a **query**, a **key** and a **value**. A new token's query is compared with the keys of all earlier tokens, and the results weight their values. Keys and values of earlier tokens never change, so instead of recomputing them at every step the server stores them: that store is the **KV cache**. Without it, generating token 1,000 would mean reprocessing the previous 999.

### Memory math

```
KV bytes per token = 2 (key and value) × layers × KV heads × head dimension × bytes per value
```

Many current models use **grouped-query attention (GQA)**, where several query heads share one key-value head, which shrinks the cache.

Worked estimate. Assumptions: a hypothetical 70B-class model with 80 layers, 8 KV heads, head dimension 128, cache stored in 16-bit (2 bytes).

| Quantity | Calculation | Result |
|---|---|---|
| Per token | 2 × 80 × 8 × 128 × 2 | 327,680 bytes, about 320 KiB |
| One 4,096-token sequence | 327,680 × 4,096 | about 1.25 GiB |
| One 32,768-token sequence | 327,680 × 32,768 | about 10 GiB |
| Same model without GQA (64 KV heads) | 8 times larger | about 2.5 MiB per token |

The KV cache, not the weights, is usually what limits **how many requests a GPU can serve at once**, and long contexts consume it fast.

## Why decode is memory-bandwidth-bound

**Arithmetic intensity** is the number of operations a computation performs per byte it reads from memory. A modern data-centre GPU can do hundreds of floating-point operations in the time it takes to read one byte from its memory. Decode at batch size 1 does about 2 operations per 16-bit weight read, which is roughly 1 per byte. The arithmetic units sit idle waiting for memory.

Worked estimate. Assumptions: the 70B model stored in 8-bit weights (70 GB), split across two GPUs with an assumed 3 TB/s of memory bandwidth each (6 TB/s total), the KV cache from the table above.

| Batch | Bytes read per decode step | Step time (bytes / 6 TB/s) | Tokens per second |
|---|---|---|---|
| 1 sequence, short context | about 70 GB of weights | about 12 ms | about 85 for that one user |
| 32 sequences at 4,096 tokens each | 70 GB weights + 32 × 1.34 GB KV ≈ 113 GB | about 19 ms | about 1,700 in total, about 53 per user |

These are upper bounds that ignore compute time and overheads, but they show the key effect: **batching reuses each weight read across many sequences**, so total throughput rises far faster than per-user speed falls. At long contexts and large batches, reading the KV cache becomes as expensive as reading the weights.

## Batching

| Approach | How it works | Problem it solves or causes |
|---|---|---|
| No batching | One request at a time | GPU mostly idle during decode |
| Static batching | Collect N requests, run them together until all finish | Short requests wait for the longest one. Padding wastes compute. New arrivals wait for the next batch. |
| Dynamic batching | Like static, but form batches by size or timeout | Better for fixed-size work such as embeddings. Same tail problem for generation. |
| Continuous batching | Scheduler adds and removes sequences at every decode step | Finished sequences leave immediately and new ones join. Much higher throughput and lower queueing. |

**Continuous batching** (iteration-level scheduling) is standard in modern serving engines. Two refinements are common: **chunked prefill**, which splits a long prompt's prefill into pieces mixed with other requests' decode steps so one big prompt does not stall everyone's token stream, and **prefill-decode disaggregation**, which runs the two phases on separate GPU pools sized for their different bottlenecks.

## Paged attention

Early servers reserved one contiguous block of KV cache memory per request, sized for the maximum possible length. Most requests finish far shorter, so much of that memory sat reserved but unused (fragmentation), capping the batch size.

**Paged attention** borrows the idea of virtual memory pages from operating systems:

- The KV cache is split into small fixed-size **blocks**, for example 16 tokens each.
- Each sequence has a **block table** mapping its logical blocks to physical blocks anywhere in GPU memory.
- Blocks are allocated only as the sequence grows, so waste is limited to the last, partly filled block.
- Sequences with the same prefix (a shared system prompt, or several samples from one prompt) can **share physical blocks**, copying a block only when one sequence writes something different. This is what makes **prefix caching** cheap: requests with a cached prefix skip most of their prefill.
- When memory runs out, the scheduler can **preempt** a sequence by evicting its blocks, then recompute or swap them back later.

The result is more sequences per GPU, hence higher throughput, from the same hardware.

## Quantisation

**Quantisation** stores numbers in fewer bits. Since decode is bandwidth-bound, smaller weights mean fewer bytes per step, so faster decode and room for more KV cache.

| Format | Bytes per parameter | 70B weights | Typical quality impact |
|---|---|---|---|
| 16-bit float (fp16 or bf16) | 2 | about 140 GB | Baseline |
| 8-bit (int8 or fp8) | 1 | about 70 GB | Usually small with good calibration |
| 4-bit (int4 and similar) | about 0.5, plus scale factors | about 35 to 40 GB | Noticeable on some tasks, often reasoning, maths, code and long context |

Things to know:

- **Weight-only quantisation** shrinks memory and bandwidth. **Weight-and-activation quantisation** (for example fp8 on hardware that supports it) also speeds up the arithmetic, which helps prefill.
- **The KV cache can be quantised too**, often to 8 bits, which nearly doubles the number of tokens you can cache.
- **Post-training quantisation methods** calibrate on sample data to choose scales that minimise error. Quality depends on the method, not only the bit width.
- **Always evaluate on your task.** Average benchmark scores can hide large drops on the specific skill you need.

## Speculative decoding

Decode wastes compute because each step processes one token. **Speculative decoding** uses that spare compute:

1. A small, fast **draft** model (or extra prediction heads, or simple lookup of repeated text) proposes the next k tokens.
2. The large **target** model checks all k proposals in a **single forward pass**, which costs about the same as one decode step because it is bandwidth-bound.
3. Proposals are accepted from left to right while they agree with the target model. At the first disagreement, the target model's own token is used instead, so each verification step yields at least one token.

With the right acceptance rule, the output distribution is **exactly** the target model's: you get the same quality, faster. The speedup depends on how often the draft is right, which is high for predictable text (code, structured output, quoting from context) and lower for creative text. It helps most at small batch sizes, where the GPU has spare compute. At large batch sizes the spare compute is already in use.

## Parallelism across GPUs

When a model does not fit on one GPU, or you need more speed:

| Strategy | What is split | Notes |
|---|---|---|
| Tensor parallelism | Each layer's weight matrices, across GPUs | GPUs exchange results inside every layer, so it needs a very fast interconnect. Usually within one server. Cuts per-token latency. |
| Pipeline parallelism | Groups of layers (stages) across GPUs or servers | Less communication, so it works across servers. Idle "bubbles" unless many requests keep stages busy. |
| Data parallelism (replicas) | Nothing. Full copies behind a load balancer. | The simplest way to scale throughput. |
| Expert parallelism | The experts of a mixture-of-experts model | Each token is routed to a few experts, which may live on different GPUs |

## GPU memory sizing

```
GPU memory needed ≈ weights + KV cache for all concurrent tokens + activations and runtime overhead
```

Worked estimate. Assumptions: two GPUs with 80 GB each (160 GB), 10 percent reserved for activations, runtime and fragmentation, the 70B model and its 320 KiB-per-token KV cache from above, and requests of about 4,096 tokens.

| Weight format | Weights | Left for KV cache (144 GB minus weights) | Tokens cached | Concurrent 4K requests |
|---|---|---|---|---|
| 16-bit | 140 GB | 4 GB | about 12,000 | about 2 |
| 8-bit | 70 GB | 74 GB | about 226,000 | about 55 |
| 4-bit | 35 GB | 109 GB | about 333,000 | about 81 |

The 16-bit model "fits", but serves almost nobody. Quantisation here is about capacity, not only cost.

```python
def kv_bytes_per_token(layers: int, kv_heads: int, head_dim: int,
                       bytes_per_value: float = 2) -> float:
    return 2 * layers * kv_heads * head_dim * bytes_per_value


def max_cached_tokens(gpus: int, gb_per_gpu: float, params_billion: float,
                      bytes_per_param: float, kv_per_token: float,
                      overhead: float = 0.10) -> int:
    usable = gpus * gb_per_gpu * 1e9 * (1 - overhead)
    weights = params_billion * 1e9 * bytes_per_param
    return max(int((usable - weights) // kv_per_token), 0)


kv = kv_bytes_per_token(layers=80, kv_heads=8, head_dim=128)  # 327,680 bytes
for bytes_per_param in (2, 1, 0.5):
    tokens = max_cached_tokens(2, 80, 70, bytes_per_param, kv)
    print(f"{bytes_per_param} B/param: {tokens:,} tokens, {tokens // 4096} requests of 4K")
```

## Self-hosting versus an API

| Factor | Hosted API | Self-hosting open-weight models |
|---|---|---|
| Model quality | Access to the strongest proprietary models | Open models are strong but may trail the frontier on hard tasks |
| Time to start | Minutes | Weeks: hardware, serving engine, monitoring, on-call |
| Cost at low or spiky volume | Pay per token, nothing when idle | GPUs cost money while idle |
| Cost at high, steady volume | Can become the largest bill | Can be cheaper per token at high utilisation |
| Data control | Depends on provider terms and region | Data never leaves your infrastructure |
| Customisation | Limited fine-tuning options | Full control: fine-tunes, adapters, quantisation, custom decoding |
| Latency control | Shared capacity, rate limits | Tunable, but you own the tail latency |
| Operations | Provider's problem | Yours: drivers, failures, capacity, upgrades |

Many teams use both: an API for the hardest tasks and a self-hosted small model for high-volume simple ones such as classification, embedding or routing, behind one gateway (see [LLM gateway and production architecture](10-llm-gateway-and-production-architecture.md)).

## Autoscaling and cold starts

**Scale on the right signal.** CPU usage is meaningless and GPU utilisation is misleading for LLM servers. Better signals are queue depth or pending requests, KV cache utilisation, and TTFT at the 95th percentile against its target.

**Cold starts are slow.** Estimates for a new replica of the 70B example:

| Step | Rough time |
|---|---|
| Get a GPU node, if none is free | Seconds to many minutes, sometimes unavailable |
| Pull a container image of several GB | Tens of seconds |
| Load 70 GB of weights at an assumed 2 GB/s from network storage | About 35 s |
| Warm-up (kernel compilation, graph capture, test requests) | Seconds to a few minutes |

Mitigations: keep a minimum number of warm replicas, cache weights on local NVMe disks, pre-pull images onto nodes, scale up early on leading indicators such as queue growth, and shed or queue load gracefully rather than letting latency explode. Scale-to-zero suits internal tools that can tolerate a slow first request, not user-facing chat.

## Streaming over server-sent events

**Server-sent events (SSE)** is a simple HTTP format for one-way streaming: the server responds with content type `text/event-stream` and writes events as lines starting with `data:`, each event ending with a blank line. It suits token streaming because traffic only flows from server to client and it passes through standard HTTP infrastructure. Browser clients usually read it with a streaming `fetch` on a POST request.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API gateway
    participant S as Inference server
    participant E as Scheduler and GPU
    C->>G: POST chat request with stream true
    G->>G: Authenticate, rate limit, pick model route
    G->>S: Forward request
    S->>E: Tokenise and enqueue
    E->>E: Prefill prompt, build KV cache
    E-->>S: First token
    S-->>G: data event with first token
    G-->>C: data event with first token, TTFT ends here
    loop Each decode step, batched with other requests
        E-->>S: Next token
        S-->>C: data event with token, via gateway
    end
    E-->>S: Stop token or length limit
    S-->>C: Final event with finish reason and token usage
    Note over C,E: If the client disconnects, cancel the request and free its KV cache blocks
```

```python
import json
from typing import Iterable, Iterator


def sse_event(data: dict, event: str | None = None) -> str:
    """Format one server-sent event. json.dumps never emits raw newlines."""
    lines = [f"event: {event}"] if event else []
    lines.append(f"data: {json.dumps(data)}")
    return "\n".join(lines) + "\n\n"


def stream_tokens(tokens: Iterable[str]) -> Iterator[str]:
    count = 0
    for count, token in enumerate(tokens, start=1):
        yield sse_event({"delta": token})
    yield sse_event({"finish_reason": "stop", "output_tokens": count}, event="done")


for chunk in stream_tokens(["Hel", "lo", " world"]):
    print(chunk, end="")
```

Production details:

- **Disable proxy buffering** for the stream, or a reverse proxy will hold tokens and deliver them all at the end.
- **Send heartbeats** (an SSE comment line starting with a colon) to keep idle connections from timing out during long thinking phases.
- **Cancel on disconnect.** A user closing the tab should stop generation, otherwise the GPU keeps working for nobody.
- **Errors after the first byte** cannot change the HTTP status code, which is already 200. Send an explicit error event.
- **Usage arrives at the end.** Record token counts from the final event for billing and metrics.

## Trade-offs

| Lever | Gain | Cost |
|---|---|---|
| Larger batch | Much higher throughput, lower cost per token | Slower tokens per user, more KV memory |
| Quantisation | More capacity, faster decode | Possible quality loss, must be evaluated |
| Speculative decoding | Lower latency at small batch, same output distribution | Draft model memory and complexity, less gain under heavy load |
| Tensor parallelism | Lower latency, fits bigger models | Interconnect cost, more GPUs per replica |
| Warm replicas | No cold starts | Paying for idle GPUs |
| Long context support | Bigger inputs | KV cache memory per request, fewer concurrent users |

## Common mistakes

- Sizing GPUs by weight size alone and forgetting the KV cache.
- Autoscaling on CPU or GPU utilisation instead of queue depth and latency.
- Benchmarking with a single request and extrapolating, or with uniform prompt lengths that do not match production.
- Quantising to 4 bits and checking only a general benchmark, not the task that matters.
- Ignoring client disconnects, so abandoned generations keep consuming GPU time.
- A proxy or load balancer buffering the SSE stream.
- Promising per-user tokens per second measured at batch size 1, then running at batch 64.
- Self-hosting for cost reasons at low, spiky volume where per-token APIs are cheaper.

## Interview angle

Explain the two phases first, then reason with numbers: "decode is bandwidth-bound, so per-step time is roughly bytes read divided by memory bandwidth, and batching amortises the weight read." Size memory with weights plus KV cache, and name the metrics: TTFT, time per output token, throughput and goodput (requests that met their latency target).

Likely follow-ups:

- **Why are output tokens more expensive than input tokens?** Input tokens are processed in one parallel, compute-efficient prefill. Each output token needs its own sequential, bandwidth-bound decode step.
- **What limits concurrency on one GPU?** KV cache memory. Each active token holds keys and values for every layer, so long contexts reduce the number of simultaneous requests.
- **What does continuous batching change?** Requests join and leave at every decode step, so the GPU stays full and short requests do not wait for long ones.
- **Does speculative decoding change outputs?** With the standard acceptance rule, no: the output distribution matches the target model's. It only changes speed.
- **When would you self-host?** High, steady volume, strict data residency, or a need for custom models, and only with the team to operate GPUs.

## Related notes

- [LLM fundamentals for engineers](01-llm-fundamentals-for-engineers.md)
- [Cost, latency and caching](09-cost-latency-and-caching.md)
- [LLM gateway and production architecture](10-llm-gateway-and-production-architecture.md)
- [Evaluation and observability](07-evaluation-and-observability.md)
- [Load balancing and scaling](../01-fundamentals/04-load-balancing-and-scaling.md)
- [Networking, APIs and protocols](../01-fundamentals/03-networking-apis-and-protocols.md)
- [Back-of-the-envelope estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md)

## Further reading

- "Efficient Memory Management for Large Language Model Serving with PagedAttention", Kwon et al.
- "Orca: A Distributed Serving System for Transformer-Based Generative Models", Yu et al.
- "Fast Inference from Transformers via Speculative Decoding", Leviathan, Kalman and Matias
- "GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints", Ainslie et al.
- "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism", Shoeybi et al.
