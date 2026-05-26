# 01 - FastAPI Fundamentals

Official docs: https://fastapi.tiangolo.com/tutorial/first-steps/

## FastAPI

**Simple Meaning**: FastAPI is a Python framework for building APIs quickly and safely.

**Why It Exists**: It reduces repeated API work: parsing requests, validating data, generating docs, and returning JSON.

**FastAPI Syntax**

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello FastAPI"}
```

- `FastAPI()` creates the API application.
- `@app.get("/")` registers a GET endpoint.
- The function is called when a request matches the method and path.
- Returning a dict becomes a JSON response.

**Tiny Example**

```python
@app.get("/health")
def health_check():
    return {"status": "ok"}
```

**Real Project Example**

```python
app = FastAPI(title="Billing API", version="1.0.0")
```

**Common Confusion**

- FastAPI is the framework.
- Uvicorn is the ASGI server that runs the app.
- Pydantic validates data.

**Best Practice**

Keep the app object small. Put real features in routers and modules as the project grows.

**Mistakes To Avoid**

- Putting all business logic inside route functions.
- Returning database objects directly without response models.

**Mini Lab**

Create `/`, `/health`, and `/version` routes. Run with:

```bash
uvicorn main:app --reload
```

## ASGI

**Simple Meaning**: ASGI is the standard interface between async Python web apps and servers.

**Why It Exists**: It lets FastAPI handle modern web features like async requests, WebSockets, and long-running connections.

**FastAPI Syntax**

```python
app = FastAPI()
```

The `app` object is an ASGI application. Uvicorn imports and serves it.

**Tiny Example**

```bash
uvicorn main:app --reload
```

`main` is the file name, and `app` is the FastAPI object.

**Best Practice**

Use `async def` when you await async I/O, such as async database calls or HTTP calls. Use normal `def` for blocking sync work.

## Path Operation

**Simple Meaning**: A path operation is one API endpoint: method plus path plus Python function.

**FastAPI Syntax**

```python
@app.post("/items")
def create_item():
    return {"created": True}
```

**Common Confusion**

- Path: `/items`
- Operation: HTTP method like `GET` or `POST`
- Path operation function: the Python function below the decorator

**Mini Lab**

Build a small in-memory products API with `GET /products` and `POST /products`.

## Automatic Docs

FastAPI generates OpenAPI automatically.

- Swagger UI: `/docs`
- ReDoc: `/redoc`
- OpenAPI JSON: `/openapi.json`

Senior note: clean request and response models produce clean API documentation.

