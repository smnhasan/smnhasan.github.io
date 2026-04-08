---
title: "Scoping Code Coverage to Keep the Numbers Meaningful"
parent: "Code Refactoring & Quality"
grand_parent: "Blog"
nav_order: 6
---

# Scoping Code Coverage to Keep the Numbers Meaningful

## Learning Objectives
- Understand why an unscoped coverage report can be misleading
- Learn how to exclude migrations, scripts, and generated code from coverage measurement
- Configure a coverage tool so its percentage reflects only code that deserves testing

## Why This Matters
A coverage percentage is only useful if it measures the right thing. Database migration files, one-off maintenance scripts, and auto-generated code (protobuf stubs, ORM-generated models) are rarely covered by tests, and rarely should be — a migration runs once and is verified by running it, not by unit testing it; generated code is verified by testing the generator, not the output. When these files are included in a coverage report, they dilute the number in one of two misleading directions: a project with well-tested application logic but a pile of untested migrations shows a falsely low percentage, while excluding real application gaps under a large denominator of "code" that was never meant to be tested can hide genuine gaps. Either way, the number stops telling you anything actionable.

## The Concept
The fix is to explicitly scope the coverage tool's measurement to the code that is actually expected to carry test coverage — typically the application's source package — and exclude categories that are structurally exempt: database migrations, standalone scripts, generated code, and often the test files themselves (since testing the tests is not the goal).

This is a configuration decision, not a testing decision: you are not skipping tests for that code, you are telling the coverage tool not to count it in the denominator at all. A well-scoped coverage configuration makes the reported percentage a genuine signal about the parts of the codebase where untested code is actually a risk.

## Diagram

```mermaid
flowchart TD
    subgraph Repo["Repository"]
        A[src/billing/*.py]
        B[src/billing/migrations/*.py]
        C[scripts/backfill_*.py]
        D[src/billing/generated/*.py]
        E[tests/*.py]
    end
    A --> M{coverage.run}
    B -.excluded.-> M
    C -.excluded.-> M
    D -.excluded.-> M
    E -.excluded.-> M
    M --> R[Coverage report:\nreflects application logic only]
```

## Code Example

**Before** — an unscoped coverage run measures everything under the source root, migrations and scripts included:

```ini
# .coveragerc (unscoped)
[run]
source = src

[report]
fail_under = 80
```

Running this on a billing service produces a misleading number:

```
Name                                       Stmts   Miss  Cover
--------------------------------------------------------------
src/billing/pricing.py                        84      6    93%
src/billing/invoices.py                      120     18    85%
src/billing/migrations/0001_initial.py        40     40     0%
src/billing/migrations/0002_add_index.py      12     12     0%
src/billing/generated/pricing_pb2.py         310    310     0%
--------------------------------------------------------------
TOTAL                                         566    386    32%
```

The 32% total makes it look like the project is barely tested, when the actual application logic (`pricing.py`, `invoices.py`) is well covered.

**After** — the configuration explicitly excludes migrations, generated code, and scripts:

```toml
# pyproject.toml
[tool.coverage.run]
source = ["src"]
omit = [
    "src/*/migrations/*",
    "src/*/generated/*",
    "scripts/*",
    "*/tests/*",
]

[tool.coverage.report]
fail_under = 80
exclude_lines = [
    "pragma: no cover",
    "if TYPE_CHECKING:",
    "raise NotImplementedError",
]
```

Re-running coverage with this scope now reports only the code that matters:

```
Name                                Stmts   Miss  Cover
---------------------------------------------------------
src/billing/pricing.py                84      6    93%
src/billing/invoices.py              120     18    85%
---------------------------------------------------------
TOTAL                                 204     24    88%
```

The 88% is now an honest signal about the actually-tested application code, and the `fail_under = 80` gate is meaningful again.

## Common Pitfalls
- Excluding a directory so broadly that genuinely testable application code slips through the same glob pattern (for example, `omit = ["src/billing/*"]` instead of the migrations subfolder specifically)
- Forgetting to exclude generated code, which then either drags the percentage down artificially or gets "fixed" by writing pointless tests against generated stubs
- Using exclusions to hide real gaps — excluding a module because it's *hard* to test, rather than because it's structurally exempt
- Not revisiting the omit list as the project restructures, leaving stale patterns that no longer match any real path
- Applying `exclude_lines` patterns so loosely that entire meaningful blocks get skipped by accident (for example, an overly broad `pragma: no cover` convention)

## Try It Yourself
Run a coverage report on a project that includes at least one migrations folder or generated-code directory. Note the baseline percentage, add an `omit` list scoping out those directories, and re-run. Compare the before and after percentages and confirm the new number reflects only code a developer would reasonably be expected to test.

## Further Reading
- Coverage.py official documentation, sections on `[run] omit` and `[report] exclude_lines` (coverage.readthedocs.io)
- pytest-cov documentation, for integrating scoped coverage into a pytest-driven test suite
- Martin Fowler's writing on "TestCoverage," discussing what coverage percentages do and do not tell you

## Key Takeaways
- An unscoped coverage report mixes structurally-exempt code (migrations, generated files, scripts) into the same denominator as real application logic
- Scoping coverage with `omit` patterns is a configuration decision, not a decision to skip testing anything
- A well-scoped percentage is a genuine signal; a poorly-scoped one can hide real gaps or manufacture false alarms
- Revisit the exclusion list as the project's structure changes so it keeps matching real paths
