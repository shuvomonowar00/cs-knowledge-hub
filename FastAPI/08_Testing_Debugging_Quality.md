# 08 - Testing, Debugging, and Quality

Official docs: https://fastapi.tiangolo.com/tutorial/testing/

## TestClient

**Simple Meaning**: `TestClient` lets tests call your API without starting a real server.

**FastAPI Syntax**

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

**Best Practice**

Test the API contract: status code, response body, validation behavior, and auth behavior.

## Dependency Overrides

**Simple Meaning**: During tests, replace real dependencies with fake ones.

```python
app.dependency_overrides[get_current_user] = lambda: User(id=1, email="test@example.com")
```

Use this for auth, databases, external APIs, and settings.

## Async Tests

Use async tests when your test directly awaits async functions or async clients.

## Database Testing

**Best Practice**

Use a test database, transaction rollback, or temporary database per test suite. Never point tests at production data.

## Debugging Checklist

- Check route path and HTTP method.
- Check request body shape.
- Check validation error details.
- Check dependency execution.
- Check logs.
- Reproduce with a minimal test.

**Mini Lab**

Write tests for successful product creation, validation failure, and not found error.

## Deep Understanding Layer

### API Test

**What It Is**

An API test sends a fake request to your app and checks the response.

**Why It Is Needed**

Tests prove your API contract still works when you change code.

**Mental Model**

A test is a small automated client that calls your API and complains when behavior changes.

**Syntax Breakdown**

```python
response = client.get("/health")
assert response.status_code == 200
assert response.json() == {"status": "ok"}
```

- `client.get("/health")`: sends a test request.
- `status_code`: verifies HTTP result.
- `response.json()`: verifies response body.

### Dependency Override

**What It Is**

A dependency override replaces a real dependency during tests.

**Why It Is Needed**

Tests should not depend on real auth providers, production databases, or external APIs.

**Practical Use Case**

Override `get_current_user` to test protected endpoints without creating a real JWT every time.

**Best Practice**

Test both success and failure: valid data, invalid data, missing auth, forbidden auth, not found, and database conflict.

**Mini Lab**

Write a test file that overrides the current user dependency and verifies an endpoint behaves differently for normal user and admin user.
