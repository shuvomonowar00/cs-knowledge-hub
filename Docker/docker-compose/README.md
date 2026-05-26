# Docker Compose Mastery

This folder is a beginner-to-advanced Docker Compose course. The goal is simple: learn the syntax, understand the mental model, and practice the patterns used in real systems.

Official references used for this course:

- Docker Compose overview: https://docs.docker.com/compose/
- Compose Specification website: https://www.compose-spec.io/
- Compose Specification source: https://github.com/compose-spec/compose-spec/blob/main/spec.md
- Compose application model: https://docs.docker.com/compose/intro/compose-application-model/
- Compose file reference: https://docs.docker.com/compose/compose-file/
- Services reference: https://docs.docker.com/reference/compose-file/services/
- Secrets reference: https://docs.docker.com/reference/compose-file/secrets/
- Environment variable best practices: https://docs.docker.com/compose/how-tos/environment-variables/best-practices/
- Production guidance: https://docs.docker.com/compose/how-tos/production/

## How To Study

Read the chapters in order first. Then run the examples.

1. [Compose Big Picture](01-compose-big-picture.md)
2. [YAML And Compose Syntax](02-yaml-and-compose-syntax.md)
3. [Compose File Anatomy](03-compose-file-anatomy.md)
4. [Services Deep Dive](04-services-deep-dive.md)
5. [Networking](05-networking.md)
6. [Volumes, Configs, Secrets](06-volumes-configs-secrets.md)
7. [Environment And Overrides](07-environment-and-overrides.md)
8. [Production Compose](08-production-compose.md)
9. [DevOps Lab Stack](09-devops-lab-stack.md)
10. [Scaling And Limits](10-scaling-and-limits.md)
11. [Debugging And Troubleshooting](11-debugging-troubleshooting.md)
12. [Reference Cheatsheet](12-reference-cheatsheet.md)
13. [Compose Spec Keyword Map](13-compose-spec-keyword-map.md)

## Practical Examples

- [01 Basic Compose](examples/01-basic-compose/README.md)
- [02 Networking](examples/02-networking/README.md)
- [03 Volumes Secrets](examples/03-volumes-secrets/README.md)
- [04 Overrides](examples/04-overrides/README.md)
- [05 DevOps Lab Production Like](examples/05-devops-lab-production-like/README.md)

## Core Commands

```powershell
docker compose up
docker compose up -d
docker compose down
docker compose ps
docker compose logs -f
docker compose exec SERVICE sh
docker compose config
docker compose pull
docker compose build
docker compose up --scale SERVICE=3
```

## The One Sentence Model

A Compose file describes one application made of many services, plus the networks, volumes, configs, and secrets those services need.
