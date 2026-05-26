# 05 - Error Handling

Official docs: https://fastapi.tiangolo.com/tutorial/handling-errors/

## HTTPException

**Simple Meaning**: `HTTPException` stops the request and returns an error response.

**Why It Exists**: APIs must communicate failure clearly: not found, forbidden, invalid state, conflict.

**FastAPI Syntax**

```python
from fastapi import HTTPException, status

@app.get("/products/{product_id}")
def get_product(product_id: int):
    if product_id != 1:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Product not found",
        )
    return {"id": product_id}
```

**Real Project Example**

```python
if order.owner_id != current_user.id:
    raise HTTPException(status_code=403, detail="Not allowed")
```

**Best Practice**

Return simple, predictable error messages. Do not leak internal details.

**Mistakes To Avoid**

- Returning `200 OK` with `{"error": "..."}`.
- Exposing stack traces or database errors to clients.

**Mini Lab**

Create `GET /users/{id}` that returns `404` when a user does not exist.

## Validation Errors

FastAPI automatically returns `422 Unprocessable Entity` when input validation fails.

Example: a route expects `user_id: int`, but the client sends `/users/abc`.

## Custom Exception Handlers

```python
from fastapi import Request
from fastapi.responses import JSONResponse

class BusinessRuleError(Exception):
    def __init__(self, message: str):
        self.message = message

@app.exception_handler(BusinessRuleError)
async def business_rule_handler(request: Request, exc: BusinessRuleError):
    return JSONResponse(status_code=409, content={"detail": exc.message})
```

Use custom handlers when your app has domain-specific errors.

## Error Response Design

Good error response:

```json
{
  "detail": "Product not found"
}
```

For larger systems, use a consistent shape:

```json
{
  "code": "PRODUCT_NOT_FOUND",
  "message": "Product not found"
}
```

