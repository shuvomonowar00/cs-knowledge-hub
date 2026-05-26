# 08 - Production Compose

Production Compose means your file is ready for real operation on a server. It does not mean Compose is always the best tool for huge distributed systems.

## Production Priorities

- Pin image versions.
- Use restart policies.
- Add healthchecks.
- Keep databases private.
- Use named volumes for persistent data.
- Back up data outside the server.
- Keep secrets out of Git.
- Use logs and monitoring.
- Validate final config before deploy.

## File Layering

```powershell
docker compose -f compose.yaml -f compose.production.yaml up -d
```

Base file:

```yaml
services:
  web:
    image: nginx:1.27-alpine
```

Production override:

```yaml
services:
  web:
    restart: unless-stopped
```

## Safer Networking

```yaml
services:
  proxy:
    ports:
      - "80:80"
      - "443:443"
    networks:
      - public
      - private

  db:
    networks:
      - private

networks:
  public:
  private:
    internal: true
```

## Resource Notes

Compose supports resource-related options, but behavior can depend on the Docker engine and deployment mode. Test resource limits on the actual target environment.

## Deployment Checklist

```powershell
docker compose -f compose.yaml -f compose.production.yaml config
docker compose -f compose.yaml -f compose.production.yaml pull
docker compose -f compose.yaml -f compose.production.yaml up -d
docker compose ps
docker compose logs --tail=100
```

## Real Production Note

For one server, Compose can be practical. For many servers, use an orchestrator or a managed container platform.

## Common Mistakes

- Using `latest`.
- No backup restore test.
- No healthcheck.
- Database port open to the internet.
- Deploying without reading `docker compose config`.

## Mini Exercise

Take a development Compose file and create a production override that adds restart policies, healthchecks, and private networks.

## Remember This

Production Compose is about boring reliability: clear images, private networks, persistent data, secrets, health, logs, and backups.

