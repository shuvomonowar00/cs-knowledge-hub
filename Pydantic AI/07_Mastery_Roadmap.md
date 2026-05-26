# Mastery Roadmap

## Stage 1: Foundations

### Goals

- Understand why LLM output needs validation.
- Build simple agents.
- Use `BaseModel`, `Field`, and validators.
- Use `output_type`.

### Practice

Build:

1. A recipe generator returning a `Recipe` model.
2. A ticket classifier returning category, urgency, and summary.
3. A meeting-note extractor returning action items.

### You are ready to move on when

You can explain:

- what an agent is
- why structured output matters
- how Pydantic validates final answers
- when to use `run_sync` vs `await agent.run`

## Stage 2: Tools and Dependencies

### Goals

- Create tools with `@agent.tool_plain`.
- Create tools with `@agent.tool` and `RunContext`.
- Pass dependencies into runs.
- Write safe tool docstrings.

### Practice

Build:

1. Weather assistant with a fake weather tool.
2. Account assistant with user deps.
3. Product search assistant with a fake catalog.

### Key lesson

The LLM should reason. Python tools should fetch facts and perform actions.

## Stage 3: Reliability

### Goals

- Use retries wisely.
- Add output validators.
- Handle `UnexpectedModelBehavior`.
- Set usage limits.
- Design safer schemas.

### Practice

Build:

1. SQL generator that only allows SELECT.
2. Refund assistant that escalates risky cases.
3. Invoice extractor with total validation.

### Key lesson

Do not trust the model just because it sounds confident. Trust validated contracts and safe tools.

## Stage 4: Async and APIs

### Goals

- Use async agent runs.
- Integrate with FastAPI.
- Stream responses.
- Add timeouts.

### Practice

Build:

1. `/chat` endpoint.
2. `/support` endpoint with deps.
3. streaming chat endpoint.
4. background batch extraction job.

### Key lesson

In servers, async is usually the default shape because model calls and tools are I/O-heavy.

## Stage 5: Testing and Observability

### Goals

- Test without real LLM calls.
- Use `TestModel` and `FunctionModel`.
- Log tool calls and validation failures.
- Add Logfire or OpenTelemetry instrumentation.

### Practice

Build tests for:

1. schema validation
2. tool behavior
3. output validator behavior
4. FastAPI endpoint success/failure
5. usage limit failure

### Key lesson

Production agents are systems. You debug systems with tests and traces, not vibes.

## Stage 6: Multi-Agent Workflows

### Goals

- Use programmatic hand-offs.
- Use agent delegation.
- Know when graph workflows are better.
- Keep state explicit.

### Practice

Build:

1. Researcher -> writer -> editor.
2. Ticket classifier -> specialist support agent.
3. Document classifier -> extractor agents.

### Key lesson

Use multiple agents when responsibilities, tools, permissions, or output contracts differ.

## Stage 7: Production Architecture

### Goals

- Design real project structure.
- Add prompt versioning.
- Add human approval.
- Add cost controls.
- Add evaluation datasets.
- Plan model fallback.

### Practice

Build a full app:

```text
FastAPI backend
  + Pydantic AI agents
  + database deps
  + structured outputs
  + tests with fake models
  + Logfire traces
  + human review queue
```

## Recommended Project Ideas

### Beginner

- recipe planner
- meeting notes extractor
- resume feedback assistant
- support ticket classifier
- quiz generator

### Intermediate

- invoice extraction API
- product recommendation assistant
- SQL read-only assistant
- GitHub issue triage bot
- customer support chatbot with memory

### Advanced

- multi-agent research brief generator
- document processing pipeline
- incident response assistant
- compliance review workflow
- RAG assistant with typed answers and citations

### Production-grade

- AI support backend with FastAPI, auth, tracing, evals, and human escalation
- contract review workflow with clause extraction and risk scoring
- internal data assistant with read-only SQL, approval, and audit logs
- resume/job matching platform with structured scoring and feedback

## Advanced Learning Path

Study these topics after the 101-minute guide:

1. Pydantic v2 advanced validators and validation context.
2. Pydantic AI output modes: tool, native, prompted.
3. Streaming structured output.
4. FunctionModel for precise tests.
5. Capabilities and lifecycle hooks.
6. Toolsets and deferred tools.
7. MCP integration.
8. RAG architecture and retrieval evaluation.
9. OpenTelemetry and Logfire tracing.
10. Evaluation datasets and regression testing.
11. Prompt versioning and experiment tracking.
12. Human-in-the-loop approval workflows.
13. Model fallback and routing.
14. Cost, latency, and token optimization.

## Common Industry Use Cases

### Customer support

- triage tickets
- draft replies
- fetch account data
- escalate risky cases

### Document automation

- invoices
- contracts
- resumes
- medical/admin forms
- compliance documents

### Developer productivity

- code review
- incident summaries
- log analysis
- migration planning
- documentation assistant

### Data analysis

- natural language to SQL
- report generation
- anomaly explanation
- dashboard assistant

### Operations

- runbook assistant
- ticket routing
- policy Q&A
- approval workflows

## Final Mastery Checklist

You have mastered the practical core when you can:

- build an agent with typed output
- add safe tools with deps
- explain retries and validation
- handle model failures cleanly
- integrate with FastAPI
- test without real LLM calls
- trace a production run
- design a multi-agent workflow
- keep memory explicit
- control cost and latency
- explain Pydantic AI vs LangChain/LlamaIndex
- build one complete production-style project

## The Simple North Star

Do not build "an AI that talks."

Build a typed Python system where an LLM is one component, surrounded by schemas, tools, validation, tests, limits, and observability.

