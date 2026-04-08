---
title: "Makefile-Driven Deployment Pipelines"
parent: "CI/CD & DevOps"
grand_parent: "Blog"
nav_order: 6
---

# Makefile-Driven Deployment Pipelines

## Learning Objectives
- Use a Makefile to express a deployment pipeline as ordered, dependent targets
- Leverage `.PHONY` targets and target dependencies to avoid duplicated steps
- Parameterize a Makefile with variables for environment-specific deploys
- Understand when a Makefile is the right level of tooling versus a full CI/CD platform

## Why This Matters
A deployment usually isn't one action — it's a sequence: build an image, push it to a registry, update cluster configuration, run database migrations, then roll out the new application version. When that sequence lives only as tribal knowledge ("first run this script, then that one, then remember to..."), it's fragile and hard to onboard new engineers into. A Makefile gives you a single, versioned, self-documenting entry point where each step is a named target, steps declare what they depend on, and `make <target>` runs exactly the right subset — whether that's the whole pipeline or just one stage during debugging.

## The Concept
`make` predates modern CI/CD by decades, but its core mechanic — targets, prerequisites, and recipes — maps naturally onto deployment pipelines. A target like `deploy: push migrate` says "before running the `deploy` recipe, make sure `push` and `migrate` have run." Because targets like `deploy` don't produce a file (they perform an action), they're declared `.PHONY` so `make` doesn't try to skip them based on file timestamps. Variables (`IMAGE_TAG ?= $(shell git rev-parse --short HEAD)`) let the same Makefile parameterize per-environment or per-commit values without duplicating logic.

This isn't a replacement for a CI/CD platform — a Makefile has no built-in concept of parallel runners, secrets management, or approval gates. It's the *glue* that CI calls (`make deploy`) so the actual sequence of operations is defined once, is runnable identically on a laptop and in CI, and isn't duplicated across YAML and shell scripts.

## Diagram
```mermaid
flowchart LR
    A[make deploy] --> B[build]
    B --> C[push]
    C --> D[configure-cluster]
    D --> E[migrate]
    E --> F[rollout]
```

## Code Example
A Makefile for a fictional service called `invoicewise`:

```makefile
# Makefile
IMAGE_NAME := ghcr.io/acme/invoicewise
IMAGE_TAG  ?= $(shell git rev-parse --short HEAD)
ENV        ?= staging
NAMESPACE  := invoicewise-$(ENV)

.PHONY: build push configure-cluster migrate rollout deploy clean

build:
	docker build -t $(IMAGE_NAME):$(IMAGE_TAG) .

push: build
	docker push $(IMAGE_NAME):$(IMAGE_TAG)

configure-cluster:
	kubectl config use-context $(ENV)-cluster
	kubectl create namespace $(NAMESPACE) --dry-run=client -o yaml | kubectl apply -f -

migrate: push configure-cluster
	kubectl run invoicewise-migrate-$(IMAGE_TAG) \
	  --image=$(IMAGE_NAME):$(IMAGE_TAG) \
	  --namespace=$(NAMESPACE) \
	  --restart=Never \
	  --command -- python manage.py migrate
	kubectl wait --for=condition=complete \
	  job/invoicewise-migrate-$(IMAGE_TAG) \
	  --namespace=$(NAMESPACE) --timeout=120s

rollout: migrate
	kubectl set image deployment/invoicewise \
	  invoicewise=$(IMAGE_NAME):$(IMAGE_TAG) \
	  --namespace=$(NAMESPACE)
	kubectl rollout status deployment/invoicewise --namespace=$(NAMESPACE)

deploy: rollout
	@echo "Deployed $(IMAGE_NAME):$(IMAGE_TAG) to $(ENV)"

clean:
	docker image rm $(IMAGE_NAME):$(IMAGE_TAG) || true
```

Running `make deploy ENV=production IMAGE_TAG=v2.4.0` executes the full dependency chain in order — `build`, `push`, `configure-cluster`, `migrate`, `rollout` — because each target lists its predecessor as a dependency. During local debugging, an engineer can run just `make build` or `make migrate` in isolation without re-triggering the whole pipeline.

A CI workflow then becomes a thin wrapper:

```yaml
# .github/workflows/deploy.yml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make deploy ENV=production IMAGE_TAG=${{ github.sha }}
```

## Common Pitfalls
- Forgetting `.PHONY`, so if a file literally named `deploy` or `build` ever exists in the repo root, `make` thinks the target is already "up to date" and skips it.
- Hardcoding environment values instead of exposing them as overridable variables (`?=`), forcing a forked Makefile per environment.
- Letting the `migrate` target return success even when the underlying Kubernetes Job failed — always `kubectl wait --for=condition=complete` (or check exit status) rather than assuming success.
- Using tabs versus spaces incorrectly — Makefile recipes require a literal tab character for indentation, and mixing in spaces produces a cryptic "missing separator" error.
- Treating the Makefile as a substitute for real CI/CD (approvals, parallelism, secret injection) rather than as the sequencing layer CI calls into.

## Try It Yourself
Write a Makefile with three targets — `build`, `test`, `package` — where `package` depends on both `build` and `test`, each just echoing its name for now. Run `make package` and observe the order `make` executes them in, then try running `make test` alone.

## Further Reading
- GNU Make Manual, "Phony Targets" and "How to Use Variables" (gnu.org/software/make/manual)
- "Managing Projects with GNU Make" by Robert Mecklenburg (O'Reilly)
- Kubernetes docs: "Jobs — Run to Completion" (for the `migrate` pattern)

## Key Takeaways
- A Makefile expresses a deployment as named, dependency-ordered targets instead of an unwritten sequence of manual steps.
- `.PHONY` targets and `?=` variables are the two features that make Makefiles safe and reusable for pipelines.
- The same Makefile runs identically on a developer's laptop and inside CI — CI just calls `make <target>`.
- A Makefile is glue, not a replacement for a CI/CD platform's scheduling, secrets, and approval features.
