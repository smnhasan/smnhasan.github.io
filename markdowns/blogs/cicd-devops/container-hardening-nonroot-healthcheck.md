---
title: "Container Hardening: Non-Root Users and Healthchecks"
parent: "CI/CD & DevOps"
grand_parent: "Blog"
nav_order: 2
---

# Container Hardening: Non-Root Users and Healthchecks

## Learning Objectives
- Explain why containers should never run application processes as root
- Configure a non-root user inside a Dockerfile correctly
- Add a `HEALTHCHECK` instruction and understand how orchestrators consume it
- Recognize the security and reliability gap left when either is skipped

## Why This Matters
A container is not a security boundary by default — it shares the host kernel with every other container on the node. If a process inside a container runs as root and an attacker finds a container-escape vulnerability (or even just a writable host mount), root inside the container can become root on the host. Separately, most production environments don't just run containers, they run *orchestrated* containers — Kubernetes, ECS, Nomad — and those systems need a reliable signal of "is this instance actually working," not just "is the process still running." A crashed process is easy to detect; a process that's alive but permanently stuck (deadlocked, out of DB connections, wedged on a downstream dependency) is not, unless the container tells the orchestrator explicitly.

## The Concept
**Non-root by default.** Every Dockerfile should create a dedicated, unprivileged user and switch to it with `USER` before the entrypoint runs. This limits the blast radius of a compromised process: it can't bind to privileged ports, can't write to most of the filesystem, and can't escalate as easily even if the container boundary is breached.

**Healthchecks.** The `HEALTHCHECK` instruction (or an orchestrator-native equivalent, like a Kubernetes `readinessProbe`/`livenessProbe`) defines a command the runtime periodically executes inside the container. Based on its exit code, the runtime marks the container `healthy` or `unhealthy`. Orchestrators use this to decide whether to route traffic to an instance, restart it, or hold off during a rolling deploy until the new version is actually ready.

## Code Example
A hardened Dockerfile for a fictional service called `parcelping`:

```dockerfile
FROM python:3.12-slim AS runtime

# Create an unprivileged, dedicated user/group instead of using root
RUN groupadd --gid 10001 parcelping \
    && useradd --uid 10001 --gid parcelping --shell /usr/sbin/nologin --no-create-home parcelping

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Ensure the app's own files are owned by the non-root user, not root
RUN chown -R parcelping:parcelping /app

USER parcelping
EXPOSE 8000

HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request,sys; \
    sys.exit(0) if urllib.request.urlopen('http://localhost:8000/healthz', timeout=2).status == 200 else sys.exit(1)"

ENTRYPOINT ["python", "-m", "parcelping.server"]
```

Key details:
- The user is created with a fixed numeric UID (`10001`) rather than a name-only user, so Kubernetes `securityContext.runAsUser` checks and filesystem ownership stay predictable across rebuilds.
- `--no-create-home` and `--shell /usr/sbin/nologin` reduce the account to exactly what's needed — no shell login, no home directory to write into.
- `HEALTHCHECK` has a `--start-period` grace window so a slow-starting app isn't marked unhealthy before it's finished booting.

In Kubernetes, the equivalent (and more commonly used in production) is expressed on the Pod spec instead of the image:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  allowPrivilegeEscalation: false
readinessProbe:
  httpGet:
    path: /healthz
    port: 8000
  initialDelaySeconds: 10
  periodSeconds: 15
livenessProbe:
  httpGet:
    path: /healthz
    port: 8000
  periodSeconds: 20
  failureThreshold: 3
```

## Common Pitfalls
- Adding `USER appuser` but never `chown`-ing the files that user needs to write, causing `PermissionError` at runtime.
- Writing a `HEALTHCHECK`/probe that only checks "process is up" (e.g., pings `/`) instead of an endpoint that verifies real dependencies like the database connection.
- Setting `livenessProbe` and `readinessProbe` to the exact same strict check, causing a slow downstream dependency to trigger unnecessary pod restarts instead of just removal from the load balancer.
- Forgetting `allowPrivilegeEscalation: false` and `runAsNonRoot: true` at the orchestrator level — a Dockerfile `USER` line alone can still be overridden at runtime.
- Setting `--start-period` too short for a JVM or cold-cache service, causing false "unhealthy" flaps right after deploy.

## Try It Yourself
Take a container image you run (or the `orderflow-api` example from a multi-stage build exercise) and add both a non-root user and a `HEALTHCHECK` that hits a real `/healthz` endpoint. Run `docker inspect --format='{{json .State.Health}}' <container>` after starting it to watch the health status transition from `starting` to `healthy`.

## Further Reading
- Docker official docs: "Dockerfile reference — HEALTHCHECK" and "USER"
- Kubernetes docs: "Configure Liveness, Readiness and Startup Probes"
- NIST SP 800-190, "Application Container Security Guide"

## Key Takeaways
- Never run a container's main process as root; create a fixed-UID unprivileged user.
- `HEALTHCHECK`/probes give orchestrators a real signal beyond "process exists."
- Readiness and liveness serve different purposes — don't conflate them.
- Hardening is layered: Dockerfile-level `USER` plus orchestrator-level `securityContext` together, not either alone.
