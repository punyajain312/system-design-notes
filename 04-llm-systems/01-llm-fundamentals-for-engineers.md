# LLM fundamentals for engineers

> A large language model (LLM) is a function that takes a sequence of tokens and returns a probability distribution over the next token. Everything else, from chat to agents, is software built around calling that function in a loop.

## Why it matters

You do not need to know how to train a model to build good systems on top of one, but you do need an accurate mental model of what it does. Most production surprises come from misunderstanding the basics:

- Bills and limits are counted in **tokens**, not characters or words, so cost estimates based on word counts are off.
- Latency depends mostly on **how many tokens the model writes**, not how many it reads, so "just make the prompt shorter" often does little.
- Setting temperature to 0 does **not** make output fully deterministic, so tests that compare exact strings break.
- The model has **no memory between calls**. Your application resends the conversation every time.
- The model produces **plausible text**, not verified facts. Hallucination is a property of the mechanism, not a bug that will be patched away.

This note covers those mechanics. Later notes build on them: prompting, retrieval, agents and serving.

## Tokens and tokenization

### What a token is

A **token** is the unit the model reads and writes. It is usually a piece of a word: a common word may be one token, a rare word may be split into three or four, and punctuation and spaces are tokens or parts of tokens.

Text is converted to tokens by a **tokenizer**, a fixed algorithm and vocabulary shipped with the model. Most modern tokenizers use a variant of **byte-pair encoding (BPE)**: start from bytes, then repeatedly merge the most frequent adjacent pairs seen in training data into new vocabulary entries. Vocabulary sizes range from tens of thousands to a few hundred thousand entries.

The model never sees letters. It sees integer token IDs, such as `[9906, 1917, 0]`.

### Rules of thumb (estimates)

| Content | Rough ratio |
|---|---|
| English prose | about 4 characters per token, or about 0.75 words per token |
| Source code | more tokens per character than prose (whitespace, symbols, identifiers) |
| Many non-English languages | often 1.5x to 3x more tokens than English for the same meaning |
| Numbers, IDs, hashes | split unpredictably, often several tokens each |

These ratios vary by tokenizer. When cost matters, count with the model's real tokenizer rather than guessing.

### Why tokens explain odd behaviour

- **Character tasks are hard.** Counting letters in a word, reversing a string or checking exact spelling is awkward because the model sees chunks, not characters.
- **Arithmetic is fragile.** A number like `48213` may be split as `482` + `13`, so digit-level operations are not natural. Use a tool (a calculator or code) for arithmetic.
- **Cost differs by language.** The same support answer in some languages costs noticeably more tokens than in English.

### Why cost and limits are in tokens

The compute cost of running a model scales with the number of tokens processed, so providers price per token and enforce limits per token. Most APIs price **input tokens** (what you send) and **output tokens** (what the model writes) separately, and output tokens usually cost several times more, because each one needs its own sequential forward pass (see [LLM serving and inference](06-llm-serving-and-inference.md)). Many providers also discount input tokens that hit a prompt cache (see [Cost, latency and caching](09-cost-latency-and-caching.md)).

## The context window

The **context window** is the maximum number of tokens the model can consider in one call: system instructions, conversation history, retrieved documents, tool results and the output it is generating all share this budget. Most APIs also cap output length separately, at a much smaller number than the full window.

As of 2026, typical context windows range from tens of thousands to over a million tokens. Three things to remember:

1. **Bigger is not free.** Every token you send costs money and adds to time-to-first-token. Attention over long inputs also costs memory on the server.
2. **Bigger is not perfectly used.** Models tend to use information at the start and end of a long context more reliably than information buried in the middle. Retrieval quality still matters (see [RAG systems](04-rag-systems.md)).
3. **The API is stateless.** In a chat, each new turn resends the whole history. A 40-turn conversation re-reads turn 1 forty times, so cumulative cost grows roughly with the square of conversation length unless you trim, summarise or cache.

## Next-token prediction

An LLM is **autoregressive**: it generates one token at a time, and each new token becomes part of the input for the next step.

```mermaid
flowchart LR
    A["Prompt tokens"] --> B["Model forward pass"]
    B --> C["Scores (logits) for every token in the vocabulary"]
    C --> D["Sampler (temperature, top-p, top-k)"]
    D --> E["Chosen token"]
    E --> F{"Stop token, stop sequence or length limit?"}
    F -->|"No"| G["Append token to sequence"]
    G --> B
    F -->|"Yes"| H["Return output"]
```

