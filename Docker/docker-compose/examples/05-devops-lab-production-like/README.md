# Example 05 - DevOps Lab Production-Like

This is the main practical lab.

It includes:

- Nginx public web service.
- PostgreSQL with persistent volume and secret password.
- Redis cache on a private network.
- Adminer database UI behind a profile.
- Backup service pattern behind a profile.

## Validate

```powershell
docker compose config
docker compose -f compose.yaml -f compose.production.yaml config
```

## Run Base Stack

```powershell
docker compose up -d
docker compose ps
```

Open:

```text
http://localhost:8083
```

## Run Admin Tool

```powershell
docker compose --profile tools up -d adminer
```

Open:

```text
http://localhost:8084
```

Adminer connection:

- System: PostgreSQL
- Server: `db`
- Username: `app`
- Password: value from `secrets/db_password.txt`
- Database: `app`

## Run Backup Pattern

```powershell
docker compose --profile backup run --rm db_backup
```

The backup file is written into the `db_backups` named volume.

## Stop

```powershell
docker compose down
```

Delete volumes only when you are sure:

```powershell
docker compose down -v
```

## Production Lessons

- Nginx is the public entrypoint.
- PostgreSQL and Redis stay private.
- Adminer does not run unless the `tools` profile is enabled.
- Backup is a pattern, not a complete production backup strategy.
- Always test restore before trusting backups.

