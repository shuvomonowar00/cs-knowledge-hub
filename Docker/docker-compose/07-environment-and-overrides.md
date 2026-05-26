# 07 - Environment And Overrides

Environment values make Compose files reusable.

## `.env`

Compose automatically reads a `.env` file in the project directory.

```env
POSTGRES_VERSION=16-alpine
APP_PORT=8080
```

Use it like this:

```yaml
services:
  db:
    image: postgres:${POSTGRES_VERSION}
  web:
    image: nginx:1.27-alpine
    ports:
      - "${APP_PORT}:80"
```

## `environment`

Pass variables into the container:

```yaml
environment:
  POSTGRES_DB: app
  POSTGRES_USER: app
```

## `env_file`

Load many environment variables from a file:

```yaml
env_file:
  - ./app.env
```

Use `env_file` for application settings. Do not use it as a safe secret store.

## Overrides

Compose can combine files:

```powershell
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

The later file overrides or extends the earlier file.

```mermaid
flowchart LR
    A["compose.yaml base"] --> C["final config"]
    B["compose.prod.yaml production overrides"] --> C
```

## `compose.override.yaml`

By default, Compose reads:

- `compose.yaml`
- `compose.override.yaml`

This is useful for local development overrides.

## Real Production Note

Keep base Compose files generic. Put production-only settings in a production override file. Always inspect the final result:

```powershell
docker compose -f compose.yaml -f compose.prod.yaml config
```

## Common Mistakes

- Confusing `.env` interpolation with container environment variables.
- Putting secrets in `.env` and committing them.
- Running production without checking the merged config.

## Mini Exercise

Create `compose.yaml` with Nginx port `${APP_PORT}:80`, then set `APP_PORT=8080` in `.env`.

## Remember This

`.env` helps Compose build the final file. `environment` sends values into containers.

