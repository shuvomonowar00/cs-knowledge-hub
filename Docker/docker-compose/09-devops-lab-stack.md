# 09 - DevOps Lab Stack

This course uses a DevOps lab stack because it teaches real production shapes without requiring application code.

## Stack

- Nginx: public web entrypoint.
- PostgreSQL: persistent database.
- Redis: cache.
- Adminer: database admin tool.
- Backup service: example PostgreSQL dump pattern.

## Architecture

```mermaid
flowchart TD
    Browser --> Nginx["Nginx :8080"]
    Nginx --> Adminer["Adminer"]
    Adminer --> Postgres["PostgreSQL"]
    Redis["Redis cache"]
    Backup["Backup job pattern"] --> Postgres
    Postgres --> Volume["db_data volume"]
```

## Why This Is Useful

This stack teaches:

- Public vs private ports.
- Named volumes.
- Secrets.
- Healthchecks.
- Tool profiles.
- Production overrides.
- Backup thinking.

## Practice Commands

```powershell
cd examples/05-devops-lab-production-like
docker compose config
docker compose up -d
docker compose --profile tools up -d adminer
docker compose ps
docker compose logs -f db
docker compose down
```

## Real Production Note

Admin tools should not always run in production. Use profiles so they are only started when needed. Protect them with network rules, authentication, VPN, or SSH tunnels.

## Common Mistakes

- Leaving admin tools exposed publicly.
- Treating a backup command as a complete backup strategy.
- Not testing database restore.

## Mini Exercise

Run Adminer only with a `tools` profile and keep PostgreSQL private.

## Remember This

The DevOps lab stack is small, but it contains the same building blocks used by much larger systems.

