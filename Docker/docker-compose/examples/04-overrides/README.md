# Example 04 - Overrides

This example shows how to combine Compose files.

## Development

```powershell
docker compose up -d
docker compose down
```

Compose automatically reads:

- `compose.yaml`
- `compose.override.yaml`

## Production-Like

```powershell
docker compose -f compose.yaml -f compose.production.yaml config
docker compose -f compose.yaml -f compose.production.yaml up -d
docker compose -f compose.yaml -f compose.production.yaml down
```

## Important Lines

- `compose.yaml` is the base.
- `compose.override.yaml` changes local development behavior.
- `compose.production.yaml` adds production-like restart and logging settings.

