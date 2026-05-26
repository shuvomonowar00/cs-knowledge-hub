# 06 - Volumes, Configs, Secrets

Containers are disposable. Data is not. Use volumes for data.

## Three Storage Ideas

```mermaid
flowchart TD
    A["Volume"] --> B["Persistent data: database files"]
    C["Config"] --> D["Non-secret config: nginx.conf"]
    E["Secret"] --> F["Sensitive file: password/token"]
```

## Named Volume

```yaml
services:
  db:
    image: postgres:16-alpine
    volumes:
      - db_data:/var/lib/postgresql/data

volumes:
  db_data:
```

Docker manages the volume. It survives container recreation.

## Bind Mount

```yaml
volumes:
  - ./html:/usr/share/nginx/html:ro
```

This mounts a folder from your project into the container. Good for development and local config.

## Config

```yaml
services:
  web:
    image: nginx:1.27-alpine
    configs:
      - source: nginx_conf
        target: /etc/nginx/conf.d/default.conf

configs:
  nginx_conf:
    file: ./nginx.conf
```

Use configs for non-secret files.

## Secret

```yaml
services:
  db:
    image: postgres:16-alpine
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

Secrets are mounted into the container as files.

## Backup Thinking

A named volume keeps data, but it is not a backup. A backup must be copied somewhere else and tested for restore.

## Real Production Note

Never keep real production secrets in Git. For single-server Compose, use secret files with strict permissions or an external secret manager. For cloud production, prefer the platform's secret store.

## Common Mistakes

- Thinking `docker compose down` deletes volumes. It does not unless you add `-v`.
- Storing database files in the container filesystem.
- Committing real passwords into a repository.

## Mini Exercise

Create a PostgreSQL service that uses a named volume and reads its password from a secret file.

## Remember This

Volumes are for data. Configs are for non-secret settings. Secrets are for sensitive values.

