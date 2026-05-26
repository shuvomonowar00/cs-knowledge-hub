# Real-World Projects

## 1. Mini Project: Support Ticket Triage

### Goal

Classify customer messages and decide whether a human should review them.

### Concepts practiced

- `BaseModel`
- `Agent`
- `output_type`
- field constraints
- practical schema design

### Code

```python
from pydantic import BaseModel, Field
from pydantic_ai import Agent


class TicketTriage(BaseModel):
    category: str = Field(description="billing, technical, account, sales, or other")
    urgency: int = Field(ge=1, le=5)
    summary: str
    needs_human: bool
    suggested_team: str


agent = Agent(
    "openai:gpt-5-mini",
    output_type=TicketTriage,
    instructions=(
        "Classify support tickets. "
        "Use urgency 5 only for account lockout, security, payments, or outages."
    ),
)

result = agent.run_sync("I cannot log in and my admin account may be compromised.")
print(result.output)
```

### Extension ideas

- Add tool to fetch user plan.
- Add validator requiring human review for urgency >= 4.
- Store triage results in a database.

## 2. Mini Project: Invoice Extraction

### Goal

Extract structured invoice data from messy text.

### Code

```python
from datetime import date
from pydantic import BaseModel, Field
from pydantic_ai import Agent


class InvoiceLine(BaseModel):
    description: str
    quantity: float = Field(gt=0)
    unit_price: float = Field(ge=0)


class Invoice(BaseModel):
    vendor: str
    invoice_number: str
    issue_date: date | None
    currency: str = Field(min_length=3, max_length=3)
    lines: list[InvoiceLine]
    total: float = Field(gt=0)


agent = Agent(
    "openai:gpt-5-mini",
    output_type=Invoice,
    instructions="Extract invoice data. Use null for missing dates.",
)
```

### Real production additions

- OCR pipeline before the agent.
- Validator that line totals approximately equal invoice total.
- Human review for low-confidence documents.
- Store original file, extracted JSON, and validation status.

## 3. Mini Project: SQL Assistant

### Goal

Generate safe read-only SQL from natural language.

### Code

```python
from pydantic import BaseModel, Field
from pydantic_ai import Agent, ModelRetry


class SQLAnswer(BaseModel):
    query: str = Field(description="Read-only SQL query")
    explanation: str


agent = Agent(
    "openai:gpt-5-mini",
    output_type=SQLAnswer,
    instructions=(
        "Generate PostgreSQL SELECT queries only. "
        "Never modify data. Explain assumptions."
    ),
)


@agent.output_validator
def validate_sql(output: SQLAnswer) -> SQLAnswer:
    q = output.query.strip().lower()
    forbidden = ["insert", "update", "delete", "drop", "alter", "truncate"]
    if not q.startswith("select"):
        raise ModelRetry("Query must start with SELECT.")
    if any(word in q for word in forbidden):
        raise ModelRetry("Query must be read-only.")
    return output
```

### Real production additions

- Use a read-only database user.
- Parse SQL with a real SQL parser.
- Add query timeout.
- Add row limit.
- Log every query.
- Require approval for expensive tables.

## 4. Mini Project: Research-to-Brief Multi-Agent Workflow

### Goal

Use one agent to collect facts and another to write an executive brief.

### Code

```python
from pydantic import BaseModel
from pydantic_ai import Agent


class ResearchNotes(BaseModel):
    key_facts: list[str]
    open_questions: list[str]
    sources_to_check: list[str]


research_agent = Agent(
    "openai:gpt-5-mini",
    output_type=ResearchNotes,
    instructions="Collect concise research notes. Do not write the final brief.",
)

brief_agent = Agent(
    "openai:gpt-5-mini",
    instructions="Write a clear executive brief from research notes.",
)


def create_brief(topic: str) -> str:
    notes = research_agent.run_sync(f"Research: {topic}").output
    brief = brief_agent.run_sync(
        f"Write a brief from these facts: {notes.key_facts}. "
        f"Open questions: {notes.open_questions}."
    )
    return brief.output
```

### Real production additions

- Add search tools to the research agent.
- Require citations.
- Add fact-checking agent.
- Add editor agent.
- Save intermediate outputs for audit.

## 5. Mini Project: FastAPI AI Backend

### Goal

Expose an agent through an API.

### Structure

```text
support_ai/
  app/
    main.py
    agents/support.py
    schemas/support.py
    tools/accounts.py
    services/db.py
  tests/
    test_support.py
```

### `schemas/support.py`

```python
from pydantic import BaseModel, Field


class SupportRequest(BaseModel):
    user_id: str
    message: str


class SupportAnswer(BaseModel):
    answer: str
    category: str
    urgency: int = Field(ge=1, le=5)
    needs_human: bool
```

### `agents/support.py`

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext
from app.schemas.support import SupportAnswer


@dataclass
class SupportDeps:
    user_id: str
    db: object


support_agent = Agent(
    "openai:gpt-5-mini",
    deps_type=SupportDeps,
    output_type=SupportAnswer,
    instructions="Answer support questions using available account tools.",
)


@support_agent.tool
async def get_user_plan(ctx: RunContext[SupportDeps]) -> str:
    """Return the user's subscription plan."""
    return "pro"
```

### `main.py`

```python
from fastapi import FastAPI
from app.agents.support import SupportDeps, support_agent
from app.schemas.support import SupportAnswer, SupportRequest

app = FastAPI()


@app.post("/support", response_model=SupportAnswer)
async def support(request: SupportRequest) -> SupportAnswer:
    deps = SupportDeps(user_id=request.user_id, db=object())
    result = await support_agent.run(request.message, deps=deps)
    return result.output
```

## 6. Production-Level Example: Document Processing Agent

### Use case

A company receives PDFs and wants structured extraction plus validation.

### Workflow

```text
Upload PDF
  |
  v
OCR/text extraction
  |
  v
Document classifier agent
  |
  +-- invoice --> invoice extraction agent
  +-- contract -> contract metadata agent
  +-- resume ---> resume parser agent
  |
  v
Pydantic validation
  |
  +-- valid ----> save to database
  +-- invalid --> retry or human review
  |
  v
Observability trace + audit record
```

### Key schemas

```python
from pydantic import BaseModel, Field


class DocumentClassification(BaseModel):
    document_type: str
    confidence: float = Field(ge=0, le=1)
    reason: str


class ExtractionStatus(BaseModel):
    status: str
    human_review_required: bool
    validation_errors: list[str]
```

### Engineering lessons

- Use separate agents for classification and extraction.
- Keep OCR outside the LLM agent.
- Validate totals, dates, IDs, and required fields.
- Persist raw text and structured output.
- Add human review for low confidence.
- Track model version and prompt version.

## 7. Industry Use Cases

| Industry | Use case |
|---|---|
| SaaS | support triage, account assistants, workflow automation |
| Finance | document extraction, risk summaries, compliance checks |
| Healthcare | intake summarization, coding assistance, policy Q&A |
| Legal | clause extraction, contract review, matter summaries |
| E-commerce | product assistants, return automation, review analysis |
| DevTools | code review, incident response, log analysis |
| HR | resume screening, interview prep, policy assistant |
| Education | tutors, quiz generation, feedback assistants |

