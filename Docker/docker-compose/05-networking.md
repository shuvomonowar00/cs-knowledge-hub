# 05 - Networking

Compose creates a default network automatically. Services on the same network can reach each other by service name.

## Default Network

```yaml
services:
  web:
    image: nginx:1.27-alpine
  db:
    image: postgres:16-alpine
```

Inside `web`, the database hostname is:

```text
db
```

Not `localhost`. `localhost` means "inside this same container."

## Custom Networks

```yaml
services:
  proxy:
    image: nginx:1.27-alpine
    networks:
      - public
      - private

  db:
    image: postgres:16-alpine
    networks:
      - private

networks:
  public:
  private:
    internal: true
```

```mermaid
flowchart LR
    Internet --> Proxy["proxy service"]
    Proxy --> Private["private network"]
    Private --> DB["db service"]
    Private --> Redis["redis service"]
```

## Public Vs Private

- Public entrypoint: usually Nginx, Traefik, Caddy, or an API gateway.
- Private services: databases, caches, workers, internal APIs.

## Ports And Networks

`ports` publishes a container port to your host. Networks are for container-to-container communication.

```yaml
ports:
  - "8080:80"
```

If a service only needs internal access, do not publish it.

## Real Production Note

Use network boundaries to reduce risk. A database usually belongs on a private/internal network. Only the reverse proxy should expose public ports.

## Common Mistakes

- Using `localhost` to connect from one container to another.
- Publishing `5432:5432` for PostgreSQL when only app containers need database access.
- Putting every service on every network.

## Mini Exercise

Create two networks: `public` and `private`. Put Nginx on both and PostgreSQL only on `private`.

## Remember This

In Compose, service names become DNS names.

