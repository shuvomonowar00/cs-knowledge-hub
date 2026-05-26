# Fundamentals

## 1. What Pydantic AI Is

### Simple explanation

Pydantic AI is a Python framework for building AI agents and LLM workflows using Pydantic-style validation and Python type hints.

If raw LLM code is like asking a clever intern to send you a random paragraph, Pydantic AI is like giving that intern a form, a checklist, tools, and a supervisor that rejects bad answers.

### Why it exists

LLMs are powerful, but normal LLM code often becomes messy:

- You ask for JSON, but get almost-JSON.
- You expect an integer, but get `"about ten"`.
- You let the model call a tool, but the arguments are wrong.
- You need retries, logging, testing, and typed outputs.
- Your app needs dependable behavior, not just impressive demos.

Pydantic AI exists to bring the "FastAPI feeling" to AI applications: typed, structured, ergonomic, testable Python.

### Minimal example

```python
from pydantic_ai import Agent

agent = Agent("openai:gpt-5-mini")

result = agent.run_sync("Explain Pydantic AI in one sentence.")
print(result.output)
```

### Practical real-world example

```python
from pydantic import BaseModel, Field
from pydantic_ai import Agent


class SupportTicketSummary(BaseModel):
    category: str = Field(description="billing, technical, account, or other")
    urgency: int = Field(ge=1, le=5)
    summary: str
    next_action: str


ticket_agent = Agent(
    "openai:gpt-5-mini",
    output_type=SupportTicketSummary,
    instructions="Classify customer support tickets for a SaaS help desk.",
)

result = ticket_agent.run_sync(
    "I was charged twice this month and nobody replied to my email."
)

ticket = result.output
print(ticket.urgency)
print(ticket.next_action)
```

Here the app receives a `SupportTicketSummary`, not fragile raw text.

## 2. Core Mental Models

### Mental model 1: Agent as a typed worker

```text
Agent
  - instructions: what job to do
  - model: which LLM to use
  - tools: what actions it can take
  - deps: app resources it can access
  - output_type: what shape the final answer must have
```

Think of an agent as a specialist employee. Instructions are the job description. Tools are the equipment. Dependencies are the company systems. Output type is the required report format.

### Minimal example

```python
from pydantic_ai import Agent

agent = Agent(
    "openai:gpt-5-mini",
    instructions="You are a concise Python tutor.",
)

result = agent.run_sync("What is a list comprehension?")
print(result.output)
```

### Practical example

```python
from pydantic_ai import Agent

code_review_agent = Agent(
    "openai:gpt-5-mini",
    instructions=(
        "Review Python code for bugs, security issues, and maintainability. "
        "Be specific and avoid style-only comments unless they affect clarity."
    ),
)

result = code_review_agent.run_sync("Review this code: def div(a,b): return a/b")
print(result.output)
```

### Mental model 2: Pydantic as the border guard

LLMs generate guesses. Pydantic checks whether the guess matches your contract.

```text
LLM output ---> Pydantic validation ---> trusted Python object
       bad output?       |
                         v
                    retry / error
```

### Mental model 3: Tools are controlled functions

A tool is a Python function the model may ask to call.

The model does not directly run arbitrary code. It requests a tool call with arguments, Pydantic validates those arguments, then your Python function runs.

## 3. Pydantic Fundamentals You Need

You do not need to master all of Pydantic first. For Pydantic AI, focus on these.

## BaseModel

### Simple explanation

`BaseModel` defines the shape of data.

### Intuition

It is a Python class that behaves like a strict form.

### Minimal example

```python
from pydantic import BaseModel


class User(BaseModel):
    name: str
    age: int


user = User(name="Asha", age="24")
print(user.age)  # 24 as an int
```

### Practical example

```python
from pydantic import BaseModel, Field


class InvoiceExtraction(BaseModel):
    vendor_name: str
    invoice_number: str
    total_amount: float = Field(gt=0)
    currency: str = Field(min_length=3, max_length=3)
```

Use this as an `output_type` when extracting invoice data from text.

## Field

### Simple explanation

`Field` adds rules and descriptions to fields.

### Intuition

A type says "this is a number"; `Field` says "this number must be positive and explain it to the model this way."

### Minimal example

```python
from pydantic import BaseModel, Field


class Product(BaseModel):
    name: str
    price: float = Field(gt=0, description="Price in USD")
```

