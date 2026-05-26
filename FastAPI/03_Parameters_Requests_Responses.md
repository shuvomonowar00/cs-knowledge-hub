# 03 - Parameters, Requests, and Responses

Official docs: https://fastapi.tiangolo.com/tutorial/query-params/

## Path Parameter

**Simple Meaning**: A path parameter is a value inside the URL path.

**FastAPI Syntax**

```python
@app.get("/products/{product_id}")
def get_product(product_id: int):
    return {"product_id": product_id}
```

`product_id: int` makes FastAPI convert and validate the value.

**Mini Lab**

Create `GET /users/{user_id}` and validate `user_id` as an integer.

## Query Parameter

**Simple Meaning**: A query parameter comes after `?` in the URL.

**FastAPI Syntax**

```python
@app.get("/products")
def list_products(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}
```

URL example: `/products?skip=20&limit=10`.

**Best Practice**

Use query parameters for filtering, pagination, sorting, and optional search.

## Header And Cookie Parameters

Official docs:

- https://fastapi.tiangolo.com/tutorial/header-params/
- https://fastapi.tiangolo.com/tutorial/cookie-params/

```python
from typing import Annotated
from fastapi import Header, Cookie

@app.get("/profile")
def profile(
    user_agent: Annotated[str | None, Header()] = None,
    session_id: Annotated[str | None, Cookie()] = None,
):
    return {"user_agent": user_agent, "session_id": session_id}
```

## Request Object

**Simple Meaning**: The request object gives access to low-level request details.

```python
from fastapi import Request

@app.get("/whoami")
def whoami(request: Request):
    return {"client": request.client.host}
```

Use it only when normal parameters are not enough.

## Response Classes

Official docs: https://fastapi.tiangolo.com/advanced/custom-response/

```python
from fastapi.responses import JSONResponse, PlainTextResponse

@app.get("/plain", response_class=PlainTextResponse)
def plain():
    return "hello"
```

**Best Practice**

Return normal dicts for standard JSON APIs. Use response classes for special formats, streaming, files, or custom headers.

## Status Codes

```python
from fastapi import status

@app.post("/products", status_code=status.HTTP_201_CREATED)
def create_product():
    return {"created": True}
```

**Mini Lab**

Build `POST /orders` returning `201`, and `DELETE /orders/{id}` returning `204`.

