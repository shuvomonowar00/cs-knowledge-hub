# 13 - Cheatsheet and Revision Notes

## Install

```bash
pip install fastapi uvicorn
```

## Minimal App

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"message": "ok"}
```

## Run

```bash
uvicorn main:app --reload
```

## Schema

```python
class ItemCreate(BaseModel):
    name: str
    price: float
```

## Response Model

```python
@app.post("/items", response_model=ItemRead, status_code=201)
def create_item(item: ItemCreate):
    return item
```

## Path And Query

```python
@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}
```

## Dependency

```python
def get_current_user():
    return {"id": 1}

@app.get("/me")
def me(user: Annotated[dict, Depends(get_current_user)]):
    return user
```

## Error

```python
raise HTTPException(status_code=404, detail="Not found")
```

## Router

```python
router = APIRouter(prefix="/items", tags=["items"])
app.include_router(router)
```

## Testing

```python
client = TestClient(app)
response = client.get("/")
assert response.status_code == 200
```

## Common Mistakes

- No response models.
- Business logic inside route functions.
- Loading ML models per request.
- Blocking async routes with sync I/O.
- Mixing API schemas and ORM models carelessly.
- Storing secrets in code.
- Testing only happy paths.

## How To Use This Cheatsheet

This file is for quick recall, not deep learning. When a line here feels unclear, return to the full note for that concept.

- For schema confusion, read `02_Schemas_Models_Validation.md`.
- For `Depends`, read `04_Dependency_Injection.md`.
- For router, service, repository, and ORM model separation, read `06_Project_Structure_Databases.md`.
- For production settings and workers, read `10_Production_Deployment_Scaling.md`.
- For ML serving, read `11_ML_Model_API_Development.md`.

## Senior Revision Questions

- Can you explain why request schema and response schema should often be different?
- Can you explain what FastAPI does before your route function runs?
- Can you explain why a dependency is better than copy-pasted auth logic?
- Can you explain which code belongs in route, service, and repository layers?
- Can you explain why async does not automatically speed up CPU-heavy ML inference?
