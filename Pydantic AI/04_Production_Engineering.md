# Production Engineering

## 1. Production Mindset

Building a demo agent is easy. Building a production agent means answering:

- What is the contract of every input and output?
- What can the model do, and what is forbidden?
- What happens when the model is wrong?
- How many retries are allowed?
- How much can it cost?
- How do we test without real LLM calls?
- How do we debug a bad response from last Tuesday?

Pydantic AI helps, but production quality still comes from engineering discipline.

## 2. Project Structure

### Simple structure

```text
ai_app/
  app/
    main.py
    agents/
      support_agent.py
      invoice_agent.py
    schemas/
      support.py
      invoice.py
    tools/
      crm.py
      billing.py
    services/
      database.py
      settings.py
    memory/
      store.py
    observability.py
  tests/
    test_support_agent.py
    test_invoice_agent.py
  pyproject.toml
  README.md
```

### Rule of thumb

Keep these separate:

- schemas: data contracts
- tools: actions and integrations
- agents: orchestration
- services: infrastructure
- tests: behavior checks

## 3. FastAPI Integration

### Simple explanation

FastAPI handles HTTP. Pydantic AI handles agent logic. Use async agent calls inside async endpoints.

### Minimal example

```python
from fastapi import FastAPI
from pydantic import BaseModel
from pydantic_ai import Agent

app = FastAPI()
agent = Agent("openai:gpt-5-mini")


class ChatRequest(BaseModel):
    message: str


class ChatResponse(BaseModel):
    answer: str


@app.post("/chat", response_model=ChatResponse)
async def chat(request: ChatRequest) -> ChatResponse:
    result = await agent.run(request.message)
    return ChatResponse(answer=result.output)
```

### Practical real-world example

```python
from dataclasses import dataclass
from fastapi import Depends, FastAPI
from pydantic import BaseModel
from pydantic_ai import Agent, RunContext

app = FastAPI()


class SupportRequest(BaseModel):
    user_id: str
    message: str


class SupportResponse(BaseModel):
    category: str
    answer: str
    needs_human: bool


@dataclass
class SupportDeps:
    user_id: str
    db: object


support_agent = Agent(
    "openai:gpt-5-mini",
    deps_type=SupportDeps,
    output_type=SupportResponse,
    instructions="Answer support questions using tools. Escalate uncertain cases.",
)


async def get_db() -> object:
    return object()


@support_agent.tool
async def get_account_plan(ctx: RunContext[SupportDeps]) -> str:
    """Get the account plan for the current user."""
    return "pro"


@app.post("/support", response_model=SupportResponse)
async def support(
    request: SupportRequest,
    db: object = Depends(get_db),
) -> SupportResponse:
    deps = SupportDeps(user_id=request.user_id, db=db)
    result = await support_agent.run(request.message, deps=deps)
    return result.output
```

## 4. Testing

### Simple explanation

Do not make every test call a real LLM. It is slow, costly, and nondeterministic.

### Tools

- `TestModel`: quick fake model that can exercise schemas/tools.
- `FunctionModel`: custom fake model behavior.
- `Agent.override(...)`: replace model/deps/toolsets in tests.

### Minimal example

```python
import pytest
from pydantic_ai import Agent
from pydantic_ai.models.test import TestModel

pytestmark = pytest.mark.anyio

agent = Agent("openai:gpt-5-mini", instructions="Be helpful.")


async def test_agent_without_real_llm():
    model = TestModel()
    with agent.override(model=model):
        result = await agent.run("hello")
    assert result.output
```

### Practical example

```python
from pydantic import BaseModel
from pydantic_ai import Agent
from pydantic_ai.models.test import TestModel


class Ticket(BaseModel):
    category: str
    urgency: int


ticket_agent = Agent("openai:gpt-5-mini", output_type=Ticket)


async def test_ticket_agent_schema():
    with ticket_agent.override(model=TestModel()):
        result = await ticket_agent.run("My payment failed.")

    assert isinstance(result.output, Ticket)
    assert isinstance(result.output.urgency, int)
```

### What to test

- schemas validate correctly
- tools work without the LLM
- output validators reject bad output
- agent orchestration passes the right deps
- FastAPI endpoints handle success and failure
- usage limits prevent runaway behavior

