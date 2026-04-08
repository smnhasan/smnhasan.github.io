---
title: "Docker Compose for Local Development Environments"
parent: "CI/CD & DevOps"
grand_parent: "Blog"
nav_order: 10
---

# Docker Compose for Local Development Environments

## Learning Objectives
- Model a multi-service application's local dependencies with Docker Compose
- Configure persistent volumes, healthchecks, and service dependencies between containers
- Bring up an entire local environment with a single command
- Understand the boundary between Compose (local/dev) and orchestrators (production)

## Why This Matters
A realistic service rarely runs alone — it needs a database, a cache, maybe an object store or a message queue. Historically, getting a new engineer to a working local environment meant a page of manual setup instructions: install Postgres locally, install Redis locally, configure ports, hope nothing conflicts with something else already running on the machine. Docker Compose replaces that with a single declarative file describing every service the application needs, their configuration, and how they depend on each other — and a single command to bring the whole thing up, identically, on any machine with Docker installed.

## The Concept
A `docker-compose.yml` file declares a set of `services`, each mapping to a container, plus shared `volumes` (for data that should persist across container restarts) and `networks` (so services can reach each other by name). Compose starts services respecting `depends_on` ordering, and — critically — `depends_on` alone only waits for a container to *start*, not for the application inside it to be *ready*. Pairing `depends_on: condition: service_healthy` with a `healthcheck` on the dependency is what actually gets you "wait until Postgres can accept connections" rather than "wait until the Postgres container process exists."

The resulting environment is disposable and reproducible: `docker compose up` to start everything, `docker compose down -v` to tear it all down including data volumes, with no leftover state on the host machine.

## Code Example
A `docker-compose.yml` for a fictional service called `streamplay-service`, with a Postgres database, a Redis cache, and an S3-compatible object store for local development:

```yaml
# docker-compose.yml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://streamplay:devpass@db:5432/streamplay
      REDIS_URL: redis://cache:6379/0
      OBJECT_STORE_ENDPOINT: http://objectstore:9000
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
      objectstore:
        condition: service_healthy
    volumes:
      - .:/app          # live-reload source code into the container

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: streamplay
      POSTGRES_PASSWORD: devpass
      POSTGRES_DB: streamplay
    ports:
      - "5432:5432"
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U streamplay"]
      interval: 5s
      timeout: 3s
      retries: 5

  cache:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  objectstore:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: devuser
      MINIO_ROOT_PASSWORD: devpassword
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - objectstore-data:/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  db-data:
  objectstore-data:
```

Bringing up the whole environment:

```bash
# Start everything, rebuilding the api image if the Dockerfile changed
docker compose up --build

# Run in the background instead
docker compose up -d

# Tear down containers AND delete persisted volumes (a true clean slate)
docker compose down -v
```

Because `api` declares `condition: service_healthy` on all three dependencies, the application container won't even start until Postgres, Redis, and the object store have each reported healthy — eliminating the classic "app crashed because the database wasn't ready yet" flake on a fresh `up`.

## Common Pitfalls
- Relying on plain `depends_on` (without `condition: service_healthy`) and assuming it means "wait until ready" — it only waits for the container process to start.
- Not defining a `healthcheck` on stateful services at all, which silently degrades `condition: service_healthy` dependents back to start-order-only behavior.
- Forgetting named `volumes` for stateful services, so `docker compose down` (even without `-v`) combined with container removal loses data unexpectedly on some setups — be explicit about what should and shouldn't persist.
- Hardcoding host ports that collide with services already running on a developer's machine — consider making host-side ports configurable via `.env` and `${VAR:-default}` syntax.
- Committing real secrets into `docker-compose.yml` — even "dev" credentials should be distinguishable as non-production and ideally sourced from a git-ignored `.env` file.

## Try It Yourself
Write a `docker-compose.yml` with two services: a simple web app of your choice and a Postgres database it depends on. Add a `healthcheck` to Postgres and a `depends_on: condition: service_healthy` on the app. Run `docker compose up`, then intentionally break the healthcheck command and observe the app container refusing to start.

## Further Reading
- Docker official docs: "Compose file reference" (docs.docker.com/compose/compose-file)
- Docker official docs: "Control startup and shutdown order in Compose"
- "Docker Deep Dive" by Nigel Poulton, chapter on Compose

## Key Takeaways
- Docker Compose turns a multi-service local environment into one declarative file and one command.
- `depends_on` alone only sequences container starts — pair it with `healthcheck` + `condition: service_healthy` for real readiness.
- Named volumes control exactly what data survives a teardown, keeping environments reproducible.
- Compose is a local/dev tool — it complements, but does not replace, a production orchestrator like Kubernetes.
