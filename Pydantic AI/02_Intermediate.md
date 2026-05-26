# Intermediate

## 1. Agents

### Simple explanation

An agent is the main object you use to talk to an LLM.

### Intuition

An agent is a worker with:

- a brain: the LLM model
- a job description: instructions
- tools: Python functions it can call
- expected output: plain text or a typed schema
- app context: dependencies

### Minimal example

```python
from pydantic_ai import Agent

agent = Agent(
    "openai:gpt-5-mini",
    instructions="Answer like a patient senior Python teacher.",
)

result = agent.run_sync("What is a decorator?")
print(result.output)
```

### Practical example

```python
from pydantic import BaseModel
from pydantic_ai import Agent


class BugReport(BaseModel):
    title: str
    severity: str
    suspected_cause: str
    suggested_fix: str


bug_agent = Agent(
    "openai:gpt-5-mini",
    output_type=BugReport,
    instructions="Analyze logs and produce a concise engineering bug report.",
)

result = bug_agent.run_sync("500 error after POST /checkout. KeyError: 'price'.")
print(result.output.suggested_fix)
```

## 2. Running Agents

Common ways:

```python
result = agent.run_sync("question")      # sync, easiest for scripts
result = await agent.run("question")     # async, best for servers
```

Streaming exists too:

```python
async with agent.run_stream("Tell me a story") as stream:
    async for chunk in stream.stream_text():
        print(chunk)
```

For beginner work, start with `run_sync`. For FastAPI or concurrent systems, use `await agent.run(...)`.

## 3. Instructions and Prompts

### Simple explanation

Instructions are developer-controlled guidance. The user prompt is the specific request.

### Intuition

Instructions are the agent's job description. Prompt is today's task.

```text
instructions: "You are a tax assistant. Cite assumptions."
prompt: "Can I deduct my laptop?"
```

### Minimal example

```python
agent = Agent(
    "openai:gpt-5-mini",
    instructions="Use simple words. If unsure, say what you need to know.",
)
```

### Practical example

```python
support_agent = Agent(
    "openai:gpt-5-mini",
    instructions=(
        "You are a support triage agent. "
        "Do not promise refunds. "
        "Classify the issue and suggest the next internal action."
    ),
)
```

Good instructions say:

- role
- goal
- boundaries
- output expectations
- what to do when uncertain

## 4. Tools

### Simple explanation

A tool is a Python function the agent can call.

### Intuition

The LLM is good at reasoning and language. Your tools are good at facts, databases, APIs, math, and actions.

### Minimal example

```python
from pydantic_ai import Agent

agent = Agent("openai:gpt-5-mini")


@agent.tool_plain
def add(a: int, b: int) -> int:
    """Add two integers."""
    return a + b


result = agent.run_sync("What is 34 plus 8? Use the tool.")
print(result.output)
```

### Practical real-world example

```python
from pydantic_ai import Agent

agent = Agent(
    "openai:gpt-5-mini",
    instructions="Help customers check order status.",
)


@agent.tool_plain
def get_order_status(order_id: str) -> str:
    """Return the current shipping status for an order ID."""
    fake_db = {"A100": "shipped", "B200": "processing"}
    return fake_db.get(order_id, "not_found")


result = agent.run_sync("Where is order A100?")
print(result.output)
```

## 5. Tools With RunContext and Dependencies

### Simple explanation

Dependencies are objects you pass into an agent run so tools can access app resources.

### Intuition

Do not hardcode the database connection inside every tool. Pass it as `deps`.

```text
FastAPI request
   |
   v
deps = database + current_user + config
   |
   v
agent tools use ctx.deps
```

### Minimal example

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext


@dataclass
class Deps:
    tax_rate: float


agent = Agent("openai:gpt-5-mini", deps_type=Deps)


@agent.tool
def calculate_tax(ctx: RunContext[Deps], price: float) -> float:
    """Calculate tax for a price."""
    return price * ctx.deps.tax_rate


result = agent.run_sync("Tax on $100?", deps=Deps(tax_rate=0.08))
print(result.output)
```

### Practical real-world example

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext


@dataclass
class SupportDeps:
    user_id: str
    plan: str
    database: object


support_agent = Agent(
    "openai:gpt-5-mini",
    deps_type=SupportDeps,
    instructions="Give support answers using account facts from tools.",
)


@support_agent.tool
async def get_subscription_status(ctx: RunContext[SupportDeps]) -> str:
    """Fetch the user's subscription status."""
    # Replace with: await ctx.deps.database.fetch_user(ctx.deps.user_id)
    return f"user={ctx.deps.user_id}, plan={ctx.deps.plan}, status=active"
```

## 6. Structured Outputs

### Simple explanation

Set `output_type` to tell the agent what the final answer must look like.

### Minimal example

```python
from pydantic import BaseModel
from pydantic_ai import Agent


class ActionItem(BaseModel):
    owner: str
    task: str
    due_date: str | None


agent = Agent("openai:gpt-5-mini", output_type=list[ActionItem])
result = agent.run_sync("Ali will send the report by Friday. Maya reviews it.")
print(result.output)
```

### Practical example

