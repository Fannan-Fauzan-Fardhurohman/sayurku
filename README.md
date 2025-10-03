# micro-sayur

Monorepo of microservices for the micro-sayur project.

This repository contains multiple Go microservices that together implement the micro-sayur application. Each service is designed to be run independently and contains its own configuration, migrations and entrypoints.

## Services

- `notification-service`
- `order-service`
- `payment-service`
- `product-service`
- `user-service`

## Quick goals of this README

- Provide a fast local development checklist.
- Describe how to run database migrations for services.
- Show example environment variables and common commands.

## Prerequisites

- Go (the `user-service/go.mod` lists `go 1.25.1`).
- PostgreSQL (migrations use Postgres-compatible SQL with `SERIAL`).
- Redis (optional, for caching/session where used).
- RabbitMQ (message broker for pub/sub between services).
- `golang-migrate` CLI (recommended) for applying migrations.

Install `golang-migrate` on macOS:

```bash
brew update
brew install golang-migrate
migrate -version
```

Or via Go toolchain:

```bash
go install github.com/golang-migrate/migrate/v4/cmd/migrate@latest
export PATH=$PATH:$(go env GOPATH)/bin
migrate -version
# add the export to ~/.zshrc for persistence
```

## Repository layout (important paths)

- `user-service/`
  - `go.mod` (module + Go version)
  - `cmd/` (service entrypoint)
  - `config/` (configuration helpers)
  - `database/migrations/` (SQL migrations)

The `user-service/database/migrations` folder contains the following up migrations:

- `000001_create_users_table.up.sql` — creates `users` table (id, name, email, password, phone, photo, address, lat, lng, is_verified, timestamps)
- `000002_create_roles_table.up.sql` — creates `roles` table
- `000003_create_user_role_table.up.sql` — creates `user_role` table with FKs to `users` and `roles`

## Environment variables (examples)

Create a `.env` or export these per-service. Adjust names if your code uses different keys.

```env
# Database
DATABASE_URL="postgres://dbuser:dbpass@localhost:5432/micro_sayur_user?sslmode=disable"
PORT=8080

# Optional caches/brokers
REDIS_URL="redis://localhost:6379/0"
RABBITMQ_URL="amqp://guest:guest@localhost:5672/"

# Security
JWT_SECRET="replace-with-a-secure-secret"
JWT_EXPIRE_HOURS=72

ENV=development
LOG_LEVEL=debug
```

## Database migrations (example)

Apply migrations for `user-service` (Postgres example):

```bash
cd user-service
migrate -path ./database/migrations -database "postgres://dbuser:dbpass@localhost:5432/micro_sayur_user?sslmode=disable" up
```

To rollback the last migration:

```bash
migrate -path ./database/migrations -database "postgres://dbuser:dbpass@localhost:5432/micro_sayur_user?sslmode=disable" down 1
```

Notes:
- Migrations use Postgres-specific SQL (SERIAL). Adapt if you use another RDBMS.
- If migrate isn't installed, follow the install steps above.

## Run a service locally

General Go pattern (adjust if the service's `cmd/` layout differs):

```bash
# from the service folder
cd user-service
export $(cat .env | xargs) # or use a dotenv tool
go run ./cmd

# or build then run
go build -o bin/user-service ./cmd
./bin/user-service
```

Check the specific service `cmd/` folder for custom flags or alternate entrypoints.

## Build all services (example)

```bash
cd user-service
go build ./...

cd ../product-service
go build ./...
```

You can script this with a small shell script or Makefile if you build often.

## Tests & linting

Run tests for a service:

```bash
cd user-service
go test ./...
```

Linting example (with `golangci-lint`):

```bash
brew install golangci-lint
golangci-lint run ./...
```

## Contributing & workflow

- Create feature branches from `main`.
- Run tests and linters before opening PRs.
- Add migrations under the service's `database/migrations` with ordered numeric prefixes.

## Suggested next steps (optional)

- Add a root `docker-compose.yml` to spin Postgres, Redis, RabbitMQ and services for local integration testing.
- Add per-service `.env.example` files.
- Add a `Makefile` with common tasks: `build`, `run`, `migrate`, `test`.

If you'd like, I can create a `docker-compose.yml` and `.env.example` files for the services — tell me which services to include and I'll add them.

---

Generated: README for the repository based on inspected `user-service` files and migrations.
