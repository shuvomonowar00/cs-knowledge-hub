# Example 02 - Networking

This example shows a public Nginx service and a private PostgreSQL service.

## Run

```powershell
docker compose config
docker compose up -d
docker compose ps
docker compose down
```

## Important Lines

- `proxy` is on `public` and `private` networks.
- `db` is only on the `private` network.
- `private.internal: true` means Docker blocks direct access from outside that network.
- PostgreSQL has no `ports`, so it is not published to your computer.

## Lesson

Only expose the services that must be public. Keep databases private.

