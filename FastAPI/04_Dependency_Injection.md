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

