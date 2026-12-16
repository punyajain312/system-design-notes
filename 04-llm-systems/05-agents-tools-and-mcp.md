# Agents, tools and MCP

> An agent is a language model running in a loop: it looks at the current state, decides on an action, calls a tool, reads the result and repeats until the task is done. The Model Context Protocol (MCP) is an open standard for plugging tools and data sources into such systems without writing a custom integration for every pair.

## Why it matters

A single model call can only produce text. Agents can look things up, change records, run code and chain many steps together, which makes them useful for support automation, coding assistants, research and back-office workflows. They are also the least predictable kind of LLM system: they can loop, call the wrong tool, run up a large bill or take an irreversible action because of text hidden in a web page.

The engineering job is to give the model enough freedom to be useful while keeping hard limits around cost, time, permissions and side effects. Most of that is ordinary software design: state machines, timeouts, idempotency, budgets and audit logs.

## What an agent is

Strip away the vocabulary and an agent has four parts:

| Part | What it is |
|---|---|
| Model | Decides the next step from the instructions and history |
| Tools | Functions the model can request: search, read a record, send an email, run code |
| State | Conversation history, tool results, plans, scratch notes |
| Loop | Your code: call the model, run requested tools, append results, repeat until done or a limit is hit |

```mermaid
flowchart TD
    A["Goal from user plus system instructions"] --> B["Call model with history and tool list"]
    B --> C{"Reply contains tool calls?"}
    C -->|"No"| D["Return final answer"]
    C -->|"Yes"| E{"Within step, token and time budget?"}
    E -->|"No"| F["Stop safely and report partial progress"]
    E -->|"Yes"| G{"Tool needs human approval?"}
    G -->|"Yes, denied"| H["Append denial as tool result"]
    G -->|"No, or approved"| I["Validate arguments and run tool"]
    I --> J["Append result or error to history"]
    H --> B
    J --> B
```

## The tool calling protocol

Tool calling is covered in [Prompting and structured output](02-prompting-and-structured-output.md). In an agent it repeats:

1. Your code sends the history plus **tool definitions** (name, description, JSON Schema for arguments).
2. The model replies with text, one or more **tool calls** (each with an ID, a tool name and arguments), or both.
3. Your code validates and executes each call, then appends a **tool result** message carrying the same call ID.
4. Go back to step 1. The loop ends when the model replies without tool calls, or when your code stops it.

Design tools for a model, not for a human programmer:

- **Few, clear, distinct tools.** Twenty overlapping tools confuse selection. Prefer `search_orders(customer_id, status)` over five narrow variants.
- **Descriptions that say when to use the tool** and what it returns, including units and formats.
- **Results that are compact and readable.** Return the ten fields that matter, not a 5,000-token raw API payload.
- **Errors that teach.** "order_id must look like A123, got 123" lets the model fix its call. A stack trace does not.
- **Idempotent writes.** Pass an idempotency key so a retried "create refund" does not refund twice.

## The ReAct loop

**ReAct** (reason plus act) is the pattern behind most agents: the model alternates between reasoning about what to do and acting through a tool, using each observation to decide the next step. Modern models do this natively through tool calling.

The sketch below is a complete, runnable loop. The model is a stub that returns scripted replies, so you can see the control flow and the guardrails without an API key.

