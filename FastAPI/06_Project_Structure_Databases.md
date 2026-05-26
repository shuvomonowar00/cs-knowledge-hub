# 06 - Project Structure and Databases

Official docs:

- https://fastapi.tiangolo.com/tutorial/bigger-applications/
- https://fastapi.tiangolo.com/tutorial/sql-databases/

## Router

**Simple Meaning**: A router groups related endpoints.

**Why It Exists**: Real APIs become too large for one file.

**FastAPI Syntax**

```python
from fastapi import APIRouter

router = APIRouter(prefix="/products", tags=["products"])

@router.get("/")
def list_products():
    return []
```

In `main.py`:

```python
app.include_router(router)
```

**Best Practice**

Use one router per feature area, such as users, auth, products, orders.

## API Schema vs ORM Model

**Simple Meaning**

- API schema validates request and response data.
- ORM model maps Python objects to database tables.

**Tiny Example**

```python
class ProductCreate(BaseModel):
    name: str
    price: float
```

```python
class Product(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    name: str
    price: float
```

**Common Confusion**

Do not treat an API schema and a database model as the same thing. They can look similar but have different responsibilities.

## Service Layer

**Simple Meaning**: A service contains business logic.

```python
class ProductService:
    def create_product(self, data: ProductCreate):
        if data.price <= 0:
            raise ValueError("Price must be positive")
        return data
```

**Best Practice**

Routes should handle HTTP. Services should handle business decisions.

## Repository Layer

**Simple Meaning**: A repository contains database access logic.

```python
class ProductRepository:
    def get_by_id(self, db, product_id: int):
        return db.get(Product, product_id)
```

**Best Practice**

Use repositories when database logic becomes repeated or complex.

## Suggested Structure

```text
app/
  main.py
  api/
    routers/
      products.py
  core/
    config.py
  db/
    session.py
    models.py
  schemas/
    product.py
  services/
    product_service.py
  repositories/
    product_repository.py
```

**Mini Lab**

Refactor a one-file product API into routers, schemas, services, and repositories.

