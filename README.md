# Search Service Dev Container

This repository provides the Go development workspace and PostgreSQL with `vector` and `pg_trgm`. The [application repository](https://github.com/simple-seacher/service) pins a revision of this environment as its `.devcontainer` Git submodule.

## Quick start

You need Docker with Compose and VS Code with the Dev Containers extension. Run these commands from the root of an application checkout with `.devcontainer` initialized.

```bash
test -f .devcontainer/.env || cp .devcontainer/.env.example .devcontainer/.env
docker compose --env-file .devcontainer/.env -f .devcontainer/compose.yaml config --quiet
```

Open the application root in VS Code and select **Dev Containers: Reopen in Container**. Once it opens, run these checks inside the workspace terminal.

```bash
go version
golangci-lint version
PGPASSWORD="$DB_PASSWORD" psql --no-password \
  --host "$DB_HOST" --port "$DB_PORT" --username "$DB_USER" --dbname "$DB_NAME" \
  --command "SELECT extname FROM pg_extension WHERE extname IN ('vector', 'pg_trgm') ORDER BY extname;"
```

The query should list `pg_trgm` and `vector`.

## How it works

Compose mounts the application checkout into the workspace. The workspace reaches PostgreSQL through the Compose network. PostgreSQL keeps its data in a named volume, and its published host port binds to `127.0.0.1`.

```mermaid
flowchart LR
    VSCode[VS Code] --> Workspace[Go workspace]
    Checkout[Application checkout] -->|Bind mount| Workspace
    Workspace -->|Compose network| PostgreSQL[(PostgreSQL)]
    PostgreSQL --> Volume[(Local data volume)]
```

Use [`.env.example`](.env.example) as the template for your local `.env`. The [Dockerfile](Dockerfile) and [Compose configuration](compose.yaml) define tool versions and service defaults.

## CI

The `quality` job validates the configuration, builds the workspace image, and checks both PostgreSQL extensions in the running stack.

## Documentation

- [Search Service documentation](https://github.com/simple-seacher/documentation)
- [Application quick start](https://github.com/simple-seacher/service#quick-start)
