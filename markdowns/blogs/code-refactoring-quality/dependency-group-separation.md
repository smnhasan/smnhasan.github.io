---
title: "Separating Development and Production Dependencies"
parent: "Code Refactoring & Quality"
grand_parent: "Blog"
nav_order: 4
---

# Separating Development and Production Dependencies

## Learning Objectives
- Understand why development-only tools should not ship inside a production artifact
- Learn how to declare separate dependency groups in a Python project manifest
- Recognize the image-size and security consequences of an undifferentiated dependency list

## Why This Matters
It's common for a project's dependency list to grow into one flat pile: the web framework sits next to the linter, the test runner sits next to the database driver. This works fine on a developer's laptop, but it becomes a real liability the moment that dependency list is used to build something that ships — a Docker image, a deployed package, a Lambda bundle. Every tool that only exists to help developers write and check code (linters, formatters, test runners, local dev servers, debuggers) has no business being installed in a production environment, yet a flat dependency list installs all of it anyway.

## The Concept
Separating dependencies into groups — typically at least a `dev` group and an implicit "everything else is runtime" group — lets you install only what each context needs. A CI job that lints and tests the code needs the dev group. A production build needs only the runtime group. This separation has two concrete benefits:

1. **Image size**: every unused package in a production image adds to build time, pull time, and disk footprint, with zero benefit once the code is running.
2. **Security surface**: each installed package is a potential source of vulnerabilities. A linter or test runner has no reason to exist in a production container, so any vulnerability in it is pure downside — it protects nothing and can only be exploited.

Most modern Python packaging tools support this natively through optional dependency groups, letting a single manifest describe both what the project needs to run and what it needs to be developed on, without conflating the two.

## Code Example

**Before** — one flat dependency list mixing runtime and development tools:

```toml
# pyproject.toml (flat, undifferentiated)
[project]
name = "order-processing-service"
version = "1.4.0"
dependencies = [
    "fastapi>=0.111",
    "uvicorn>=0.30",
    "sqlalchemy>=2.0",
    "pydantic>=2.7",
    "ruff>=0.6",
    "pytest>=8.2",
    "pytest-cov>=5.0",
    "mypy>=1.11",
    "httpx>=0.27",
]
```

**After** — runtime dependencies stay in `dependencies`; everything development-only moves to an optional group:

```toml
# pyproject.toml (separated groups)
[project]
name = "order-processing-service"
version = "1.4.0"
dependencies = [
    "fastapi>=0.111",
    "uvicorn>=0.30",
    "sqlalchemy>=2.0",
    "pydantic>=2.7",
]

[project.optional-dependencies]
dev = [
    "ruff>=0.6",
    "pytest>=8.2",
    "pytest-cov>=5.0",
    "mypy>=1.11",
    "httpx>=0.27",  # used only in tests, never at runtime
]
```

Installation then becomes context-specific:

```bash
# local development / CI
pip install -e ".[dev]"

# production build
pip install .
```

And a Dockerfile can lean on the same split to keep the final image lean:

```dockerfile
# Dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
COPY pyproject.toml .
COPY src/ src/
RUN pip install --no-cache-dir .

FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /usr/local/lib/python3.12/site-packages /usr/local/lib/python3.12/site-packages
COPY src/ src/
CMD ["uvicorn", "order_processing.main:app", "--host", "0.0.0.0"]
```

Notice the builder stage only ever runs `pip install .` — never `.[dev]` — so `pytest`, `mypy`, `httpx`, and `ruff` never enter the image that gets deployed.

## Common Pitfalls
- Putting a package used only in tests (like an HTTP test client) into the main `dependencies` list "because it's already there anyway"
- Forgetting that a production Docker build must install the base package (`pip install .`), not the dev extra, or the separation has no effect
- Letting the dev group silently pull in a runtime package as a transitive dependency, defeating the purpose
- Creating too many fine-grained groups (`dev`, `test`, `lint`, `docs`) without documenting which command uses which, confusing new contributors
- Not revisiting the split as the project grows — a package added six months ago for a one-off script may no longer belong in either group

## Try It Yourself
Take a project's dependency manifest and go through each entry, asking "does the running application ever import this at runtime?" Move every "no" answer into a `dev` (or similarly named) optional group, then verify the application still starts using only the base install.

## Further Reading
- Python Packaging User Guide, "Dependency specifiers" and optional dependencies sections (packaging.python.org)
- PEP 621, which defines the `[project]` table and `optional-dependencies` in `pyproject.toml`
- Docker's official documentation on multi-stage builds, for keeping production images minimal

## Key Takeaways
- Development-only tools (linters, test runners, dev servers) should never be required to run the production application
- Optional dependency groups let one manifest serve both "what the app needs" and "what developers need" without conflating them
- Smaller production images build and deploy faster and reduce unnecessary attack surface
- The separation only helps if build and deploy steps actually install the runtime-only group, not the dev extra
