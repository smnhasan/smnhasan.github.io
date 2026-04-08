---
title: "Reusable CI Workflows"
parent: "CI/CD & DevOps"
grand_parent: "Blog"
nav_order: 4
---

# Reusable CI Workflows

## Learning Objectives
- Recognize the maintenance cost of copy-pasted CI YAML across repositories
- Design a callable workflow with well-defined inputs, secrets, and outputs
- Call a shared workflow from multiple pipelines with `workflow_call`
- Know when to reach for a reusable workflow versus a composite action

## Why This Matters
Once an engineering org has more than a handful of services, CI pipelines tend to converge on the same shape: checkout, install dependencies, run tests, build an image, push it, deploy. Left unchecked, every repository copies and pastes that YAML, and it drifts — one repo gets a security scan added, another doesn't; one fixes a flaky retry step, the other never hears about it. Reusable (callable) workflows solve this the same way a shared library solves duplicated application code: define the pipeline logic once, parameterize the parts that vary, and have every repository call it.

## The Concept
GitHub Actions supports two mechanisms for sharing workflow logic: **composite actions** (a reusable *step*, or short sequence of steps, referenced with `uses:` inside a job) and **reusable workflows** (a reusable *entire job or set of jobs*, invoked with `workflow_call` and referenced from another workflow's `jobs.<id>.uses:`). Reusable workflows are the right tool when you want to standardize a whole pipeline stage — like "test, build, and push an image" — including its `runs-on`, permissions, and multi-step structure, not just a single reusable step.

A reusable workflow declares an `on: workflow_call` trigger with typed `inputs` and `secrets`, and can expose `outputs` computed from its jobs' `outputs`. Calling workflows pass values in with `with:` and `secrets:`, exactly like calling a function.

## Diagram
```mermaid
flowchart TD
    A[streamplay-web repo\ncaller workflow] -->|workflow_call, with: image_name| C[shared: build-and-push.yml]
    B[streamplay-worker repo\ncaller workflow] -->|workflow_call, with: image_name| C
    C --> D[Build image]
    C --> E[Run tests]
    C --> F[Push to registry]
```

## Code Example
The shared, callable workflow lives in one central repository (or the `.github` directory of the org's shared-workflows repo):

```yaml
# .github/workflows/build-and-push.yml (reusable)
name: build-and-push

on:
  workflow_call:
    inputs:
      image_name:
        required: true
        type: string
      dockerfile_path:
        required: false
        type: string
        default: "./Dockerfile"
    secrets:
      registry_token:
        required: true
    outputs:
      image_digest:
        description: "Digest of the pushed image"
        value: ${{ jobs.build.outputs.digest }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v4

      - name: Run tests
        run: make test

      - name: Log in to registry
        run: echo "${{ secrets.registry_token }}" | docker login ghcr.io -u token --password-stdin

      - name: Build and push
        id: push
        run: |
          docker build -f ${{ inputs.dockerfile_path }} -t ghcr.io/acme/${{ inputs.image_name }}:${{ github.sha }} .
          docker push ghcr.io/acme/${{ inputs.image_name }}:${{ github.sha }}
          echo "digest=$(docker inspect --format='{{index .RepoDigests 0}}' ghcr.io/acme/${{ inputs.image_name }}:${{ github.sha }})" >> "$GITHUB_OUTPUT"
```

Each service repository (here, `streamplay-service`) then has a thin caller workflow:

```yaml
# .github/workflows/ci.yml (caller, lives in streamplay-service repo)
name: ci
on:
  push:
    branches: [main]

jobs:
  build:
    uses: acme-org/shared-workflows/.github/workflows/build-and-push.yml@v2
    with:
      image_name: streamplay-service
      dockerfile_path: ./Dockerfile
    secrets:
      registry_token: ${{ secrets.REGISTRY_TOKEN }}

  notify:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Pushed image digest ${{ needs.build.outputs.image_digest }}"
```

Pinning the callee to a tag (`@v2`) rather than `@main` means every caller gets a stable, deliberately-upgraded version of the shared pipeline logic, instead of being silently affected by every change landed on the shared repo's default branch.

## Common Pitfalls
- Referencing the shared workflow by a moving branch (`@main`) instead of a version tag, so a change to the shared logic breaks every caller simultaneously with no rollout control.
- Passing `secrets: inherit` everywhere out of convenience, which gives the reusable workflow access to every secret the caller has, defeating least-privilege.
- Forgetting that reusable workflows nest only up to a fixed depth (four levels as of current GitHub Actions limits) — deeply layering "workflows calling workflows calling workflows" hits that ceiling.
- Confusing composite actions with reusable workflows — a composite action can't define its own `runs-on` or job-level permissions, so it's the wrong tool for a full pipeline stage.
- Not defining `outputs` on the reusable workflow, forcing callers to re-derive values (like an image tag) that the callee already computed.

## Try It Yourself
Take two CI pipelines you maintain (or invent two small ones) that both do "install deps, run tests." Extract the shared logic into a `workflow_call`-triggered workflow with one input (e.g., a working directory or language version), and rewrite both original pipelines as thin callers.

## Further Reading
- GitHub Docs: "Reusing workflows" (docs.github.com/actions/using-workflows/reusing-workflows)
- GitHub Docs: "Creating a composite action" (for contrast with reusable workflows)
- GitHub Blog: "Sharing actions and workflows from your Enterprise account"

## Key Takeaways
- Reusable workflows centralize whole pipeline stages, not just individual steps.
- `workflow_call` inputs/secrets/outputs behave like a function signature — design them deliberately.
- Pin callers to a specific version of the shared workflow to control blast radius of changes.
- Use composite actions for small reusable step sequences; reusable workflows for entire jobs.