At each step the model outputs a **logit** (an unnormalised score) for every token in the vocabulary. A **softmax** turns logits into probabilities that sum to 1. A **sampler** then picks one token. The model has no plan beyond what is implied by the tokens so far; it commits to each token and cannot take one back.

## Sampling controls

| Parameter | What it does | Typical use |
|---|---|---|
| Temperature | Divides logits before softmax. Below 1 sharpens the distribution (more predictable), above 1 flattens it (more varied). 0 usually means greedy: always take the top token. | Low for extraction, classification, code. Moderate for writing and brainstorming. |
| Top-k | Keep only the k most likely tokens, then sample among them. | Cuts off the long tail of unlikely tokens. |
| Top-p (nucleus) | Keep the smallest set of top tokens whose probabilities add up to at least p, then sample. | Adapts to confidence: few candidates when the model is sure, more when it is not. |
| Stop sequences | Strings that end generation when produced. | Stop after one answer, one JSON object or one turn. |
| Max output tokens | Hard cap on generated length. | Bounds cost and latency. Output is cut mid-sentence if hit. |

Usually you tune temperature or top-p, not both aggressively. Some reasoning-focused models fix or ignore some of these parameters.

Here is a small, runnable sampler that shows how the controls combine:

```python
import math
import random


def sample_next(logits: dict[str, float], temperature: float = 1.0,
                top_k: int | None = None, top_p: float | None = None,
                rng: random.Random | None = None) -> str:
    """Pick the next token from raw logits, the way a decoding loop does."""
    rng = rng or random.Random()
    if temperature == 0:
        return max(logits, key=logits.get)  # greedy decoding
    scaled = {tok: score / temperature for tok, score in logits.items()}
    peak = max(scaled.values())  # subtract the max for numerical stability
    exps = {tok: math.exp(v - peak) for tok, v in scaled.items()}
    total = sum(exps.values())
    probs = sorted(((tok, e / total) for tok, e in exps.items()),
                   key=lambda pair: pair[1], reverse=True)
    if top_k is not None:
        probs = probs[:top_k]
    if top_p is not None:
        kept, cumulative = [], 0.0
        for tok, p in probs:
            kept.append((tok, p))
            cumulative += p
            if cumulative >= top_p:
                break
        probs = kept
    tokens, weights = zip(*probs)
    return rng.choices(tokens, weights=weights)[0]  # choices renormalises


logits = {"Paris": 9.1, "Lyon": 6.0, "France": 5.2, "the": 3.3}
print(sample_next(logits, temperature=0))                  # Paris
print(sample_next(logits, temperature=1.5, top_p=0.95, rng=random.Random(7)))
```

## Determinism and its limits

Temperature 0 makes the sampler deterministic, but the **logits themselves** can vary slightly between runs:

- **Floating-point arithmetic is not associative.** GPU kernels sum numbers in different orders depending on batch size and which other requests share the batch. Tiny differences can flip a near-tie between two tokens, and from that point the outputs diverge.
- **Mixture-of-experts routing** (where each token is sent to a subset of sub-networks) can change with batch composition on some serving stacks.
- **Providers update models.** An alias like "latest" can point to a new version next month.

What to do:

- Pin explicit model versions in production.
- Use a `seed` parameter if the provider offers one, but treat it as best-effort.
- Cache responses when you truly need identical answers for identical inputs.
- Write tests and evaluations that check **properties** (valid JSON, correct label, cites a source) rather than exact strings. See [Evaluation and observability](07-evaluation-and-observability.md).

## Messages and roles

Chat APIs take a list of **messages**, each with a role:

| Role | Who writes it | Purpose |
|---|---|---|
| System (or developer) | You, the application | Standing instructions: persona, rules, output format, tools available |
| User | The end user (or your code acting for them) | The request |
| Assistant | The model | Its previous replies, which you send back for context |
| Tool | Your code | Results of tool calls the model asked for (see [Agents, tools and MCP](05-agents-tools-and-mcp.md)) |

Under the hood, a **chat template** flattens these messages into one token sequence with special marker tokens between turns. The model was trained to treat system text as higher priority, but that is a learned tendency, **not a security boundary**. A user message, or a document you paste in, can still contain instructions the model follows. See [Guardrails and safety](08-guardrails-and-safety.md).

## Latency: time to first token plus tokens per second

Two numbers describe LLM latency:

- **Time to first token (TTFT):** queueing plus network plus **prefill**, the phase where the server processes all input tokens in parallel. It grows with prompt length.
- **Output speed (tokens per second, or its inverse, time per output token):** the **decode** phase generates tokens one at a time, so this rate is roughly constant per request.

