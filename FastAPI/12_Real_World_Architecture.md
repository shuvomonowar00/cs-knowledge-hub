# 12 - Real World Architecture

## API Versioning

**Simple Meaning**: Versioning lets clients move safely when the API changes.

```python
api_v1 = APIRouter(prefix="/api/v1")
app.include_router(api_v1)
```

**Best Practice**

Version public APIs when breaking changes are possible.

## Caching

**Simple Meaning**: Caching stores expensive results so the API does less repeated work.

Use caching for slow reads, computed results, and external API calls.

**Mistakes To Avoid**

- Caching private user data incorrectly.
- Forgetting invalidation.
- Caching errors for too long.

## Queues

**Simple Meaning**: A queue moves slow work outside the request-response path.

Use queues for emails, reports, video processing, ML batch jobs, and unreliable external services.

## Rate Limiting

**Simple Meaning**: Rate limiting controls how many requests a client can make.

Use it to protect auth endpoints, public APIs, and expensive operations.

## Idempotency

**Simple Meaning**: Repeating the same request safely produces the same result.

Use idempotency keys for payments, order creation, and retry-heavy workflows.

## Modular Monolith vs Microservices

**Simple Meaning**

- Modular monolith: one deployable app with clean internal modules.
- Microservices: many independently deployed services.

**Best Practice**

Start with a modular monolith unless the organization needs independent scaling, ownership, or deployment boundaries.

**Mini Lab**

Design an order API with idempotency key, cacheable product reads, and queued email confirmation.

## Deep Understanding Layer

### Architecture

**What It Is**

Architecture is the set of decisions that shape how your system grows, fails, scales, and changes.

**Why It Is Needed**

A FastAPI app can start small, but real products need clear boundaries, reliability patterns, and scaling decisions.

**Mental Model**

Code solves today's feature. Architecture keeps tomorrow's changes from becoming painful.

### Caching

**What It Is**

Caching stores a result so the system can reuse it instead of recalculating or refetching it.

**Why It Is Needed**

It reduces latency, database load, and external API calls.

**Practical Use Case**

Cache product details that many users read but rarely change.

### Queue

**What It Is**

A queue stores work to be processed later by a worker.

**Why It Is Needed**

Some tasks are too slow or unreliable for a normal request, such as emails, reports, payments, and ML batch jobs.

### Idempotency

**What It Is**

Idempotency means safely repeating the same request without creating duplicate side effects.

**Why It Is Needed**

Networks fail. Clients retry. Without idempotency, retries can create duplicate orders or payments.

**Best Practice**

Use idempotency keys for operations where duplicate creation is dangerous.

**Syntax Breakdown**

```python
@app.post("/orders")
def create_order(
    order: OrderCreate,
    idempotency_key: Annotated[str, Header(alias="Idempotency-Key")],
):
    return {"status": "created"}
```

- `Header(alias="Idempotency-Key")`: reads the client-provided retry key from the HTTP header.
- `idempotency_key`: lets the server recognize repeated create attempts.
- The service layer should check whether this key was already used before creating a new order.

**Mini Lab**

Design `POST /orders` with an `Idempotency-Key` header. Explain what happens on first request, retry, and conflicting duplicate request.