## 5. Debugging

### Debug checklist

When an agent behaves badly, ask:

1. Did the prompt contain enough information?
2. Were instructions too vague?
3. Did the tool description explain when to use it?
4. Did Pydantic reject the output?
5. Did retries hide the original issue?
6. Was the wrong message history sent?
7. Did a tool return bad or stale data?
8. Did the model hit a usage limit?

### Practical pattern

Log these:

- model name
- prompt/request ID
- tool calls
- tool arguments
- tool latency
- validation failures
- retry count
- output type
- token usage and cost

Never log secrets, private user data, or raw regulated data unless your policy allows it.

## 6. Observability With Logfire

### Simple explanation

Observability lets you inspect what happened inside an agent run after the fact.

### Intuition

Logs tell you "something failed." Traces show the path: request, model call, tool call, retry, final output.

### Minimal example

```python
import logfire

logfire.configure()
logfire.instrument_pydantic_ai()
```

### Practical usage

With proper instrumentation, you want to see:

- each agent run
- model requests
- tool calls
- tool arguments and responses
- validation failures
- retries
- latency
- token usage
- cost trends

This is especially useful for multi-agent systems where a bad final answer may come from an earlier tool or sub-agent.

## 7. Error Handling Patterns

### User-safe API response

```python
from fastapi import HTTPException
from pydantic_ai import UnexpectedModelBehavior


@app.post("/ask")
async def ask(request: ChatRequest):
    try:
        result = await agent.run(request.message)
        return {"answer": result.output}
    except UnexpectedModelBehavior:
        raise HTTPException(
            status_code=422,
            detail="The AI response could not be validated. Please rephrase.",
        )
    except Exception:
        raise HTTPException(
            status_code=503,
            detail="AI service temporarily unavailable.",
        )
```

### Production advice

- Return friendly errors to users.
- Log detailed errors internally.
- Separate model behavior failures from infrastructure failures.
- Use retries carefully; too many retries increase cost and latency.
- Add fallbacks for critical flows.

## 8. Performance and Scalability

### Main bottlenecks

- model latency
- token count
- tool latency
- too much chat history
- too many tool calls
- blocking sync tools inside async apps
- repeated work that should be cached

### Practical improvements

| Problem | Fix |
|---|---|
| Slow responses | stream output |
| High cost | shorter prompts, smaller model, cache results |
| Too many tool calls | clearer instructions, better tool descriptions |
| Slow tools | async clients, timeouts, parallel calls |
| Long chat history | summarize and trim |
| Unbounded behavior | usage limits |
| Repeated retrieval | cache embeddings/search results |

### Example usage limits

```python
from pydantic_ai import UsageLimits

limits = UsageLimits(
    request_limit=5,
    tool_calls_limit=10,
    input_tokens_limit=20_000,
    output_tokens_limit=2_000,
)

result = await agent.run("Analyze this", usage_limits=limits)
```

## 9. Security

### Common risks

- prompt injection
- tool misuse
- data leakage
- unsafe generated SQL/code
- over-permissive tools
- logging secrets
- trusting model output without validation

### Safer tool design

Bad:

```python
@agent.tool_plain
def run_shell(command: str) -> str:
    ...
```

Better:

```python
@agent.tool_plain
def restart_known_service(service_name: str) -> str:
    """Restart one approved service by name."""
    allowed = {"worker", "scheduler"}
    if service_name not in allowed:
        return "not allowed"
    return "restart requested"
```

## 10. Production Checklist

Before shipping:

- schemas are explicit
- tools have narrow permissions
- tool descriptions are clear
- async tools use async clients
- timeouts are set
- retries are limited
- usage limits are set
- errors are handled
- tests avoid real LLM calls where possible
- observability is enabled
- sensitive logs are redacted
- prompts are versioned
- evaluation cases exist
- human approval exists for risky actions

## Interview-Style Explanation

Question: How would you make a Pydantic AI app production-ready?

Answer: I would define strict Pydantic input/output schemas, narrow tools with clear descriptions, dependency injection for app resources, retries and usage limits, async I/O for server workloads, tests using `TestModel` or `FunctionModel`, FastAPI error handling, Logfire or OpenTelemetry tracing, prompt/version tracking, and human approval for risky actions.

