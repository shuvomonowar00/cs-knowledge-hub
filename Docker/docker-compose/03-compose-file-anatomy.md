# 03 - Compose File Anatomy

A modern Compose file usually starts like this:

```yaml
services:
  app:
    image: nginx:1.27-alpine
```

You do not need a top-level `version` field in modern Compose. The Compose Specification treats `version` as obsolete/deprecated. Keep files clean and omit it.

## Main Top-Level Sections

```yaml
services:
  web:
    image: nginx:1.27-alpine

networks:
  frontend:

volumes:
  db_data:

configs:
  nginx_conf:
    file: ./nginx.conf

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

## What Each Section Means

- `services`: the containers you want to run.
- `networks`: communication paths between services.
- `volumes`: persistent or shared storage.
- `configs`: non-secret configuration files.
- `secrets`: sensitive files for services that need them.

## How Services Use Top-Level Resources

```yaml
services:
  db:
    image: postgres:16-alpine
    volumes:
      - db_data:/var/lib/postgresql/data
    secrets:
      - db_password

volumes:
  db_data:

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

The service uses `db_data` and `db_password`. The top-level sections define where they come from.

## Real Production Note

Put shared resources at the top level. This makes it easy to see what data, config, and secrets your application depends on.

## Common Mistakes

- Adding `version: "3.8"` because old tutorials show it.
- Defining a volume at the service level but forgetting the top-level named volume.
- Putting passwords directly in `environment`.

## Mini Exercise

Write a file with one `postgres` service and one named volume called `pg_data`.

## Remember This

Top-level sections define application resources. Services consume those resources.

