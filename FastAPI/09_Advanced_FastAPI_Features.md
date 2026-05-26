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

