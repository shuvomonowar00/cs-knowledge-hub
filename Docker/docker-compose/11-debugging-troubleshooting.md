# 11 - Debugging And Troubleshooting

Debugging Compose is mostly checking the final config, container state, logs, networks, and volumes.

## Validate The File

```powershell
docker compose config
```

This shows the final resolved Compose configuration.

## See Running Services

```powershell
docker compose ps
```

## Read Logs

```powershell
docker compose logs
docker compose logs -f db
docker compose logs --tail=100 web
```

## Enter A Container

```powershell
docker compose exec web sh
```

If the image has Bash:

```powershell
docker compose exec web bash
```

## Test DNS Between Containers

From one container:

```sh
getent hosts db
```

or:

```sh
ping db
```

Some minimal images do not include `ping`.

## Check Volumes

```powershell
docker volume ls
docker volume inspect VOLUME_NAME
```

## Common Problems

Port already used:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Fix: change host port or stop the other process.

Database not ready:

```text
connection refused
```

Fix: add healthcheck, `depends_on` condition, and app retry logic.

Bad YAML:

```text
mapping values are not allowed
```

Fix: check indentation and quoting.

## Real Production Note

Good production debugging starts before failure: add healthchecks, useful logs, clear service names, and backup/restore notes.

## Mini Exercise

Run `docker compose config` on every example folder and read the final output.

## Remember This

Before guessing, ask Compose what it understood: `docker compose config`.

