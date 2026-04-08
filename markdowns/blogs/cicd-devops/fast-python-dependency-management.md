---
title: "Fast Python Dependency Management"
parent: "CI/CD & DevOps"
grand_parent: "Blog"
nav_order: 3
---

# Fast Python Dependency Management

## Learning Objectives
- Understand the reproducibility problems with unpinned `pip install -r requirements.txt` workflows
- Explain what a lockfile provides that a requirements list does not
- Use a modern, fast resolver/installer (e.g., `uv`) to manage dependencies
- Wire fast, reproducible installs into a CI pipeline

## Why This Matters
Classic Python dependency management — a hand-written `requirements.txt` installed with plain `pip` — has two chronic problems. First, it's slow: `pip`'s resolver and lack of aggressive caching make clean installs in CI take tens of seconds to minutes per run, multiplied across every job. Second, it's often not actually reproducible: `requirements.txt` typically only pins direct dependencies, so transitive dependencies can drift between two installs done on different days, producing "works on my machine" bugs that are maddening to track down. Modern tooling addresses both: a real lockfile pins the entire dependency graph (direct and transitive) to exact versions and hashes, and newer resolvers written in faster languages cut install times dramatically.

## The Concept
A **lockfile** records the exact resolved version — and ideally a content hash — of every package in the dependency tree, not just the ones you asked for directly. Installing from a lockfile means every machine, every CI run, and every developer laptop gets byte-for-byte the same dependency set, until someone deliberately regenerates the lock.

Tools like `uv` (a Rust-based package manager and resolver) implement the `pip`/`pip-tools`/`virtualenv` workflow but with a much faster resolver and a global cache shared across projects, while still producing a standard lockfile format. The workflow becomes: declare abstract requirements (with loose version ranges) in a `pyproject.toml`, run a `lock` command to resolve them into an exact, pinned lockfile, and have every install — local or CI — install strictly from that lockfile.

This mirrors patterns long established in other ecosystems (`package-lock.json`/`yarn.lock` in Node, `Cargo.lock` in Rust, `Gemfile.lock` in Ruby) — Python's ecosystem was simply slower to standardize on it.

## Code Example
A `pyproject.toml` for a fictional service called `bookvault`:

```toml
[project]
name = "bookvault"
version = "1.4.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.110,<1.0",
    "sqlalchemy>=2.0,<3.0",
    "httpx>=0.27",
]

[project.optional-dependencies]
dev = ["pytest>=8.0", "ruff>=0.5", "mypy>=1.10"]
```

Generating and committing a lockfile:

```bash
# Resolve dependencies into an exact, hashed lockfile (uv.lock)
uv lock

# Install exactly what the lockfile specifies — no re-resolution
uv sync --frozen
```

`uv.lock` is committed to version control alongside `pyproject.toml`. Anyone running `uv sync --frozen` gets the identical dependency graph; `--frozen` makes the command fail loudly instead of silently re-resolving if the lockfile is out of date.

A CI job that takes advantage of this:

```yaml
# .github/workflows/test.yml
name: test
on: [pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v3
        with:
          enable-cache: true

      - name: Install locked dependencies
        run: uv sync --frozen --all-extras

      - name: Run tests
        run: uv run pytest
```

Because `uv` caches downloaded wheels globally and `enable-cache: true` persists that cache between CI runs, cold installs that used to take a minute or more with plain `pip` typically drop to a few seconds on a cache hit.

## Common Pitfalls
- Committing `pyproject.toml` changes without regenerating the lockfile, so CI and local environments silently diverge — always run the `lock` command as part of the same change and commit both files together.
- Using `--frozen` locally during active development (which blocks re-resolution) and getting confused when a new dependency "isn't found" — that flag is for CI/reproducible installs, not for iterating.
- Mixing a lockfile-based tool with an unrelated `pip install <package>` run manually inside a container, which bypasses the lock entirely.
- Forgetting to pin the Python *version* as well as packages — a lockfile doesn't help if CI silently upgrades the interpreter itself.
- Not committing the lockfile to git at all, defeating its entire purpose.

## Try It Yourself
Take any small Python script with a handful of imports, write a minimal `pyproject.toml` for it, and run `uv lock` followed by `uv sync --frozen`. Delete your virtual environment, run `uv sync --frozen` again, and confirm you get the exact same resolved versions both times.

## Further Reading
- `uv` official documentation (docs.astral.sh/uv)
- Python Packaging User Guide: "pyproject.toml specification" (packaging.python.org)
- PEP 665 / PEP 751 discussions on standardizing Python lockfile formats

## Key Takeaways
- `requirements.txt` alone does not guarantee reproducible installs — it typically omits transitive pins.
- A lockfile pins the entire resolved dependency graph, ideally with hashes.
- Modern resolvers like `uv` are dramatically faster and cache-friendly, which matters most in CI.
- Commit the lockfile, install with a "frozen"/strict mode in CI, and regenerate the lock deliberately when dependencies change.
