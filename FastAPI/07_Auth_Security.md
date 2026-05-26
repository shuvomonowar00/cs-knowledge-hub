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

## Deep Understanding Layer

### Authentication

**What It Is**

Authentication proves the identity of the caller.

**Why It Is Needed**

Private APIs must know who is making the request before returning personal data or allowing changes.

**Mental Model**

Authentication is showing your ID card at the entrance.

**Syntax Breakdown**

```python
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")
```

- `OAuth2PasswordBearer`: FastAPI helper for bearer-token auth.
- `tokenUrl="token"`: tells docs where clients can request a token.
- The dependency reads `Authorization: Bearer <token>`.

### Authorization

**What It Is**

Authorization decides what an authenticated user can do.

**Why It Is Needed**

Not every logged-in user should have the same permissions.

**Mental Model**

Authentication gets you into the building. Authorization decides which rooms you can enter.

**Practical Use Case**

Normal users can read their own notes. Admins can view system-level reports.

### Passwords And Tokens

**What It Is**

A password verifies login. A token proves future requests without sending the password again.

**Why It Is Needed**

Sending passwords on every request is unsafe. Tokens are temporary and can expire.

**Best Practice**

Hash passwords, sign tokens, set expiration, store secrets outside code, and never expose sensitive fields in response models.

**Mini Lab**

Write the request and response schemas for login. Explain why the login response returns a token, not the password or password hash.
