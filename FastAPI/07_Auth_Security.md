# 07 - Authentication and Security

Official docs:

- https://fastapi.tiangolo.com/tutorial/security/
- https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/

## Authentication

**Simple Meaning**: Authentication answers: who is this user?

**Why It Exists**: APIs need to know the caller before allowing private actions.

**FastAPI Syntax**

```python
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")
```

`oauth2_scheme` reads the bearer token from the `Authorization` header.

## Authorization

**Simple Meaning**: Authorization answers: what is this user allowed to do?

```python
def require_admin(user: Annotated[User, Depends(get_current_user)]):
    if user.role != "admin":
        raise HTTPException(status_code=403, detail="Admin required")
    return user
```

## Password Hashing

**Simple Meaning**: Store a password hash, never the raw password.

**Best Practice**

Use a strong password hashing library such as `pwdlib` or `passlib` depending on your project standards.

**Mistakes To Avoid**

- Storing plain passwords.
- Returning password hashes in API responses.
- Putting JWT secrets in code.

## JWT

**Simple Meaning**: A JWT is a signed token that carries claims, such as user id and expiration.

**Real Project Flow**

1. User sends email and password.
2. API verifies password.
3. API returns access token.
4. Client sends `Authorization: Bearer <token>`.
5. Dependency validates token and loads current user.

## Scopes And RBAC

**Simple Meaning**

- Scope: permission string, such as `items:read`.
- Role: named permission group, such as `admin`.

**Best Practice**

Use roles for people-friendly access control and scopes for API-level permissions.

**Mini Lab**

Create three endpoints: public, logged-in only, and admin only.

