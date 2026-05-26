# 02 - YAML And Compose Syntax

Compose files are written in YAML. YAML is strict about indentation.

## Basic YAML Rules

Use spaces, not tabs.

```yaml
services:
  web:
    image: nginx:1.27-alpine
```

This means:

- `services` is a top-level key.
- `web` is inside `services`.
- `image` is inside `web`.

## Map

A map is key-value data.

```yaml
image: nginx:1.27-alpine
restart: unless-stopped
```

## List

A list uses `-`.

```yaml
ports:
  - "8080:80"
  - "8443:443"
```

## List Of Maps

```yaml
healthcheck:
  test: ["CMD", "wget", "-qO-", "http://localhost"]
  interval: 10s
  timeout: 3s
  retries: 3
```

## Strings

Quote values that contain `:` or special characters.

```yaml
ports:
  - "8080:80"
environment:
  DATABASE_URL: "postgres://app:secret@db:5432/app"
```

## Environment Syntax

Map style is clear:

```yaml
environment:
  POSTGRES_DB: app
  POSTGRES_USER: app
```

List style is also allowed:

```yaml
environment:
  - POSTGRES_DB=app
  - POSTGRES_USER=app
```

For learning and production notes, prefer map style because it is easier to read.

## Variables

Compose can read variables from your shell or `.env`.

```yaml
services:
  db:
    image: postgres:${POSTGRES_VERSION}
```

If `.env` contains:

```env
POSTGRES_VERSION=16-alpine
```

Compose reads it and uses `postgres:16-alpine`.

## Common Beginner Mistakes

Wrong indentation:

```yaml
services:
web:
  image: nginx
```

Correct:

```yaml
services:
  web:
    image: nginx
```

Forgetting quotes:

```yaml
ports:
  - 8080:80
```

Safer:

```yaml
ports:
  - "8080:80"
```

## Mini Exercise

Create a YAML map with one service named `redis` using image `redis:7-alpine`.

## Remember This

Most Compose confusion is YAML confusion. Fix indentation first.

