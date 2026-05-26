# Advanced

## 1. Async Usage

### Simple explanation

Use async when your app handles many requests or tools do I/O such as database calls, HTTP calls, or file operations.

### Intuition

Sync code waits in line. Async code can do useful work while waiting.

### Minimal example

```python
import asyncio
from pydantic_ai import Agent

agent = Agent("openai:gpt-5-mini")


async def main() -> None:
    result = await agent.run("Explain async in one sentence.")
    print(result.output)


asyncio.run(main())
```

### Practical example

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext


@dataclass
class Deps:
    http_client: object


agent = Agent("openai:gpt-5-mini", deps_type=Deps)


@agent.tool
async def fetch_exchange_rate(ctx: RunContext[Deps], currency: str) -> float:
    """Fetch exchange rate for a currency."""
    # response = await ctx.deps.http_client.get(...)
    return 109.5
```

## 2. Streaming

### Simple explanation

Streaming sends output gradually instead of waiting for the whole answer.

### Intuition

Like watching someone type instead of waiting for the finished essay.

### Minimal example

```python
async with agent.run_stream("Explain Pydantic AI") as result:
    async for text in result.stream_text():
        print(text)
```

### Practical example

Use streaming for:

- chat UIs
- long summaries
- real-time dashboards
- support assistants

Be careful: streaming structured output is more complex because partial data may be incomplete.

## 3. Tool Timeouts and Concurrency

### Simple explanation

Tool timeouts stop slow tools from hanging forever. Concurrent tool calls allow multiple tools to run in parallel.

### Minimal example

```python
agent = Agent("openai:gpt-5-mini", tool_timeout=10)


@agent.tool_plain(timeout=3)
async def fast_lookup(query: str) -> str:
    """Look up a query quickly."""
    return "result"
```

### Practical example

For production tools:

- set timeouts
- retry transient failures
- make write operations idempotent
- avoid long blocking sync functions in async servers
- use bounded thread executors if you must run blocking sync tools at scale

## 4. Dynamic Tools

### Simple explanation

Dynamic tools appear only when needed or when the current user/request is allowed to use them.

### Intuition

Do not give every employee every key. Give the agent only the tools relevant to this run.

### Minimal example

```python
from pydantic_ai import Agent, RunContext, ToolDefinition

agent = Agent("openai:gpt-5-mini", deps_type=str)


async def only_for_admin(
    ctx: RunContext[str],
    tool_def: ToolDefinition,
) -> ToolDefinition | None:
    if ctx.deps == "admin":
        return tool_def
    return None


@agent.tool_plain(prepare=only_for_admin)
def delete_test_data() -> str:
    """Delete test data."""
    return "deleted"
```

### Practical example

Use dynamic tools for:

- admin-only tools
- region-specific APIs
- user-plan-specific features
- dangerous write actions
- expensive tools shown only after cheaper attempts fail

## 5. Capabilities

### Simple explanation

A capability is a reusable bundle of agent behavior.

### Intuition

Instead of stuffing everything into one agent constructor, package a concern like memory, safety, cost tracking, or approval workflow.

```text
Agent
  + capability: memory
  + capability: logging
  + capability: safety policy
```

### Practical use cases

- memory systems
- guardrails
- cost tracking
- approval workflows
- custom tool preparation
- lifecycle hooks

Beginner advice: do not start with capabilities. Reach for them when repeated behavior appears across multiple agents.

## 6. Multi-Agent Workflows

Pydantic AI supports several levels of multi-agent complexity.

```text
Level 1: Single agent
Level 2: Agent calls another agent as a tool
Level 3: App code runs agent A, then agent B
Level 4: Graph workflow
Level 5: Deep/complex agent systems
```

## Pattern A: Programmatic hand-off

### Simple explanation

Your Python code runs one agent, then passes the result to another.

### Intuition

Like an assembly line.

### Minimal example

```python
from pydantic import BaseModel
from pydantic_ai import Agent