### Practical example

```python
class LeadScore(BaseModel):
    score: int = Field(ge=0, le=100)
    reason: str = Field(description="Short reason for the score")
    recommended_action: str
```

## Validators

### Simple explanation

Validators let you add custom checks.

### Intuition

Types catch simple problems. Validators catch business rules.

### Minimal example

```python
from pydantic import BaseModel, field_validator


class Signup(BaseModel):
    email: str

    @field_validator("email")
    @classmethod
    def must_be_company_email(cls, value: str) -> str:
        if not value.endswith("@example.com"):
            raise ValueError("Use your company email")
        return value
```

### Practical example

```python
from pydantic import BaseModel, Field, field_validator


class SQLQuery(BaseModel):
    query: str = Field(description="A read-only SQL query")

    @field_validator("query")
    @classmethod
    def only_select(cls, value: str) -> str:
        if not value.strip().lower().startswith("select"):
            raise ValueError("Only SELECT queries are allowed")
        return value
```

This is useful when an agent generates database queries.

## JSON Schema

### Simple explanation

Pydantic can turn your model into JSON Schema. Pydantic AI can show that schema to the LLM so the LLM knows the exact output shape.

### Minimal example

```python
print(Product.model_json_schema())
```

### Practical intuition

The schema is like a blank form handed to the LLM:

```text
Return:
  name: string
  price: number > 0
```

## 4. Models, Parsing, Validation, Structured Outputs

## Model

In Pydantic AI, "model" usually means the LLM provider/model string, such as:

```python
Agent("openai:gpt-5-mini")
Agent("anthropic:claude-sonnet-4-6")
Agent("google-gla:gemini-2.5-flash")
```

The exact providers depend on installed extras and configuration.

## Parsing

Parsing means converting raw data into a Python object.

```python
class Person(BaseModel):
    name: str
    age: int

person = Person.model_validate({"name": "Nadia", "age": "31"})
```

## Validation

Validation means checking if the data follows the rules.

```python
Person.model_validate({"name": "Nadia", "age": "old"})
# raises ValidationError
```

## Structured output

Structured output means the final LLM answer is not free text. It must match your Python type.

### Minimal example

```python
from pydantic import BaseModel
from pydantic_ai import Agent


class Recipe(BaseModel):
    title: str
    ingredients: list[str]
    steps: list[str]


agent = Agent("openai:gpt-5-mini", output_type=Recipe)
result = agent.run_sync("Give me a simple pancake recipe.")

recipe = result.output
print(recipe.ingredients)
```

### Practical real-world example

```python
from pydantic import BaseModel, Field
from pydantic_ai import Agent


class RiskAssessment(BaseModel):
    risk_level: str = Field(description="low, medium, or high")
    risks: list[str]
    mitigations: list[str]
    needs_human_review: bool


risk_agent = Agent(
    "openai:gpt-5-mini",
    output_type=RiskAssessment,
    instructions="Assess operational risk in deployment plans.",
)

result = risk_agent.run_sync(
    "Deploy directly to production on Friday evening with no rollback plan."
)

assessment = result.output
if assessment.needs_human_review:
    print("Escalate to senior engineer")
```

## 5. Pydantic AI Compared With Raw SDKs, LangChain, and LlamaIndex

| Tool | Best for | Mental model |
|---|---|---|
| Raw OpenAI/Anthropic SDK | Direct model calls, maximum control | You build all orchestration yourself |
| Pydantic AI | Typed agents, structured outputs, validation, tools, tests | FastAPI-like agent framework |
| LangChain | Broad ecosystem, chains, many integrations | Big orchestration toolbox |
| LlamaIndex | Retrieval, indexing, RAG over documents | Data/RAG framework |

Use Pydantic AI when you care about typed Python contracts, structured outputs, tool validation, and maintainable production agents.

Use LangChain when you need its ecosystem or prebuilt chains. Use LlamaIndex when your core problem is indexing and retrieval over data. You can also combine them, but start simple.

## Interview-Style Explanation

Question: What problem does Pydantic AI solve?

Answer: It makes LLM applications feel like normal typed Python applications. Instead of treating model responses as unpredictable strings, you define agents with instructions, tools, dependencies, and structured output types. Pydantic validates tool arguments and final outputs, and Pydantic AI can retry or raise clear errors when the model returns invalid data.

