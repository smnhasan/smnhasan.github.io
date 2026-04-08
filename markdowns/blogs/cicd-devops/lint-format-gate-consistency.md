---
title: "Keeping Local Hooks and CI Lint Checks in Sync"
parent: "CI/CD & DevOps"
grand_parent: "Blog"
nav_order: 9
---

# Keeping Local Hooks and CI Lint Checks in Sync

## Learning Objectives
- Understand why divergent local and CI lint/format configuration causes wasted cycles
- Set up pre-commit hooks and a CI job that both read from one shared configuration
- Pin tool versions identically in both places
- Recognize the specific ways local and CI configs quietly drift apart

## Why This Matters
Nothing erodes trust in tooling faster than a check that passes on a developer's machine and fails in CI, or the reverse. It usually isn't the tool being flaky — it's two different configurations (different linter version, different rule set, different file scope) silently answering the same question differently. The fix isn't "check more carefully" — it's structural: make the local pre-commit hook and the CI job invoke the *exact same* command, against the *exact same* pinned tool version, reading the *exact same* config file, so there is only one source of truth to drift from.

## The Concept
The core discipline is: **one config file, one pinned version, invoked identically in both places.** In practice this means:
1. A single config file (e.g., `pyproject.toml`'s `[tool.ruff]` section, or `.eslintrc`) that both the local hook and CI reference — never a separate "CI-only" rule set.
2. The linter/formatter's version pinned exactly (not a range) in both the pre-commit hook definition and the CI job's dependency install, ideally sourced from the same lockfile so there's only one place version bumps happen.
3. The same invocation — same flags, same target paths — run in both places. If CI runs `ruff check --output-format=github .` and the local hook runs a different subset of files or a different flag set, they are not really the same check.

Pre-commit hooks run automatically at commit time locally; CI re-runs the identical check as a safety net for anyone who skipped or bypassed hooks (`git commit --no-verify`), or when the hook version installed locally is stale.

## Code Example
A `.pre-commit-config.yaml` for a fictional service called `cartwise`, pinning the exact same `ruff` version the project depends on:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.5.6          # <-- must match the version pinned in pyproject.toml / lockfile
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
```

The project's `pyproject.toml` pins the same tool and rule configuration that both the hook and CI read:

```toml
[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "UP"]

[project.optional-dependencies]
dev = ["ruff==0.5.6"]   # <-- same version as .pre-commit-config.yaml's rev
```

The CI job invokes the identical command a developer's pre-commit hook would run — not a bespoke variant:

```yaml
# .github/workflows/lint.yml
name: lint
on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: astral-sh/setup-uv@v3

      - name: Install locked dependencies
        run: uv sync --frozen --all-extras

      - name: Run the same checks as the local pre-commit hook
        run: |
          uv run ruff check --output-format=github .
          uv run ruff format --check .
```

Note `ruff format --check` (fails if formatting differs) mirrors what the pre-commit `ruff-format` hook does locally (auto-fixes and re-stages). Same tool, same config, same version — the only difference is CI reports rather than auto-fixes, which is the correct asymmetry: CI should never silently rewrite a contributor's PR.

A `Makefile` target ties both worlds together so a developer can run the CI-equivalent check manually before ever touching git:

```makefile
.PHONY: lint
lint:
	uv run ruff check --output-format=github .
	uv run ruff format --check .
```

## Common Pitfalls
- Pinning the linter version in CI's dependency file but leaving the pre-commit hook's `rev:` on an old value (or vice versa), so the two silently check against different rule sets over time.
- Running pre-commit against staged files only, while CI runs against the whole repository — a file no one has touched in months can pass locally forever and still fail CI the first time it's included in a checkout-wide scan.
- Adding a rule to the CI config file directly without also updating the shared config the pre-commit hook reads, effectively forking the rule set.
- Allowing `git commit --no-verify` as an unremarked habit without CI as a real backstop — if CI isn't a required status check, the hook is advisory only.
- Different `--fix` behavior: a hook that auto-fixes and CI that only checks can conflict if a shared config allows a fixable rule to still fail a strict check due to a formatting-order difference.

## Try It Yourself
In a small project, add a pre-commit hook for a formatter or linter of your choice, pin its version explicitly, and add a CI job that installs the same pinned version and runs the same command. Deliberately bump the version in only one location, and confirm you can observe (or reason through) the two starting to disagree.

## Further Reading
- pre-commit official documentation (pre-commit.com)
- Ruff documentation: "Integrations — pre-commit" (docs.astral.sh/ruff)
- Google Engineering Practices docs on style guides and automated enforcement (google.github.io/eng-practices)

## Key Takeaways
- Divergence between local and CI checks almost always traces to different versions, configs, or invocations — not tool flakiness.
- Pin the exact same linter/formatter version in the pre-commit config and the CI dependency manifest, ideally from one lockfile.
- Invoke the same command with the same scope and flags in both places; let only the fix-vs-check behavior differ deliberately.
- Treat CI as the enforced backstop for anyone who skips or lacks the local hook — but only if it's a required status check.
