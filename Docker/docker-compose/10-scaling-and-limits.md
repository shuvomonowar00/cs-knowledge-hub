# 10 - Scaling And Limits

Compose can scale services:

```powershell
docker compose up -d --scale worker=3
```

This creates three containers from the `worker` service.

## Stateless Vs Stateful

Stateless services are easier to scale:

- Web APIs.
- Workers.
- Background processors.

Stateful services are harder:

- Databases.
- Queues.
- File storage.

## Important Port Rule

This does not scale well:

```yaml
ports:
  - "8080:80"
```

If you scale this service to 3 containers, all containers cannot bind host port `8080`.

Better pattern:

```yaml
services:
  proxy:
    ports:
      - "8080:80"
  app:
    expose:
      - "8000"
```

The proxy is public. App replicas stay internal.

## Load Balancing

Compose networking can resolve service names, but production-grade load balancing and rollout behavior are limited compared with orchestrators.

## When Compose Is Enough

- Learning.
- Local development.
- CI integration tests.
- Single-server deployment.
- Internal tools.
- Small production systems with clear operational ownership.

## When To Move Beyond Compose

Move to Kubernetes, ECS, Swarm, Nomad, or a managed platform when you need:

- Multi-server scheduling.
- Autoscaling.
- Rolling updates with advanced controls.
- Self-healing across machines.
- Service mesh.
- Central secret/config management.
- Strong platform-level observability.

## Common Mistakes

- Scaling a database by running more containers.
- Publishing the same host port from multiple replicas.
- Assuming Compose gives Kubernetes-style orchestration.

## Mini Exercise

Create a `worker` service and scale it to 3 replicas.

## Remember This

Compose can scale containers on one Docker environment, but high-scale production needs more platform features.