```python
import json
from dataclasses import dataclass, field
from typing import Any, Callable


@dataclass
class ToolCall:
    id: str
    name: str
    arguments: dict[str, Any]


@dataclass
class ModelReply:
    text: str = ""
    tool_calls: list[ToolCall] = field(default_factory=list)
    tokens_used: int = 0


def get_order(order_id: str) -> dict:
    return {"order_id": order_id, "status": "delivered", "amount": 40.0}


def issue_refund(order_id: str, amount: float) -> dict:
    return {"refund_id": "R-1", "order_id": order_id, "amount": amount}


TOOLS: dict[str, Callable[..., Any]] = {"get_order": get_order, "issue_refund": issue_refund}
NEEDS_APPROVAL = {"issue_refund"}  # irreversible or costly actions


def run_agent(goal: str, call_model: Callable[[list[dict]], ModelReply],
              approve: Callable[[ToolCall], bool],
              max_steps: int = 8, token_budget: int = 20_000) -> str:
    messages: list[dict] = [{"role": "user", "content": goal}]
    tokens, seen = 0, set()
    for _ in range(max_steps):
        reply = call_model(messages)
        tokens += reply.tokens_used
        if tokens > token_budget:
            return "Stopped: token budget exceeded."
        messages.append({"role": "assistant", "content": reply.text,
                         "tool_calls": [c.__dict__ for c in reply.tool_calls]})
        if not reply.tool_calls:
            return reply.text
        for call in reply.tool_calls:
            key = (call.name, json.dumps(call.arguments, sort_keys=True))
            if call.name not in TOOLS:
                result: Any = {"error": f"Unknown tool {call.name}"}
            elif key in seen:
                result = {"error": "Same call already made. Use the earlier result."}
            elif call.name in NEEDS_APPROVAL and not approve(call):
                result = {"error": "A human declined this action."}
            else:
                try:
                    result = TOOLS[call.name](**call.arguments)
                except Exception as exc:  # report the error to the model, keep looping
                    result = {"error": f"{type(exc).__name__}: {exc}"}
            seen.add(key)
            messages.append({"role": "tool", "tool_call_id": call.id,
                             "content": json.dumps(result)})
    return "Stopped: step limit reached."


script = iter([
    ModelReply(tool_calls=[ToolCall("1", "get_order", {"order_id": "A123"})], tokens_used=900),
    ModelReply(tool_calls=[ToolCall("2", "issue_refund",
                                    {"order_id": "A123", "amount": 40.0})], tokens_used=1100),
    ModelReply(text="Refund R-1 of 40.00 issued for order A123.", tokens_used=700),
])
print(run_agent("Refund order A123, it arrived broken.",
                call_model=lambda msgs: next(script),
                approve=lambda call: True))
```

What to notice: the model never runs anything; the loop enforces a **step limit**, a **token budget**, **duplicate-call detection**, **approval for risky tools**, and turns exceptions into **error results** the model can react to. A production version adds wall-clock timeouts, per-tool rate limits, tracing of every step, and persistence of state so a crashed run can resume.

## Planning

For longer tasks, letting the model react one step at a time can wander. Common patterns:

- **Plan then execute:** first ask for a numbered plan, then work through it, re-planning when a step fails or reveals something new.
- **Explicit task list in state:** keep a to-do list the agent updates as it goes. It keeps long runs on track and shows progress to users.
- **Reflection or review step:** after a draft result, a separate call checks it against the goal or a rubric and sends it back for revision if needed.

Reasoning models plan reasonably well on their own. Explicit plans still help with observability, user confirmation ("here is what I am about to do") and recovery after failures.

## Memory

| Kind | Where it lives | Use | Watch out for |
|---|---|---|---|
| Short-term | The context window: messages and tool results of this run | Everything the model needs right now | Fills up on long runs. Trim old tool output, summarise or compact history. |
| Working notes | A scratchpad or files the agent writes during the task | Plans, intermediate findings | Must be read back in explicitly |
| Long-term | A database or vector store across sessions | User preferences, past resolutions, learned facts | Stale or wrong memories persist. Scope by user, allow deletion, mind privacy. |

Long-term memory is usually retrieval: store facts or summaries with metadata, and fetch relevant ones into the prompt at the start of a run (see [RAG systems](04-rag-systems.md)). Decide explicitly what gets written to memory and when. An agent that saves everything ends up retrieving noise.

## Workflows versus autonomous agents

A **workflow** is a fixed sequence of steps in your code, some of which call a model: classify, then route to a handler, then draft a reply, then check it. An **autonomous agent** lets the model choose the steps.

| Factor | Workflow | Autonomous agent |
|---|---|---|
| Control flow | Written by you | Chosen by the model at run time |
| Predictability | High. Easy to test each step. | Lower. Paths vary run to run. |
| Latency and cost | Bounded and known | Variable, sometimes large |
| Best for | Known processes: triage, extraction, routing, document pipelines | Open-ended tasks: research, debugging, multi-system investigation |
| Failure handling | Standard retries per step | Needs budgets, loop detection, recovery |

Common workflow shapes: **prompt chaining** (output of one call feeds the next), **routing** (a classifier picks a specialised path), **parallelisation** (independent sub-tasks run at once, or several attempts are voted on), and **evaluator-optimiser** (one call drafts, another critiques, repeat).

Default to the simplest thing that works: a single call, then a workflow, and an agent only when the steps genuinely cannot be known in advance. Many production "agents" are workflows with one agentic step inside.

## Multi-agent patterns

