---
title: "Pre-Deploy Database Migrations as Kubernetes Jobs"
parent: "CI/CD & DevOps"
grand_parent: "Blog"
nav_order: 7
---

# Pre-Deploy Database Migrations as Kubernetes Jobs

## Learning Objectives
- Understand the race condition between rolling app deployments and schema changes
- Model a database migration as a Kubernetes `Job` that must complete before rollout
- Wire a migration Job into a deploy pipeline with a blocking wait
- Recognize when this pattern is insufficient and stronger techniques are needed

## Why This Matters
When an application deployment rolls out at the same time as (or after) a database migration, there's a window where old application pods, new application pods, and a changing schema all coexist. If the new schema removes a column the old code still selects, or the old code writes rows the new schema now considers invalid, requests fail unpredictably during the rollout — sometimes only in a subset of pods, making it maddening to diagnose. Running migrations as a discrete, blocking step *before* the application deployment starts rolling out removes this ambiguity: the schema is fully migrated before any new pod is even scheduled.

## The Concept
A Kubernetes `Job` (as opposed to a `Deployment`) runs a pod to completion exactly once (or a fixed number of times) and then stops — it's designed for finite, one-off work rather than a long-running service. Using a `Job` for migrations gives you: a real completion signal (`kubectl wait --for=condition=complete`), a retry count (`backoffLimit`) if the migration container crashes transiently, and a clean separation from the long-running `Deployment` resource that serves traffic.

The deploy pipeline's job is to run this Job and *block* on its success before touching the `Deployment` at all. If the migration fails, the pipeline stops there — the old application version keeps serving traffic against the unmigrated (and still-compatible) schema, and nothing new is rolled out.

## Diagram
```mermaid
sequenceDiagram
    participant P as Deploy pipeline
    participant J as Migration Job
    participant D as DB
    participant A as App Deployment

    P->>J: kubectl apply -f migrate-job.yaml
    J->>D: Run migrations
    D-->>J: Success
    P->>J: kubectl wait --for=condition=complete
    Note over P: Only proceeds on success
    P->>A: kubectl set image / apply Deployment
    A->>D: New pods query migrated schema
```

## Code Example
A migration Job manifest for a fictional service called `ledgerly`:

```yaml
# k8s/migrate-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: ledgerly-migrate-{{IMAGE_TAG}}
  namespace: ledgerly-production
spec:
  backoffLimit: 2
  activeDeadlineSeconds: 300
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: ghcr.io/acme/ledgerly:{{IMAGE_TAG}}
          command: ["python", "manage.py", "migrate", "--noinput"]
          envFrom:
            - secretRef:
                name: ledgerly-db-credentials
```

The pipeline step that applies it and blocks:

```bash
#!/usr/bin/env bash
set -euo pipefail

IMAGE_TAG="$1"
sed "s/{{IMAGE_TAG}}/${IMAGE_TAG}/g" k8s/migrate-job.yaml | kubectl apply -f -

job_name="ledgerly-migrate-${IMAGE_TAG}"

if ! kubectl wait --for=condition=complete \
      "job/${job_name}" \
      --namespace=ledgerly-production \
      --timeout=280s; then
  echo "Migration job failed or timed out — aborting deploy" >&2
  kubectl logs "job/${job_name}" --namespace=ledgerly-production
  exit 1
fi

echo "Migration succeeded — proceeding to deploy the application"
kubectl set image deployment/ledgerly \
  ledgerly=ghcr.io/acme/ledgerly:"${IMAGE_TAG}" \
  --namespace=ledgerly-production
kubectl rollout status deployment/ledgerly --namespace=ledgerly-production
```

Note that `kubectl wait --for=condition=complete` returns a non-zero exit code both on Job failure and on timeout, and because of `set -e`, the script naturally stops before reaching the `kubectl set image` line — the application `Deployment` is never touched if the migration didn't succeed.

In a CI/CD platform, the same shape often appears as an explicit Helm `pre-install`/`pre-upgrade` hook, or an Argo Rollouts `PreSync` hook, but the underlying mechanic is identical: a blocking Job gates the Deployment update.

## Common Pitfalls
- Applying the migration Job without a unique name per run (e.g., omitting the image tag/commit SHA), so a re-run collides with a completed Job of the same name and `kubectl apply` fails.
- Forgetting `activeDeadlineSeconds`/a wait `--timeout`, so a wedged migration blocks the pipeline indefinitely instead of failing fast.
- Writing migrations that aren't backward-compatible with the *currently running* old application version — a migration Job running before rollout still overlaps briefly with old pods, so drop-column-and-immediately-rename patterns need an expand/contract approach across two deploys, not one.
- Not cleaning up completed Job objects, letting them accumulate and eventually hit namespace object limits — set a `ttlSecondsAfterFinished` on the Job spec.
- Assuming `restartPolicy: Never` plus `backoffLimit` protects against partial migrations — a migration that fails halfway through a non-transactional script can leave the schema in a half-applied state; use a migration tool that wraps changes in transactions where the database supports it.

## Try It Yourself
Write a Kubernetes Job manifest that runs `echo "migrating..." && sleep 5 && echo "done"`, apply it to a local cluster (kind or minikube), and use `kubectl wait --for=condition=complete` in a small script that only prints "deploying app" after the wait succeeds. Then change the container command to `exit 1` and observe the script correctly refusing to proceed.

## Further Reading
- Kubernetes docs: "Jobs — Run to Completion"
- Kubernetes docs: "kubectl wait" command reference
- Martin Fowler, "Evolutionary Database Design" (on expand/contract migration patterns for zero-downtime schema changes)

## Key Takeaways
- Running migrations as a blocking pre-deploy step removes the race between schema changes and rolling application pods.
- A Kubernetes `Job` (not a `Deployment`) is the right primitive for one-off, run-to-completion work like migrations.
- The pipeline must actually block and check the Job's exit condition — a fire-and-forget `kubectl apply` provides no safety.
- For true zero-downtime schema changes, pair this pattern with expand/contract migrations so old and new app versions can both run against the schema during the brief overlap.
