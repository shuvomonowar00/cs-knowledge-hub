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

## Deep Understanding Layer

### Schema

**What It Is**

A schema is the rulebook for data shape. It says which fields exist, what type each field must be, and which fields are required.

**Why It Is Needed**

APIs receive data from outside your system. Outside data cannot be trusted. A schema protects your code by checking the data before business logic uses it.

**Mental Model**

Think of a schema like a form. If the form asks for name and price, the client must fill those fields in the expected format.

**Syntax Breakdown**

```python
class ProductCreate(BaseModel):
    name: str
    price: float
```

- `class ProductCreate`: creates a named schema.
- `BaseModel`: gives validation power from Pydantic.
- `name: str`: required string field.
- `price: float`: required number field.

**Practical Use Case**

Use `ProductCreate` for incoming create data. Use `ProductRead` for outgoing data. This prevents clients from sending or receiving fields they should not control.

### Pydantic Model vs ORM Model

**What It Is**

A Pydantic model describes API data. An ORM model describes database data.

**Why It Is Needed**

API data and database data often differ. For example, the API receives a plain password, but the database stores a password hash.

**Mental Model**

The Pydantic model is the front-door form. The ORM model is the storage shelf inside the system.

**Common Confusion**

- `UserCreate`: request schema for registration.
- `UserRead`: response schema returned to the client.
- `UserTable` or `User`: database table mapping.
- Domain model: business meaning inside the app.

**Best Practice**

Separate request schemas, response schemas, and database models. This gives you control over validation, privacy, and database design.

**Mistakes To Avoid**

- Returning ORM objects directly without a response model.
- Putting database-only fields in public API schemas.
- Using the same model for create, update, and read.

### Validation

**What It Is**

Validation checks whether data follows your rules.

**Why It Is Needed**

Validation catches bad input early, before it reaches database code, payment code, ML models, or business logic.

**Syntax Breakdown**

```python
class ProductCreate(BaseModel):
    name: Annotated[str, Field(min_length=2, max_length=80)]
    price: Annotated[float, Field(gt=0)]
```

- `Annotated[...]`: keeps the Python type and adds metadata.
- `Field(min_length=2)`: name must not be too short.
- `Field(gt=0)`: price must be greater than zero.

**Practical Use Case**

For an ecommerce API, validation prevents products with empty names or negative prices.

**Mini Lab**

Design schemas for a blog API: `PostCreate`, `PostUpdate`, and `PostRead`. Explain why each schema has different fields.