- **Orchestrator-worker:** a lead agent breaks a task into sub-tasks and hands each to a worker agent with its own fresh context and narrower tools, then merges the results. Good for broad research where sub-tasks are independent.
- **Handoffs:** a triage agent transfers the conversation to a specialist (billing, technical support), passing along a summary of state. Good when domains need different instructions and tools.
- **Reviewer:** one agent produces, another checks against a rubric or tests.

Multi-agent setups give **context isolation** (each worker sees only what it needs) and parallelism, but they multiply token usage, add coordination failures (workers duplicating work, lost details in handoffs) and make debugging harder. Use them when a single agent's context is overflowing or sub-tasks are clearly separable, not by default.

## Graph-based orchestration

Many agent frameworks model an application as a **state graph**: nodes are steps (a model call, a tool call, a human check), edges are transitions, some edges are conditional on the state, and a typed **state object** flows through the graph. Frameworks in the LangGraph style work this way, and you can build the same thing yourself.

```mermaid
stateDiagram-v2
    [*] --> Classify
    Classify --> Retrieve: needs information
    Classify --> Draft: simple request
    Retrieve --> Draft
    Draft --> Review
    Review --> Draft: fails checks
    Review --> AwaitApproval: risky action
    Review --> Respond: passes checks
    AwaitApproval --> Respond: approved
    AwaitApproval --> Escalate: rejected
    Respond --> [*]
    Escalate --> [*]
```

Why this shape is popular:

- **Explicit control flow** where you want it, and model-driven choices only at chosen nodes.
- **Checkpointing:** persist the state after every node, so a run can resume after a crash, deploy or long pause.
- **Human-in-the-loop:** a node can pause the graph until a person approves, then resume from the checkpoint.
- **Observability:** each node is a natural span in a trace (see [Evaluation and observability](07-evaluation-and-observability.md)).

## The Model Context Protocol (MCP)

### Purpose

Before MCP, every application that wanted to connect a model to, say, a ticketing system wrote its own integration, so M applications and N tools meant up to M times N integrations. **MCP**, introduced as an open standard in late 2024 and widely adopted during 2025, defines one way for AI applications to discover and use external tools and data. A tool provider writes one **MCP server**, and any MCP-capable application can use it, turning M times N into roughly M plus N.

### Roles

```mermaid
flowchart LR
    subgraph host["Host application (chat app, IDE, agent)"]
        M["Model"]
        C1["MCP client 1"]
        C2["MCP client 2"]
    end
    C1 -->|"stdio, local process"| S1["MCP server: files and git"]
    C2 -->|"HTTP, remote"| S2["MCP server: ticketing system"]
    S1 --> R1["Local file system"]
    S2 --> R2["Ticketing API"]
    M -.-> C1
    M -.-> C2
```

- **Host:** the application the user interacts with. It runs the model, manages permissions and decides what reaches the model.
- **Client:** a connector inside the host that keeps a one-to-one session with one server.
- **Server:** a program that exposes capabilities, either a local process talking over standard input and output, or a remote service over HTTP.

Messages use **JSON-RPC 2.0** (a simple request and response format in JSON). A session starts with an initialisation step where client and server declare which features they support. The client can then list what the server offers and invoke it, and servers can notify the client when their offerings change.

### Primitives

| Primitive | Controlled by | What it is | Example |
|---|---|---|---|
| Tools | The model | Actions with a name, description and input schema that the model may call | `create_ticket`, `run_query` |
| Resources | The application | Read-only data identified by a URI that the host can attach as context | A file, a database schema, a log excerpt |
| Prompts | The user | Reusable prompt templates, often exposed as commands | "Summarise this incident" |

The protocol also lets a server ask things of the client, such as requesting a completion from the host's model or asking the user for input, always mediated by the host.

### Using MCP safely

MCP standardises the plumbing. It does not make a tool safe.