A first-order estimate:

```
total latency ≈ TTFT + (output tokens / output tokens per second)
```

### Worked estimate

Assumptions (illustrative, not benchmarks): a 3,000-token prompt, a TTFT of 0.6 s, and a decode speed of 60 tokens per second.

| Scenario | Output tokens | Estimate |
|---|---|---|
| Short answer | 300 | 0.6 + 300 / 60 = **5.6 s** |
| Half-length answer | 150 | 0.6 + 150 / 60 = **3.1 s** |
| Half-length prompt, same answer | 300 | about 0.3 + 300 / 60 = **5.3 s** |
| Reasoning model that thinks 2,000 tokens first | 2,300 | 0.6 + 2,300 / 60 ≈ **39 s** |

The lesson: **output length dominates**. Cutting the prompt in half saved about 0.3 s, while cutting the answer in half saved 2.5 s. Hidden "thinking" tokens from reasoning models count as output tokens for latency and usually for cost too.

### Streaming

**Streaming** sends each token to the client as soon as it is generated, typically over server-sent events. Total time is unchanged, but the user sees text after TTFT instead of after the full generation, which changes perceived latency from seconds to well under a second. Stream anything a human reads. Do not bother for machine-consumed output that must be complete before it can be parsed, unless you parse incrementally. Mechanics are in [LLM serving and inference](06-llm-serving-and-inference.md).

## How models are trained (just enough)

```mermaid
flowchart LR
    A["Pretraining on huge text and code corpus"] --> B["Base model: continues text"]
    B --> C["Instruction tuning on prompt and response pairs"]
    C --> D["Preference tuning from human or AI comparisons"]
    D --> E["Optional RL on verifiable tasks for reasoning"]
    E --> F["Chat or reasoning model you call via API"]
```

- **Pretraining.** The model learns to predict the next token over trillions of tokens of text and code. This is where it picks up grammar, facts, coding patterns and reasoning habits. The result is a **base model** that continues text; asked a question, it might continue with three more questions.
- **Instruction tuning (supervised fine-tuning, SFT).** Training on curated examples of prompts and good responses teaches the chat format and the habit of following instructions.
- **Preference tuning.** People (or other models) compare pairs of responses. **RLHF** (reinforcement learning from human feedback) trains a reward model on those comparisons and then optimises the LLM against it. Methods like **DPO** (direct preference optimisation) learn from the comparisons directly without a separate reward model. This shapes helpfulness, tone and refusals.
- **Reinforcement learning on verifiable tasks.** Training on problems with checkable answers (maths, code with tests) rewards long chains of intermediate reasoning. This produced **reasoning models**, which generate thinking tokens before answering: better on hard multi-step problems, slower and more expensive per answer.

The training data has a **knowledge cutoff**. The model knows nothing after it unless you supply the information in the prompt.

## Prompting vs RAG vs fine-tuning

Three ways to make a model do what you need:

- **Prompting:** put instructions and examples in the request.
- **RAG (retrieval-augmented generation):** fetch relevant documents at request time and put them in the prompt.
- **Fine-tuning:** further train the model's weights on your examples.

| Need | Prompting | RAG | Fine-tuning |
|---|---|---|---|
| Use private or fast-changing knowledge | Only if it fits in the prompt | Best fit | Poor: facts are absorbed unreliably and go stale |
| Cite sources | Only for pasted text | Natural (chunks have IDs) | No |
| Consistent style, tone or format | Usually enough | Not the point | Strong, if prompting falls short |
| Narrow, repetitive task at high volume | Works, but long prompts cost per call | Not the point | Can let a smaller, cheaper model match a larger one |
| Time to first version | Hours | Days | Weeks (needs data, training, evaluation) |
| Update when things change | Edit the prompt | Re-index documents | Retrain |
| Data you need | A few examples | The documents | Hundreds to thousands of good labelled examples |

A sensible default order: **start with prompting, add RAG when the model needs knowledge it does not have, and fine-tune only when you need behaviour that prompting cannot reliably produce** or you need to cut cost at volume. The three combine: a fine-tuned model can still use RAG.

## Hallucination

A **hallucination** is fluent, confident output that is false or unsupported: an invented citation, a made-up API parameter, a wrong date.

### Why it happens