class ResearchNotes(BaseModel):
    facts: list[str]


researcher = Agent("openai:gpt-5-mini", output_type=ResearchNotes)
writer = Agent("openai:gpt-5-mini")

notes = researcher.run_sync("Research benefits of typed LLM outputs.").output
article = writer.run_sync(f"Write a short article using these facts: {notes.facts}")

print(article.output)
```

### Practical example

```text
support_triage_agent -> returns category and urgency
policy_agent -> checks refund/security policy
reply_agent -> drafts final customer response
```

Use this when workflow order is clear and you want predictable control.

## Pattern B: Agent delegation via tools

### Simple explanation

One agent has a tool that calls another agent.

### Intuition

A manager agent delegates a specialized task.

### Minimal example

```python
from pydantic_ai import Agent

math_agent = Agent("openai:gpt-5-mini", instructions="Solve math carefully.")
main_agent = Agent("openai:gpt-5-mini")


@main_agent.tool_plain
def ask_math_agent(question: str) -> str:
    """Ask the math specialist agent."""
    return math_agent.run_sync(question).output
```

### Practical example

Use delegation when the main agent decides whether specialist help is needed:

- legal clause reviewer
- SQL specialist
- code reviewer
- document extraction agent
- customer policy checker

## Pattern C: Graph workflow

### Simple explanation

A graph explicitly models states and transitions.

### Intuition

Instead of "agent figures everything out," your code defines the route.

```text
Start
  |
  v
Classify ticket
  |
  +-- billing --> billing agent
  +-- bug -----> engineering agent
  +-- account --> account agent
  |
  v
Final response
```

Use graph-style workflows when you need auditability, branching, approvals, and reliable business process control.

## 7. Memory Strategies

### Simple explanation

Memory is not magic. It is what your app chooses to store and send back.

### Memory types

| Type | Example | Good for |
|---|---|---|
| Recent messages | last 10 turns | short chat continuity |
| Summary memory | compressed old conversation | long chats |
| Profile memory | user preferences | personalization |
| Vector retrieval | relevant docs | RAG |
| State object | workflow status | deterministic apps |

### Practical pattern

```python
class ConversationState(BaseModel):
    user_id: str
    summary: str
    open_tasks: list[str]
```

Send the state through `deps` or dynamic instructions. Do not blindly send an unlimited chat history forever.

## 8. Advanced Structured Output

### Union outputs

```python
from pydantic import BaseModel
from pydantic_ai import Agent


class Answer(BaseModel):
    answer: str


class Escalate(BaseModel):
    reason: str
    team: str


agent = Agent("openai:gpt-5-mini", output_type=Answer | Escalate)
```

Use this when the agent may return one of several valid outcomes.

### Optional output

```python
agent = Agent("openai:gpt-5-mini", output_type=str | None)
```

Useful when a tool performs the action and the agent may finish silently.

### Output functions

Output functions are like final tool calls. The model supplies arguments, Pydantic validates them, your function runs, and the run ends.

Use output functions for final actions such as:

- route to department
- commit a workflow decision
- normalize output
- hand off to another agent

## 9. Guardrails

### Simple explanation

Guardrails are rules that prevent unsafe or low-quality behavior.

### Layers

```text
Prompt instructions
Pydantic schemas
Field constraints
Validators
Tool permissions
Output validators
Usage limits
Human approval
Observability alerts
```

### Practical example

For an SQL agent:

- tool only allows read-only database connection
- output model requires query and explanation
- validator rejects non-SELECT
- usage limit prevents loops
- logs record every generated query
- human approval required for expensive queries

## Interview-Style Explanation

Question: When should I use multiple agents instead of one big agent?

Answer: Use one agent until responsibilities become clearly different. Split agents when you need separate instructions, separate output schemas, separate tools, separate permissions, or a workflow where each step should be tested and observed independently.

