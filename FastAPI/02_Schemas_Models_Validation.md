# 02 - Schemas, Models, and Validation

Official docs: https://fastapi.tiangolo.com/tutorial/body/

## Schema

**Simple Meaning**: A schema describes the shape of data.

**Why It Exists**: APIs need clear rules for what data can come in and what data can go out.

**FastAPI Syntax**

```python
from pydantic import BaseModel

class ProductCreate(BaseModel):
    name: str
    price: float
```

- `BaseModel` tells Pydantic this class is a data schema.
- `name: str` means the field must be a string.
- `price: float` means the field must be a number.

**Tiny Example**

```python
@app.post("/products")
def create_product(product: ProductCreate):
    return product
```

**Real Project Example**

```python
class ProductRead(BaseModel):
    id: int
    name: str
    price: float
    is_active: bool
```

**Common Confusion**

- Pydantic schema or API model: validates API input and output.
- ORM model: represents a database table.
- Domain model: represents business rules.
- Response model: controls what leaves the API.

**Best Practice**

Use separate schemas for create, update, and read operations.

**Mistakes To Avoid**

- Reusing one schema for every operation.
- Exposing password hashes or internal fields in response models.

**Mini Lab**

Create `UserCreate`, `UserRead`, and `UserUpdate` schemas.

## Request Body

**Simple Meaning**: The request body is JSON sent by the client.

**FastAPI Syntax**

```python
class UserCreate(BaseModel):
    email: str
    password: str

@app.post("/users")
def create_user(user: UserCreate):
    return {"email": user.email}
```

FastAPI reads JSON, validates it with Pydantic, and gives you a Python object.

## Response Model

Official docs: https://fastapi.tiangolo.com/tutorial/response-model/

**Simple Meaning**: A response model controls the shape of the response.

**Why It Exists**: It prevents accidental data leaks and keeps API output consistent.

**FastAPI Syntax**

```python
class UserRead(BaseModel):
    id: int
    email: str

@app.post("/users", response_model=UserRead)
def create_user(user: UserCreate):
    return {"id": 1, "email": user.email, "password": user.password}
```

Only `id` and `email` are returned because the response model filters the output.

**Best Practice**

Always use response models on public endpoints.

## Field Validation

Official docs: https://fastapi.tiangolo.com/tutorial/body-fields/

**FastAPI Syntax**

```python
from typing import Annotated
from pydantic import BaseModel, Field

class ProductCreate(BaseModel):
    name: Annotated[str, Field(min_length=2, max_length=80)]
    price: Annotated[float, Field(gt=0)]
```

`Annotated` attaches validation metadata while keeping the type clear.

**Mini Lab**

Add validation to a product schema: name length, positive price, optional description.

## Nested Models

```python
class Address(BaseModel):
    city: str
    country: str

class UserRead(BaseModel):
    id: int
    email: str
    address: Address
```

Use nested models when the JSON naturally contains nested objects.

