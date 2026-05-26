# FastAPI Senior Backend Learning Reference

This folder is a complete FastAPI learning path from beginner to senior backend developer level. It is written as a long-term reference, not only a quick tutorial.

Official source: https://fastapi.tiangolo.com/

## How To Study

1. Read one numbered module at a time.
2. Type the tiny examples by hand.
3. Complete the mini lab at the end of each concept.
4. Build the capstone projects after modules 06, 07, 10, and 11.
5. Use `13_Cheatsheet_Revision_Notes.md` when implementing real APIs.

## Learning Path

- `01_FastAPI_Fundamentals.md`: app, ASGI, routes, path operations, docs UI.
- `02_Schemas_Models_Validation.md`: schema, model, request body, response model, validation.
- `03_Parameters_Requests_Responses.md`: parameters, request object, responses, encoders.
- `04_Dependency_Injection.md`: `Depends`, dependency graph, reusable dependencies, `yield`.
- `05_Error_Handling.md`: `HTTPException`, validation errors, custom handlers.
- `06_Project_Structure_Databases.md`: routers, service layer, repository layer, SQL databases.
- `07_Auth_Security.md`: passwords, OAuth2, JWT, scopes, RBAC, API keys.
- `08_Testing_Debugging_Quality.md`: tests, dependency overrides, fixtures, debug flow.
- `09_Advanced_FastAPI_Features.md`: middleware, lifespan, background tasks, WebSockets, streaming.
- `10_Production_Deployment_Scaling.md`: settings, Docker, workers, observability, performance.
- `11_ML_Model_API_Development.md`: model loading, prediction endpoints, batch inference.
- `12_Real_World_Architecture.md`: caching, queues, rate limits, idempotency, versioning.
- `13_Cheatsheet_Revision_Notes.md`: syntax and patterns.
- `14_Mastery_Roadmap.md`: beginner to senior progression.

## Concept Explanation Standard

Important concepts use this pattern:

- **Simple Meaning**: the concept in plain words.
- **Why It Exists**: the problem it solves.
- **FastAPI Syntax**: exact syntax and explanation.
- **Tiny Example**: minimal working code.
- **Real Project Example**: production-style usage.
- **Common Confusion**: similar terms explained clearly.
- **Best Practice**: senior-level habit.
- **Mistakes To Avoid**: common problems.
- **Mini Lab**: one task to practice.

## Prerequisites

- Python basics: functions, classes, type hints, virtual environments.
- HTTP basics: method, URL, headers, body, status code.
- JSON basics.
- Some SQL knowledge for database modules.

## Recommended Tooling

- Python 3.11 or newer.
- `fastapi`, `uvicorn`, `pydantic`, `pytest`, `httpx`.
- `ruff` or similar linter.
- Docker for production and deployment practice.

