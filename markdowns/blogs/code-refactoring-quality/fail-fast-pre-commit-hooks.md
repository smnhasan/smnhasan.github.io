---
title: "Fail-Fast vs. Run-All Pre-Commit Hooks"
parent: "Code Refactoring & Quality"
grand_parent: "Blog"
nav_order: 3
---

# Fail-Fast vs. Run-All Pre-Commit Hooks

## Learning Objectives
- Understand the difference between a pre-commit setup that stops at the first failing hook and one that runs every hook regardless
- Configure both modes using a pre-commit framework
- Evaluate the tradeoff between fast local feedback and a complete picture of every issue

## Why This Matters
Pre-commit hooks exist to catch problems before they reach a shared branch: formatting drift, lint violations, secrets accidentally staged, broken type annotations. But hooks run in sequence, and if one hook fails, the developer has a choice to make about what happens next. Should the tool stop immediately so the developer isn't kept waiting on now-irrelevant checks, or should it keep going so the developer sees every problem in one pass instead of fixing issues one at a time across multiple commit attempts? This is a genuine design decision, and different teams and different moments in a project's life reasonably choose differently.

## The Concept
**Fail-fast** stops the entire hook run as soon as one hook reports a failure. The benefit is speed: if a fast formatting check fails, there's no reason to also wait for a slower type-checking hook to finish, since the commit is going to be rejected either way. The cost is incompleteness: the developer fixes the first problem, re-commits, and only then discovers the second problem that a later hook would have caught.

**Run-all** (the default in most pre-commit frameworks) executes every configured hook regardless of earlier failures, then reports the full set of problems at once. The benefit is a complete picture in a single attempt — fix everything, commit once. The cost is that a slow hook still has to finish even when an earlier, cheap hook already guaranteed the commit will be rejected.

The right choice depends on hook cost and team habits. A repository with several slow hooks (a full test run, a heavy static-analysis pass) often benefits from fail-fast, since most failures are cheap formatting issues that get caught early and the expensive hooks never even need to run. A repository with only fast hooks often benefits from run-all, since the cost of finishing the whole suite is negligible next to the value of seeing every issue at once.

## Diagram

```mermaid
flowchart LR
    subgraph FailFast["fail_fast: true"]
        F1[format check] -->|fails| FX[stop, report only this]
    end
    subgraph RunAll["fail_fast: false (default)"]
        R1[format check] -->|fails, continue| R2[lint check]
        R2 -->|fails, continue| R3[type check]
        R3 --> RX[report all three failures]
    end
```

## Code Example

**Run-all (default)** — every hook executes even after an earlier one fails:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff-format
      - id: ruff
        args: [--fix]

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.11.2
    hooks:
      - id: mypy
        additional_dependencies: [types-requests]

  - repo: local
    hooks:
      - id: pytest-fast
        name: fast unit tests
        entry: pytest -m "not slow"
        language: system
        pass_filenames: false
```

**Fail-fast** — a single top-level setting stops the run at the first failure:

```yaml
# .pre-commit-config.yaml
fail_fast: true

repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff-format
      - id: ruff
        args: [--fix]

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.11.2
    hooks:
      - id: mypy
        additional_dependencies: [types-requests]

  - repo: local
    hooks:
      - id: pytest-fast
        name: fast unit tests
        entry: pytest -m "not slow"
        language: system
        pass_filenames: false
```

With `fail_fast: true`, if `ruff-format` rewrites files and reports a failure (because it modified something), `mypy` and `pytest-fast` never run for that commit attempt — the developer fixes the formatting, re-stages, and commits again, at which point the next hook in line gets its turn.

A per-hook alternative also exists for finer control, letting only specific hooks halt the chain:

```yaml
  - repo: local
    hooks:
      - id: pytest-fast
        name: fast unit tests
        entry: pytest -m "not slow"
        language: system
        pass_filenames: false
        fail_fast: true
```

## Common Pitfalls
- Enabling fail-fast on a repo whose slowest hook is also its most important, causing that critical check to rarely run in local development
- Assuming fail-fast speeds up CI the same way it speeds up local commits — many CI setups already parallelize hook execution, changing the calculus
- Forgetting that fail-fast changes *within one commit attempt only* — it does not skip hooks across separate commits
- Not communicating the choice to the team, leading to confusion when a developer expects to see every issue but only sees one
- Using fail-fast to hide flaky slow hooks instead of fixing or removing them

## Try It Yourself
In a local pre-commit-managed repository, deliberately introduce two unrelated problems (for example, a formatting violation and a lint violation in different files). Run the hooks with `fail_fast: false`, note every reported issue, then set `fail_fast: true` and run again. Compare how many commit attempts each mode requires to reach a clean state.

## Further Reading
- pre-commit official documentation, "fail_fast" configuration option (pre-commit.com)
- pre-commit official documentation on hook-level configuration keys
- Martin Fowler's writing on Continuous Integration practices, for the broader tradeoff between fast feedback and complete feedback

## Key Takeaways
- Fail-fast stops the entire hook chain at the first failure; run-all executes every hook and reports everything at once
- Fail-fast favors speed when slow hooks are common and most failures are simple; run-all favors completeness when hooks are cheap
- The setting lives at the top level of the pre-commit config (`fail_fast: true`) or can be scoped to individual hooks
- Choose based on hook cost distribution and team preference, and make the choice explicit for the whole team
