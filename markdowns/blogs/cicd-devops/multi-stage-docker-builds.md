---
title: "Multi-Stage Docker Builds"
parent: "CI/CD & DevOps"
grand_parent: "Blog"
nav_order: 1
---

# Multi-Stage Docker Builds

## Learning Objectives
- Understand why build-time dependencies should never ship in a production image
- Write a Dockerfile with separate `builder` and runtime stages
- Use `COPY --from=<stage>` to carry only compiled artifacts forward
- Measure and reduce final image size and attack surface

## Why This Matters
Compiling an application usually requires a much bigger toolchain than running it: compilers, headers, build caches, dev dependencies, and sometimes an entire SDK. If you build and run in the same image, all of that ships to production. That means a larger image to pull on every deploy, a slower cold start, and a bigger attack surface — every extra package is a potential CVE. Multi-stage builds solve this by letting a heavyweight "builder" stage do the compiling, then copying only the finished artifacts into a slim final image that never sees the build tools at all.

## The Concept
A multi-stage Dockerfile declares more than one `FROM` line, each starting a new, independent build stage. Earlier stages can be named with `AS <name>` and referenced later. The final stage in the file is the one that gets tagged and pushed — everything from earlier stages is discarded unless explicitly copied forward with `COPY --from=<name> <src> <dst>`.

This lets you use a full-featured base image (with a compiler, package manager, and build cache) for the stage that produces the artifact, and a minimal base image (like `distroless`, `alpine`, or `slim`) for the stage that actually runs it. Docker's layer caching still applies per stage, so unrelated stages (e.g., a stage that only fetches dependencies) can be cached independently of application code changes.

## Diagram
```mermaid
flowchart LR
    A[Source code] --> B[builder stage\nFROM golang:1.22]
    B -->|go build| C[compiled binary]
    C -->|COPY --from=builder| D[final stage\nFROM gcr.io/distroless/static]
    D --> E[Pushed image\n~15MB]
```

## Code Example
Here is a multi-stage Dockerfile for a fictional Go service called `orderflow-api`:

```dockerfile
# --- Stage 1: builder ---
FROM golang:1.22-bookworm AS builder
WORKDIR /src

# Cache module downloads separately from source changes
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build \
      -ldflags="-s -w" \
      -o /out/orderflow-api ./cmd/orderflow-api

# --- Stage 2: runtime ---
FROM gcr.io/distroless/static-debian12:nonroot AS runtime
WORKDIR /app

COPY --from=builder /out/orderflow-api /app/orderflow-api

USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app/orderflow-api"]
```

The `builder` stage has the full Go toolchain (hundreds of MB). The `runtime` stage starts from `distroless/static`, which has no shell, no package manager, and no compiler — just enough C library support to run a static binary. The final image contains a single ~10-15MB binary plus a minimal base layer.

You can build and inspect the size difference directly:

```bash
docker build -t orderflow-api:latest .
docker images orderflow-api:latest
# REPOSITORY     TAG      SIZE
# orderflow-api  latest   14.8MB
```

Compare that to a naive single-stage build using `golang:1.22-bookworm` as the runtime base, which would weigh in above 900MB.

For interpreted languages the same pattern applies: a `builder` stage installs dependencies into a virtualenv or `node_modules`, and the final stage copies only that directory plus source files into a slim base image, skipping compilers and dev-only packages.

## Common Pitfalls
- Forgetting `--from=<stage>` and accidentally copying from the host filesystem instead of a prior stage.
- Using a distroless or scratch final image but forgetting the binary needs to be statically linked (`CGO_ENABLED=0`), causing a runtime "exec format" or missing shared library error.
- Leaving build secrets (API tokens, private registry credentials) baked into an intermediate layer — use `RUN --mount=type=secret` instead of `ARG`/`ENV` for anything sensitive.
- Not pruning dev dependencies before copying a `node_modules` or `site-packages` directory forward, silently reintroducing bloat.
- Naming stages inconsistently across a large Dockerfile, making `--from=` references hard to follow — always name every stage explicitly.

## Try It Yourself
Take any existing single-stage Dockerfile you have (or write a small "hello world" HTTP server in a language of your choice). Convert it into a two-stage build: one stage that installs/builds, and a second, minimal stage that only copies the final artifact. Compare `docker images` output before and after.

## Further Reading
- Docker official docs: "Multi-stage builds" (docs.docker.com/build/building/multi-stage)
- Google's `distroless` project documentation (GitHub: GoogleContainerTools/distroless)
- "Docker Deep Dive" by Nigel Poulton, chapter on image building best practices

## Key Takeaways
- Multi-stage builds separate "what it takes to build" from "what it takes to run."
- Only the final `FROM` stage ships; everything else is build-time scaffolding.
- Smaller runtime images mean fewer CVEs, faster pulls, and faster deploys.
- The same pattern applies across languages: compile/install heavy, ship light.
