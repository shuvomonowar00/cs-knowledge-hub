# 04 - Dependency Injection

Official docs: https://fastapi.tiangolo.com/tutorial/dependencies/

## Dependency Injection

**Simple Meaning**: Dependency Injection means FastAPI gives your route the extra things it needs.

**Why It Exists**: Routes often need shared logic: database sessions, current user, settings, permissions, pagination, or service objects.

**FastAPI Syntax**

```python
from typing import Annotated
from fastapi import Depends

def get_token_header(x_token: str):
    return x_token

@app.get("/items")
def read_items(token: Annotated[str, Depends(get_token_header)]):
    return {"token": token}
```

- `Depends(get_token_header)` tells FastAPI to call the dependency first.
- The return value becomes the route parameter.

**Tiny Example**

```python
def common_pagination(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}

@app.get("/products")
def list_products(page: Annotated[dict, Depends(common_pagination)]):
    return page
```

**Real Project Example**

```python
def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]):
    return decode_and_load_user(token)

@app.get("/me")
def read_me(user: Annotated[User, Depends(get_current_user)]):
    return user
```

**Common Confusion**

- Dependency function: reusable logic FastAPI calls.
- Dependency result: the value injected into your route.
- Dependency graph: dependencies can depend on other dependencies.

**Best Practice**

Use dependencies for cross-cutting concerns, not for hiding business logic.

**Mistakes To Avoid**

- Doing heavy work in dependencies on every request without caching.
- Creating database sessions without closing them.

**Mini Lab**

Create a pagination dependency and reuse it in two list endpoints.

## Yield Dependencies

Official docs: https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/

**Simple Meaning**: A `yield` dependency creates something before the request and cleans it after the response.

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

Use this pattern for database sessions and other resources that must be closed.

## Class Dependencies

```python
class Pagination:
    def __init__(self, skip: int = 0, limit: int = 10):
        self.skip = skip
        self.limit = limit

@app.get("/items")
def read_items(pagination: Annotated[Pagination, Depends()]):
    return pagination
```

Class dependencies are useful when grouped parameters belong together.

## Deep Understanding Layer

### Depends

**What It Is**

`Depends` tells FastAPI: "Before running this endpoint, run this other function and give me its result."

**Why It Is Needed**

Many endpoints need the same setup: current user, database session, settings, permissions, pagination, tenant, or API key. Without dependencies, you copy the same logic everywhere.

**Mental Model**

The endpoint is the main task. Dependencies are the required tools FastAPI prepares first.

**Syntax Breakdown**

```python
def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]):
    return decode_and_load_user(token)

@app.get("/me")
def read_me(user: Annotated[User, Depends(get_current_user)]):
    return user
```

- `oauth2_scheme` reads the bearer token.
- `get_current_user` validates the token and returns a user.
- `Depends(get_current_user)` injects that user into `read_me`.

**Practical Use Case**

Auth is the most common dependency use. Instead of writing token parsing in every route, you write it once and reuse it.

**Common Confusion**

Dependency Injection is not only for databases. It is for any reusable request-time logic.

**Best Practice**

Keep dependencies focused. A dependency should prepare or verify something; business decisions should usually live in services.

### Dependency Graph

**What It Is**

A dependency graph means dependencies can depend on other dependencies.

**Why It Is Needed**

Real requests often need a chain: read token, load user, check role, create service.

**Mental Model**

FastAPI builds a small tree of things needed by the endpoint, runs them in order, and passes values forward.

**Mistakes To Avoid**

- Hiding too much business logic inside dependencies.
- Opening resources without closing them.
- Running slow external calls in dependencies for every request.

**Mini Lab**

Create `get_settings`, `get_db`, `get_current_user`, and `require_admin`. Use them in an admin-only endpoint and draw the dependency chain in comments.