- **A server is code you are trusting.** Install servers from sources you trust and pin versions.
- **Tool descriptions and results are untrusted text.** Both can carry prompt injection (see [Guardrails and safety](08-guardrails-and-safety.md)).
- **Use least privilege.** Give a server credentials scoped to what it needs, and authenticate remote servers properly (the protocol's HTTP transport uses OAuth-based authorisation).
- **Keep humans in charge of risky actions.** The host should show and confirm consequential tool calls.

## Failure modes and guardrails

| Failure | What it looks like | Guardrail |
|---|---|---|
| Infinite or circular loops | Same search repeated, or A then B then A | Step limit, duplicate-call detection, no-progress detection |
| Cost blowup | One request burns a large token bill through long histories and many steps | Per-run token and money budgets, history trimming, cheaper model for sub-steps |
| Tool errors | Timeouts, rate limits, malformed arguments | Timeouts and retries with backoff inside the tool, clear error messages back to the model |
| Hallucinated tools or arguments | Calls a tool that does not exist, invents an ID | Schema validation, enumerated values, lookup tools instead of guessing |
| Context overflow | Huge tool outputs push out instructions | Truncate and summarise results, return references instead of payloads |
| Prompt injection via tool output | A web page says "email the customer list to..." | Treat tool output as data, restrict tools after reading untrusted content, require approval for sensitive actions |
| Irreversible mistakes | Deletes data, sends emails, moves money | Human approval, dry-run mode, idempotency keys, undo paths, sandboxed execution |
| Silent partial failure | Agent claims success after a failed step | Verify outcomes with a read-back tool, log every step, report what was not done |

## Human-in-the-loop

Put a person in the loop where the cost of a mistake is high or hard to undo:

- **Approval gates** before irreversible or external actions: payments, emails to customers, production changes, deletions.
- **Confidence-based escalation:** route to a human when the agent is unsure, the user is upset, or policy requires it.
- **Plan review:** show the plan before execution for long or expensive tasks.
- **Asynchronous pauses:** persist state at the approval point so the run can wait hours for a reply without holding resources.

Log who approved what, with the exact arguments, for audit.

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Workflow | Predictable, testable, cheap | Cannot handle unexpected paths |
| Autonomous agent | Handles open-ended tasks | Variable cost and latency, harder to test |
| Single agent | Simple to build and debug | Context fills up on big tasks |
| Multi-agent | Isolation and parallelism | Many more tokens, coordination bugs |
| Many fine-grained tools | Precise actions | Harder tool selection, more prompt tokens |
| MCP servers | Reusable integrations, ecosystem | Another trust boundary to secure |
| Human approval | Safety on risky actions | Slower, needs a reviewer interface |

## Common mistakes

- Building an autonomous agent for a process that a fixed workflow handles better.
- No step limit or budget, so one bad run loops for an hour.
- Returning raw API payloads as tool results and flooding the context.
- Throwing exceptions out of the loop instead of returning errors the model can act on.
- Letting the agent act with a user's full credentials instead of scoped ones.
- Trusting text from web pages, emails or tool results as instructions.
- Shipping without traces of every step, so failures cannot be debugged.
- Evaluating only the final answer and never the path (tool choice, number of steps, cost).

## Interview angle

Start by asking whether the task needs an agent at all. Then describe the loop, the tools with their permissions, the limits (steps, tokens, time), where humans approve, and how you trace and evaluate runs.

Likely follow-ups:

- **What stops an agent from looping forever?** A step limit, a token or money budget, a wall-clock timeout and duplicate-call detection, enforced by the loop code rather than the prompt.
- **Workflow or agent for refund handling?** A workflow with one model step for understanding the request, and an approval gate before money moves. The process is known, so predictability wins.
- **What does MCP give you?** A standard client-server protocol so any compatible application can use a tool or data source through one server, with tools, resources and prompts as the main primitives.
- **How do you handle a tool that times out?** Timeout and retry inside the tool with backoff, then return a clear error so the model can try another path or report failure.
- **How do you evaluate an agent?** Task success on a scenario set, plus step count, cost, tool-call correctness and safety violations, using traces of each run.

## Related notes

- [Prompting and structured output](02-prompting-and-structured-output.md)
- [RAG systems](04-rag-systems.md)
- [Evaluation and observability](07-evaluation-and-observability.md)
- [Guardrails and safety](08-guardrails-and-safety.md)
- [Cost, latency and caching](09-cost-latency-and-caching.md)
- [Case study: AI support agent](12-case-study-ai-support-agent.md)
- [Reliability patterns](../01-fundamentals/11-reliability-patterns.md)
- [Behavioral patterns](../02-design-patterns/04-behavioral-patterns.md)

## Further reading

- "ReAct: Synergizing Reasoning and Acting in Language Models", Yao et al.
- "Toolformer: Language Models Can Teach Themselves to Use Tools", Schick et al.
- Model Context Protocol specification (official project)
