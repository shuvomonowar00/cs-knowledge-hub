# Example 03 - Volumes And Secrets

This example runs PostgreSQL with:

- A named volume for database data.
- A secret file for the database password.

## Run

```powershell
docker compose config
docker compose up -d
docker compose ps
docker compose down
```

To remove the database volume too:

```powershell
docker compose down -v
```

Be careful: `down -v` deletes named volumes for this project.

## Important Lines

- `POSTGRES_PASSWORD_FILE` tells PostgreSQL to read the password from a file.
- `secrets.db_password.file` points to the local secret file.
- `db_data` keeps PostgreSQL data after the container is recreated.

