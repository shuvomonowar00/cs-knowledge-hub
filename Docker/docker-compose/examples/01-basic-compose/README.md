# Example 01 - Basic Compose

This example runs one Nginx container.

## Run

```powershell
docker compose up -d
docker compose ps
docker compose logs web
docker compose down
```

Open:

```text
http://localhost:8080
```

## Important Lines

- `services.web`: defines one service named `web`.
- `image`: uses the official Nginx image.
- `ports`: maps your computer's port `8080` to container port `80`.
- `restart: unless-stopped`: restarts the service after failure or reboot unless you stop it manually.

