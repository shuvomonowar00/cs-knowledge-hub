# Cheatsheet & Revision Notes

## 1. Core Vocabulary

| Term | Meaning |
|---|---|
| Agent | Main object for running LLM workflows |
| Model | The LLM provider/model used by the agent |
| Instructions | Developer-written behavior guide |
| Prompt | User's current request |
| Tool | Python function the model can call |
| Deps | Runtime dependencies such as DB, user, config |
| RunContext | Object passed to tools containing deps and run info |
| output_type | Expected final output type/schema |
| ModelRetry | Ask the model to try again with feedback |
| UsageLimits | Limits for requests, tokens, tool calls |
| Message history | Previous model/user/tool messages |
| Capability | Reusable bundle of agent behavior |

## 2. The 10-Second Explanation

Pydantic AI is a Python framework for building typed, validated LLM agents. You define an `Agent`, give it instructions, tools, dependencies, and an `output_type`, then Pydantic AI handles model calls, tool argument validation, structured output validation, retries, and testability.

## 3. Basic Agent

```python
from pydantic_ai import Agent

agent = Agent("openai:gpt-5-mini")
result = agent.run_sync("Hello")
print(result.output)
```

## 4. Structured Output

```python
from pydantic import BaseModel, Field
from pydantic_ai import Agent


class Summary(BaseModel):
    title: str
    bullets: list[str]
    priority: int = Field(ge=1, le=5)


agent = Agent("openai:gpt-5-mini", output_type=Summary)
result = agent.run_sync("Summarize this incident...")
summary = result.output
```

## 5. Tool

```python
agent = Agent("openai:gpt-5-mini")


@agent.tool_plain
def get_weather(city: str) -> str:
    """Get current weather for a city."""
    return "sunny"
```

## 6. Tool With Deps

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext


@dataclass
class Deps:
    user_id: str
    db: object


agent = Agent("openai:gpt-5-mini", deps_type=Deps)


@agent.tool
async def get_user_plan(ctx: RunContext[Deps]) -> str:
    """Get the current user's plan."""
    return "pro"


result = await agent.run("What plan am I on?", deps=Deps("u1", object()))
```

## 7. Output Validator

```python
from pydantic_ai import ModelRetry


@agent.output_validator
def validate_answer(output: str) -> str:
    if "I don't know" in output:
        raise ModelRetry("Try again with a more useful answer.")
    return output
```

## 8. Async

```python
result = await agent.run("Question")
print(result.output)
```

## 9. Streaming

```python
async with agent.run_stream("Tell me a long answer") as stream:
    async for text in stream.stream_text():
        print(text)
```

## 10. Message History

```python
first = agent.run_sync("My name is Sam.")
second = agent.run_sync(
    "What is my name?",
    message_history=first.all_messages(),
)
```

## 11. Usage Limits

```python
from pydantic_ai import UsageLimits

limits = UsageLimits(request_limit=3, tool_calls_limit=5)
result = await agent.run("Help me", usage_limits=limits)
```

## 12. Testing

```python
from pydantic_ai.models.test import TestModel


async def test_agent():
    with agent.override(model=TestModel()):
        result = await agent.run("hello")
    assert result.output
```

## 13. FastAPI

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class Request(BaseModel):
    message: str


@app.post("/chat")
async def chat(request: Request):
    result = await agent.run(request.message)
    return {"answer": result.output}
```

## 14. Best Practices

- Start with one agent.
- Use `output_type` for important outputs.
- Keep tools small and permission-limited.
- Write clear tool docstrings.
- Use deps for database/API clients.
- Use async in servers.
- Set timeouts and usage limits.
- Validate business rules with validators.
- Test with fake models.
- Add observability before production.
- Store important intermediate outputs.
- Prefer deterministic Python code for business logic.

## 15. Common Mistakes

| Mistake | Fix |
|---|---|
| Asking for JSON in prompt only | Use `output_type` |
| Huge agent with every tool | Split tools or agents by responsibility |
| Tool can do anything | Make tools narrow and safe |
| No usage limits | Add request/tool/token limits |
| Real LLM in every test | Use `TestModel` or `FunctionModel` |
| Trusting generated SQL | Validate and use read-only DB |
| Unlimited chat history | trim, summarize, retrieve |
| Vague tool docstrings | Describe when and how to use the tool |
| No tracing | instrument with Logfire/OpenTelemetry |
| Too many retries | fix schema/prompt/tool design |

## 16. Mental Models

### Agent

```text
Agent = model + instructions + tools + deps + output contract
```

### Tool

```text
LLM asks -> Pydantic validates args -> Python function runs -> result returns
```

### Structured output

```text
Raw model output -> Pydantic validation -> typed Python object
```

### Memory

```text
Memory is not magic. Memory is selected context your app sends back.
```

### Production

```text
Contracts + limits + tests + traces + safe tools = production agent
```

## 17. Interview Answers

### What is Pydantic AI?

Pydantic AI is a Python agent framework from the Pydantic team. It helps build LLM applications using typed agents, tools, dependency injection, structured outputs, validation, retries, testing utilities, and observability integration.

### Why use it instead of raw LLM APIs?

Raw APIs return model responses, but you must build validation, retries, tool orchestration, type safety, tests, and observability yourself. Pydantic AI gives you those patterns in a Pythonic framework.

### How are tools validated?

Tool arguments are defined by Python type hints. Pydantic validates the arguments before your tool function runs. If arguments are invalid, the model can be prompted to retry.

### What is `output_type`?

`output_type` is the final response contract. It can be a simple type, Pydantic model, union, list, or other supported structured type. Pydantic AI uses it to guide and validate the final model output.

### What are deps?

Deps are runtime resources passed into an agent run. Tools access them through `RunContext`. This keeps agents reusable and avoids global hardcoded resources.

### How do you test Pydantic AI apps?

Use normal Python tests. Replace real LLM calls with `TestModel` or `FunctionModel` using `agent.override(...)`. Test schemas, tools, validators, and API behavior separately.

### Pydantic AI vs LangChain?

Pydantic AI emphasizes typed Python, validation, structured outputs, and a FastAPI-like developer experience. LangChain has a larger integration ecosystem and chain abstractions. Use Pydantic AI when correctness and typed contracts are central.

### Pydantic AI vs LlamaIndex?

LlamaIndex is strongest for indexing, retrieval, and RAG over documents. Pydantic AI is strongest as a typed agent framework. They can be combined when an agent needs retrieval.

