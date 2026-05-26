# FastAPI Labs

Use these labs after reading the related module. Each lab is intentionally small so the concept becomes practical immediately.

## Lab 01 - First API

- Create `/`, `/health`, and `/version`.
- Run the app with Uvicorn.
- Open `/docs` and inspect the generated OpenAPI docs.

## Lab 02 - Schemas and Validation

- Create `UserCreate`, `UserRead`, and `UserUpdate`.
- Add field validation for email, name length, and optional bio.
- Add `response_model` so passwords never return.

## Lab 03 - Parameters and Responses

- Build list, detail, create, and delete endpoints.
- Use path parameters, query pagination, and proper status codes.

## Lab 04 - Dependency Injection

- Create reusable pagination dependency.
- Create fake current-user dependency.
- Use both dependencies in multiple routes.

## Lab 05 - Error Handling

- Return `404` for missing records.
- Return `403` for forbidden access.
- Create one custom business exception.

## Lab 06 - Project Structure

- Split one-file CRUD API into routers, schemas, services, and repositories.

## Lab 07 - Security

- Add password hashing concept.
- Add fake JWT validation.
- Protect private and admin-only endpoints.

## Lab 08 - Testing

- Test success, validation failure, not found, and auth failure.
- Override current-user dependency in tests.

## Lab 09 - Advanced Features

- Add middleware for request timing.
- Add lifespan startup state.
- Add file upload endpoint.

## Lab 10 - Production

- Add settings, `/health`, `/ready`, and Docker notes.
- Document expected environment variables.

## Lab 11 - ML API

- Load a fake model at startup.
- Build `/predict`, `/predict-batch`, and `/predict-file`.

## Lab 12 - Architecture

- Design idempotency for an order creation endpoint.
- Add caching rules for product reads.
- Move email sending to a queue design.

## Lab Learning Method

For every lab, write three short notes before coding:

- **Concept**: what idea this lab is teaching.
- **Reason**: why this idea is needed in real APIs.
- **Expected Behavior**: what the API should do for success and failure.

After coding, write three more notes:

- **What FastAPI Did Automatically**: validation, docs, dependency resolution, serialization.
- **What You Had To Design**: schemas, status codes, layers, errors, security rules.
- **What Could Break In Production**: bad input, slow database, missing auth, duplicate requests, large files, model errors.

This turns every lab from "I copied code" into "I understand the backend decision."
