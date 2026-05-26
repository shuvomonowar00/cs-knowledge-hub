# 12 - Reference Cheatsheet

## Minimal Compose File

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
```

## Service Keys

```yaml
services:
  name:
    image: image:tag
    build:
      context: .
      dockerfile: Dockerfile
    command: ["cmd", "arg"]
    entrypoint: ["entrypoint"]
    ports:
      - "HOST:CONTAINER"
    expose:
      - "CONTAINER"
    environment:
      KEY: value
    env_file:
      - .env.app
    volumes:
      - volume_name:/path/in/container
      - ./host/path:/path/in/container:ro
    networks:
      - network_name
    secrets:
      - secret_name
    configs:
      - config_name
    depends_on:
      other:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "command"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    profiles:
      - tools
```

## Commands

```powershell
docker compose up
docker compose up -d
docker compose down
docker compose down -v
docker compose ps
docker compose logs -f
docker compose exec SERVICE sh
docker compose config
docker compose pull
docker compose build
docker compose restart SERVICE
docker compose up -d --scale SERVICE=3
```

## Production Checklist

- No top-level `version`.
- No `latest` tags for production.
- Public ports only on entrypoint services.
- Databases and caches on private networks.
- Named volumes for persistent data.
- Secrets are not committed to Git.
- Healthchecks on critical services.
- Restart policies on long-running services.
- Backups exist outside Docker volumes.
- Restore has been tested.
- Final config checked with `docker compose config`.

## Common Patterns

Private database:

```yaml
services:
  db:
    image: postgres:16-alpine
    networks:
      - private
    volumes:
      - db_data:/var/lib/postgresql/data

networks:
  private:
    internal: true

volumes:
  db_data:
```

Tool profile:

```yaml
services:
  adminer:
    image: adminer:4
    profiles:
      - tools
```

Run:

```powershell
docker compose --profile tools up -d
```

## Remember This

Compose syntax is small. Real skill is knowing which services need ports, storage, secrets, healthchecks, and private networks.