- **The objective is plausibility, not truth.** Pretraining rewards text that looks like the training data. A fake citation looks like a real one.
- **There is no lookup with provenance.** Facts are stored diffusely in weights. Rare facts are stored weakly, and the model cannot reliably tell what it knows from what it is guessing.
- **Training and evaluation often reward guessing.** If a confident guess scores better than "I don't know" on benchmarks or with raters, the model learns to guess.
- **Prompts create pressure.** Ask for five references and you may get five, whether or not five exist.
- **Knowledge goes stale.** After the cutoff, the model fills gaps with what used to be true.

### What reduces it

- Ground answers in retrieved sources, and instruct the model to answer only from them and say when they do not contain the answer (see [RAG systems](04-rag-systems.md)).
- Make abstaining an acceptable output, and test for it.
- Verify mechanically where you can: check that cited chunk IDs exist, that quoted text appears in the source, that generated code compiles.
- Use tools for things models are bad at: arithmetic, dates, live data.
- Lower temperature for factual tasks. It helps a little but does not fix the cause.
- Measure the hallucination rate on a test set ([Evaluation and observability](07-evaluation-and-observability.md)).

## Multimodality, briefly

Many current models accept images, and some accept audio, video or documents such as PDFs. A common design splits an image into patches, runs them through a vision encoder, and inserts the resulting vectors into the same sequence as text tokens. Practical consequences:

- **Images cost tokens**, often scaling with resolution. Downscale when fine detail does not matter.
- **Weak spots remain:** tiny text, precise counting, exact spatial relationships and dense charts.
- **Output modalities vary.** Some models generate images or speech; many produce only text. For document pipelines, page images sent straight to a vision-capable model can replace fragile text extraction, at a higher token cost.

## Trade-offs

| Decision | Option A | Option B |
|---|---|---|
| Model size | Larger: better on hard tasks, slower, pricier | Smaller: fast and cheap, fine for classification and extraction |
| Reasoning mode | On: better multi-step accuracy, many more output tokens | Off: low latency, enough for simple tasks |
| Temperature | Low: repeatable, can be repetitive | Higher: varied, more likely to drift or invent |
| Context strategy | Send everything: simple, costly, middle content underused | Retrieve selectively: cheaper and sharper, can miss things |
| Streaming | On: fast perceived latency, more complex client | Off: simpler, user waits for the whole answer |

## Common mistakes

- Estimating cost from word counts, or forgetting that output tokens cost more than input tokens.
- Assuming the model remembers earlier calls. It only sees what you send.
- Treating temperature 0 as a determinism guarantee and writing exact-match tests.
- Asking the model to do arithmetic, count characters or recall exact recent facts instead of giving it a tool or the data.
- Putting more and more documents into a long context window instead of retrieving the few that matter.
- Using fine-tuning to teach facts that change.
- Treating the system prompt as a security boundary.
- Ignoring hidden reasoning tokens when estimating latency and cost.

## Interview angle

Bring this up when an interviewer asks you to add "an AI feature" to a design. Show that you size it in tokens, estimate latency as TTFT plus decode time, and choose between prompting, RAG and fine-tuning deliberately.

Likely follow-ups:

- **Why does the response take 10 seconds when the prompt is small?** Latency is dominated by output tokens. At an assumed 50 tokens per second, 500 output tokens alone take 10 s. Shorten outputs, stream, or use a faster model.
- **Why do we get different answers at temperature 0?** Floating-point differences across batches can flip near-ties, and model versions change. Pin versions, cache, and test properties.
- **When would you fine-tune instead of using RAG?** For behaviour (format, style, a narrow task at volume), not for knowledge that changes or needs citations.
- **How would you reduce hallucinations in a Q&A feature?** Ground in retrieved sources, allow "I don't know", verify citations, and measure on a labelled test set.
- **How do you estimate monthly cost?** Requests per month times (input tokens times input price plus output tokens times output price), minus cache discounts, with a margin for retries. See [Cost, latency and caching](09-cost-latency-and-caching.md).

## Related notes

- [Prompting and structured output](02-prompting-and-structured-output.md)
- [Embeddings and vector search](03-embeddings-and-vector-search.md)
- [RAG systems](04-rag-systems.md)
- [Agents, tools and MCP](05-agents-tools-and-mcp.md)
- [LLM serving and inference](06-llm-serving-and-inference.md)
- [Cost, latency and caching](09-cost-latency-and-caching.md)
- [Back-of-the-envelope estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md)
- [Glossary](../05-cheatsheets/glossary.md)

## Further reading

- "Attention Is All You Need", Vaswani et al.
- "Language Models are Few-Shot Learners", Brown et al.
- "Training language models to follow instructions with human feedback", Ouyang et al.
- "Direct Preference Optimization: Your Language Model is Secretly a Reward Model", Rafailov et al.
