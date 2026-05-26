# 10 - Production, Deployment, and Scaling

Official docs: https://fastapi.tiangolo.com/deployment/

## Settings

**Simple Meaning**: Settings are configuration values that change by environment.

**FastAPI Syntax**

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    jwt_secret: str
    debug: bool = False

settings = Settings()
```

**Best Practice**

Read secrets from environment variables or a secret manager, not from code.

## Docker

**Simple Meaning**: Docker packages the app and its runtime into a repeatable container.

**Production Notes**

- Install only needed dependencies.
- Run as a non-root user when possible.
- Use health checks.
- Keep secrets outside the image.

## Workers

**Simple Meaning**: A worker is a process that handles requests.

**Best Practice**

Scale with multiple worker processes for CPU usage and reliability. Tune based on load tests, not guesses.

## Observability

Senior APIs need:

- Structured logs.
- Request IDs.
- Metrics.
- Health and readiness checks.
- Error tracking.

## Performance

Good FastAPI performance comes from:

- Avoiding blocking I/O inside async routes.
- Using connection pools.
- Returning limited fields.
- Paginating large lists.
- Caching expensive reads.
- Measuring before optimizing.

**Mini Lab**

Add `/health`, `/ready`, settings, structured logging notes, and Docker deployment notes to a small API.

## Deep Understanding Layer

### Production

**What It Is**

Production is the real environment where users and other systems depend on your API.

**Why It Is Needed**

Code that works locally can still fail in production because of load, secrets, network issues, deployment mistakes, or missing monitoring.

**Mental Model**

Local development proves the feature. Production engineering keeps the feature alive under real conditions.

### Settings

**What It Is**

Settings are values that change between environments.

**Why It Is Needed**

Development, staging, and production should use different database URLs, secrets, logging levels, and external service URLs.

**Syntax Breakdown**

```python
class Settings(BaseSettings):
    database_url: str
    jwt_secret: str
```

- `BaseSettings`: reads values from environment variables.
- `database_url`: required configuration.
- `jwt_secret`: required secret used for token signing.

### Workers And Scaling

**What It Is**

Workers are server processes that handle requests.

**Why It Is Needed**

One process can only handle so much work. Multiple workers improve CPU usage and fault tolerance.

**Common Confusion**

More workers do not fix slow database queries, blocking external calls, or bad architecture. Measure first.

### Observability

**What It Is**

Observability means the system tells you what is happening.

**Practical Use Case**

Logs answer "what happened?", metrics answer "how often and how slow?", traces answer "where did time go?"

**Mini Lab**

Write a production checklist for one API: settings, health check, logs, metrics, worker count, Docker image, and rollback plan.
