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

