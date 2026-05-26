# 01 - Compose Big Picture

## What Docker Compose Is

Docker runs containers. Docker Compose runs a group of containers together.

Example: a real application may need:

- Nginx for web traffic.
- PostgreSQL for data.
- Redis for cache.
- Adminer for database viewing.

Without Compose, you run many long `docker run` commands. With Compose, you write one `compose.yaml` file and run:

```powershell
docker compose up
```

## Mental Model

```mermaid
flowchart TD
    A["Compose project"] --> B["service: nginx"]
    A --> C["service: postgres"]
    A --> D["service: redis"]
    A --> E["network: app_net"]
    A --> F["volume: db_data"]
    C --> F
    B --> E
    C --> E
    D --> E
```

## Important Words

- **Project**: one Compose application. The folder name often becomes the project name.
- **Service**: a container template, such as `postgres` or `nginx`.
- **Container**: the running instance created from a service.
- **Network**: private communication path between containers.
- **Volume**: persistent storage managed by Docker.
- **Config**: non-secret configuration file or value.
- **Secret**: sensitive value mounted as a file, such as a password.

## Small Example

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
```

Line by line:

- `services:` starts the list of services.
- `web:` is the service name.
- `image:` tells Docker which image to run.
- `ports:` publishes a container port to your machine.
- `"8080:80"` means host port `8080` goes to container port `80`.

## Real Production Note

Compose is excellent for local development, labs, internal tools, single-server deployments, and production-like testing. At high scale, teams often move to Kubernetes, Docker Swarm, ECS, Nomad, or managed platforms because they need multi-server scheduling, self-healing, autoscaling, and advanced rollout controls.

## Common Mistakes

- Thinking a service and a container are the same thing. A service is the definition; a container is the running result.
- Publishing every internal port. Usually only public entrypoints need `ports`.
- Removing volumes accidentally and losing database data.

## Mini Exercise

Write a Compose file with one `nginx` service and publish it on port `8080`.

## Remember This

Compose is a map of your application. It describes what should run and how the pieces connect.

