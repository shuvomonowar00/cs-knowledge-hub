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

## Deep Understanding Layer

### API Error

**What It Is**

An API error is a controlled response that tells the client something went wrong.

**Why It Is Needed**

Clients need to know whether to retry, fix input, login again, show a message, or contact support.

**Mental Model**

An error response is still part of your API contract. It should be designed, not accidental.

**Syntax Breakdown**

```python
raise HTTPException(status_code=404, detail="Product not found")
```

- `raise`: stops normal execution.
- `HTTPException`: tells FastAPI to return an HTTP error response.
- `status_code=404`: tells the client the resource does not exist.
- `detail`: human-readable explanation.

**Practical Use Case**

Use `404` when a record does not exist, `403` when a user is authenticated but not allowed, and `409` when the request conflicts with current state.

**Common Confusion**

- Validation errors are usually client input problems and FastAPI returns `422`.
- Server errors are unexpected problems and usually return `500`.
- Business errors are expected domain failures and should use clear status codes.

**Best Practice**

Make errors predictable. Frontend and mobile developers should be able to build UI behavior from your error contract.

**Mini Lab**

Design error responses for duplicate email, missing product, forbidden order access, and invalid file type.
