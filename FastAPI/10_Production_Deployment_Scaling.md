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