```python
class ResumeFeedback(BaseModel):
    strengths: list[str]
    problems: list[str]
    rewritten_summary: str
    score: int


resume_agent = Agent(
    "openai:gpt-5-mini",
    output_type=ResumeFeedback,
    instructions="Review resumes for backend Python roles.",
)
```

## 7. Output Modes

Pydantic AI supports different structured output approaches.

| Mode | Idea | When to use |
|---|---|---|
| Tool output | Model calls a special final output tool | Default, widely supported |
| Native output | Provider-native JSON schema / structured output | When model/provider supports it well |
| Prompted output | Schema is placed in prompt, then parsed | Fallback style |

Beginner advice: use normal `output_type=YourModel` first. Optimize later.

## 8. Output Validators

### Simple explanation

An output validator checks the final answer and can ask the model to retry.

### Intuition

Pydantic checks shape. Output validators check meaning.

### Minimal example

```python
from pydantic_ai import Agent, ModelRetry

agent = Agent("openai:gpt-5-mini", output_type=str)


@agent.output_validator
def no_too_short_answer(output: str) -> str:
    if len(output.split()) < 5:
        raise ModelRetry("Answer with at least 5 words.")
    return output
```

### Practical example

```python
from pydantic import BaseModel
from pydantic_ai import Agent, ModelRetry


class SQLPlan(BaseModel):
    query: str
    explanation: str


sql_agent = Agent("openai:gpt-5-mini", output_type=SQLPlan)


@sql_agent.output_validator
def read_only_sql(plan: SQLPlan) -> SQLPlan:
    query = plan.query.strip().lower()
    if not query.startswith("select"):
        raise ModelRetry("Only SELECT queries are allowed.")
    if any(word in query for word in ["delete", "update", "insert", "drop"]):
        raise ModelRetry("Do not write destructive SQL.")
    return plan
```

## 9. Retries

### Simple explanation

Retries let the model try again when it produces invalid data or invalid tool arguments.

### Intuition

The model is like a junior teammate. A retry is you saying: "Close, but fix this specific problem."

### Minimal example

```python
from pydantic_ai import Agent

agent = Agent(
    "openai:gpt-5-mini",
    output_type=int,
    retries=2,
)

result = agent.run_sync("Return the number of legs on a spider.")
print(result.output)
```

### Practical example

```python
from pydantic_ai import Agent, ModelRetry, RunContext

agent = Agent("openai:gpt-5-mini")


@agent.tool(retries=2)
def lookup_user(ctx: RunContext[None], email: str) -> str:
    """Look up a user by email."""
    if "@" not in email:
        raise ModelRetry("Email must contain @. Try again with a valid email.")
    return "user_id=123"
```

## 10. Error Handling

Important error types and situations:

- Pydantic validation errors: data shape/rules failed.
- `ModelRetry`: you intentionally ask the model to try again.
- `UnexpectedModelBehavior`: the model exceeded retry limits or behaved in a way the agent cannot accept.
- Provider/API errors: network, auth, rate limits, model outages.

### Practical pattern

```python
from pydantic_ai import Agent, UnexpectedModelBehavior

agent = Agent("openai:gpt-5-mini", retries=2)

try:
    result = agent.run_sync("Extract a valid JSON invoice.")
    print(result.output)
except UnexpectedModelBehavior as exc:
    print(f"Model failed after retries: {exc}")
except Exception as exc:
    print(f"Infrastructure or provider error: {exc}")
```

## 11. Messages and Memory

### Simple explanation

Messages are the conversation history. Memory is the app's strategy for deciding what history or facts to carry forward.

### Intuition

The LLM has no permanent memory by default. Your application decides what to send each turn.

```text
Turn 1 result messages
       |
       v
Turn 2 message_history
```

### Minimal example

```python
agent = Agent("openai:gpt-5-mini")

first = agent.run_sync("My name is Lina.")
second = agent.run_sync(
    "What is my name?",
    message_history=first.all_messages(),
)

print(second.output)
```

### Practical example

```python
def trim_messages(messages: list, max_items: int = 20) -> list:
    return messages[-max_items:]


history = []

result = agent.run_sync("Summarize my support issue.", message_history=history)
history = trim_messages(result.all_messages())
```

Production memory usually combines:

- recent messages
- user profile facts
- retrieved documents
- summaries of old conversation
- explicit state in your database

## 12. Usage Limits

### Simple explanation

Usage limits prevent runaway loops and surprise bills.

### Minimal example

```python
from pydantic_ai import Agent, UsageLimits

agent = Agent("openai:gpt-5-mini")

result = agent.run_sync(
    "Answer briefly.",
    usage_limits=UsageLimits(request_limit=3, tool_calls_limit=5),
)
```

### Practical example

Use stricter limits for public user-facing endpoints, looser limits for internal batch jobs.

## Interview-Style Explanation

Question: What is the difference between a prompt, instructions, tools, deps, and output_type?

Answer: The prompt is the user's current task. Instructions define the agent's standing behavior. Tools are Python functions the model can call. Dependencies are application resources passed into a run, such as a database or current user. `output_type` is the final response contract that Pydantic validates.

