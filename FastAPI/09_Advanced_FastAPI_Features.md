# 09 - Advanced FastAPI Features

Official docs: https://fastapi.tiangolo.com/advanced/

## Middleware

**Simple Meaning**: Middleware runs before and after each request.

**FastAPI Syntax**

```python
@app.middleware("http")
async def add_process_time_header(request, call_next):
    response = await call_next(request)
    response.headers["X-App"] = "FastAPI"
    return response
```

**Best Practice**

Use middleware for cross-cutting HTTP concerns: CORS, request IDs, timing, logging, security headers.

## Lifespan

Official docs: https://fastapi.tiangolo.com/advanced/events/

**Simple Meaning**: Lifespan code runs when the app starts and shuts down.

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.model = load_model()
    yield
    app.state.model = None

app = FastAPI(lifespan=lifespan)
```

Use lifespan for models, connection pools, and startup checks.

## Background Tasks

```python
from fastapi import BackgroundTasks

def send_email(email: str):
    print(f"send email to {email}")

@app.post("/signup")
def signup(email: str, background_tasks: BackgroundTasks):
    background_tasks.add_task(send_email, email)
    return {"created": True}
```

Use for small post-response work. Use a real queue for heavy or reliable jobs.

## WebSockets

Official docs: https://fastapi.tiangolo.com/advanced/websockets/

Use WebSockets for real-time two-way communication, such as chat or live dashboards.

## Streaming And File Uploads

Use streaming responses for large data and file uploads for documents, images, and ML input files.

**Mini Lab**

Create a file upload endpoint and a lifespan startup variable.

## Deep Understanding Layer

### Middleware

**What It Is**

Middleware is code that wraps every HTTP request.

**Why It Is Needed**

Some work applies to almost all requests: logging, CORS, request IDs, timing, and security headers.

**Mental Model**

Middleware is like a gate that every request passes through before and after the endpoint.

**Syntax Breakdown**

```python
response = await call_next(request)
```

- `request`: the incoming HTTP request.
- `call_next(request)`: passes control to the next middleware or endpoint.
- `response`: the outgoing HTTP response you can inspect or modify.

### Lifespan

**What It Is**

Lifespan handles startup and shutdown work for the app.

**Why It Is Needed**

Some resources should be created once, not on every request: ML models, connection pools, caches, and clients.

**Practical Use Case**

Load an ML model during startup and reuse it for every prediction request.

### Background Task

**What It Is**

A background task runs after the response is sent.

**Why It Is Needed**

Some small work should not make the user wait, such as sending a simple email notification.

**Common Confusion**

Background tasks are not a full job queue. For retries, monitoring, long tasks, or distributed workers, use a queue system.

**Mini Lab**

Add middleware that logs method and path, a lifespan value called `app.state.started_at`, and a background task for a fake email.
