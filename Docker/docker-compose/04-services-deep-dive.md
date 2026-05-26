# 04 - Services Deep Dive

A service is the most important part of Compose.

## Image

```yaml
services:
  redis:
    image: redis:7.2-alpine
```

`image` means "download and run this existing image."

## Build

```yaml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
```

`build` means "build an image from source code."

## Ports

```yaml
ports:
  - "8080:80"
```

Host port `8080` goes to container port `80`.

## Expose

```yaml
expose:
  - "5432"
```

`expose` documents an internal port. It does not publish the port to your host machine.

## Command And Entrypoint

```yaml
command: ["redis-server", "--appendonly", "yes"]
```

`command` changes what the container runs.

Use `entrypoint` only when you really need to replace the image entrypoint.

## Depends On

```yaml
depends_on:
  db:
    condition: service_healthy
```

This starts one service after another service is healthy. It does not magically fix application retry logic. Real apps should still retry database connections.

## Healthcheck

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U app -d app"]
  interval: 10s
  timeout: 5s
  retries: 5
```

A healthcheck tells Compose whether the service is ready.

## Restart

```yaml
restart: unless-stopped
```

Common values:

- `no`: do not restart automatically.
- `always`: always restart.
- `unless-stopped`: restart unless you manually stopped it.
- `on-failure`: restart only on failure.

## Profiles

```yaml
profiles:
  - tools
```

Run profile services only when needed:

```powershell
docker compose --profile tools up
```

## Labels

Labels attach metadata. Reverse proxies often use labels for routing.

```yaml
labels:
  com.example.owner: "platform-team"
```

## Real Production Note

Every important service should have a healthcheck, a restart policy, clear image tags, and logs that can be collected.

## Common Mistakes

- Using `latest` image tags in production.
- Using `depends_on` as a replacement for app-level retry logic.
- Publishing database ports to the public internet.

## Mini Exercise

Add a `healthcheck` and `restart: unless-stopped` to a Redis service.

## Remember This

A service is a reusable container definition. Production-quality services are explicit about health, restart behavior, storage, and network exposure.

