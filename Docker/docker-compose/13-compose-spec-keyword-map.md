# 13 - Compose Spec Keyword Map

This chapter explains Compose YAML like a small domain-specific language.

Do not memorize every keyword first. Learn the shape.

## The Big Shape

```yaml
name: my_project

services:
  service_name:
    service_keyword: value

networks:
  network_name:
    network_keyword: value

volumes:
  volume_name:
    volume_keyword: value

configs:
  config_name:
    config_keyword: value

secrets:
  secret_name:
    secret_keyword: value
```

The top-level keys describe the application. The nested keys describe one thing inside the application.

## The Main Rule

```mermaid
flowchart TD
    A["Top-level keyword"] --> B["What kind of resource?"]
    B --> C["Resource name"]
    C --> D["Settings for that resource"]
```

Example:

```yaml
services:
  db:
    image: postgres:16-alpine
```

Read it like this:

- `services`: I am defining app processes.
- `db`: one process is named `db`.
- `image`: this service runs the `postgres:16-alpine` image.

## Top-Level Keywords

| Keyword | Simple meaning | When you use it |
| --- | --- | --- |
| `name` | Project name | When you want a fixed Compose project name |
| `services` | Containers/processes | Almost every Compose file |
| `networks` | Communication paths | When services need controlled communication |
| `volumes` | Persistent storage | Databases, uploads, cached data |
| `configs` | Non-secret files | Nginx config, app config |
| `secrets` | Sensitive files | Passwords, tokens, certificates |
| `include` | Bring in another Compose file | Large projects split across teams/files |

`services` is required. The others are used only when needed.

## Service Keywords

Service keywords answer one question:

> How should this container run?

Common service keywords:

| Keyword | Simple meaning |
| --- | --- |
| `image` | Use an existing image |
| `build` | Build an image from source |
| `command` | Override the default command |
| `entrypoint` | Override the startup program |
| `ports` | Publish container ports to host |
| `expose` | Document internal container ports |
| `environment` | Send environment variables into the container |
| `env_file` | Load environment variables from a file |
| `volumes` | Mount storage into the container |
| `networks` | Attach the service to networks |
| `configs` | Mount non-secret config files |
| `secrets` | Mount secret files |
| `depends_on` | Start after another service condition |
| `healthcheck` | Tell Compose how to check health |
| `restart` | Restart policy |
| `profiles` | Start only when a profile is enabled |
| `labels` | Metadata for tools |
| `logging` | Logging driver/settings |
| `read_only` | Make the container filesystem read-only |
| `tmpfs` | Temporary memory filesystem mount |

## How To Decide Which Keyword To Use

Ask these questions in order:

1. What process do I need? Use `services`.
2. Existing image or local Dockerfile? Use `image` or `build`.
3. Does outside traffic need to reach it? Use `ports`.
4. Do only other containers need to reach it? Use `networks` and maybe `expose`.
5. Does it need persistent data? Use `volumes`.
6. Does it need non-secret files? Use `configs`.
7. Does it need passwords or tokens? Use `secrets`.
8. Does startup order matter? Use `depends_on` with `healthcheck`.
9. Should it recover after failure? Use `restart`.
10. Is it optional tooling? Use `profiles`.

## Example With Keyword Meaning

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - private
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  db_data:

networks:
  private:
    internal: true

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

Meaning:

- `db` is a service.
- It runs PostgreSQL.
- It receives database settings through `environment`.
- It reads the password from a secret file.
- It stores database files in `db_data`.
- It joins only the `private` network.
- It has a healthcheck.
- It restarts unless manually stopped.

## Top-Level Vs Service-Level

This is a common confusion.

Top-level defines a resource:

```yaml
volumes:
  db_data:
```

Service-level uses that resource:

```yaml
services:
  db:
    volumes:
      - db_data:/var/lib/postgresql/data
```

Same idea for `networks`, `configs`, and `secrets`.

## Short Syntax Vs Long Syntax

Compose often allows short and long forms.

Short:

```yaml
ports:
  - "8080:80"
```

Long:

```yaml
ports:
  - target: 80
    published: "8080"
    protocol: tcp
```

For beginners, use short syntax when it is obvious. Use long syntax when you need extra options.

## Why Some Keywords Feel Random

They are not random. They come from different domains:

- Container runtime: `image`, `command`, `entrypoint`, `environment`.
- Networking: `ports`, `expose`, `networks`, `aliases`.
- Storage: `volumes`, `tmpfs`, `read_only`.
- Operations: `healthcheck`, `restart`, `logging`, `depends_on`.
- Security/config: `secrets`, `configs`, `cap_drop`, `security_opt`.
- Deployment platforms: `deploy`, `placement`, `resources`, `replicas`.

## Important Spec Reality

The Compose Specification defines many attributes, but not every Compose implementation supports every attribute in the same way. Docker Compose supports the common local Docker workflow very well. Some deployment-focused keys are platform-dependent.

So the safe habit is:

```powershell
docker compose config
```

This tells you what Docker Compose understood.

## Remember This

Compose YAML is not just YAML. YAML is the grammar. Compose keywords are the vocabulary. The Compose Specification is the dictionary.

