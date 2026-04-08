---
title: "Consolidating Lint and Format Tooling into One Fast Tool"
parent: "Code Refactoring & Quality"
grand_parent: "Blog"
nav_order: 2
---

# Consolidating Lint and Format Tooling into One Fast Tool

## Learning Objectives
- Understand why running multiple separate linting/formatting tools creates friction
- Learn how a single consolidated tool can replace a formatter, an import sorter, and a linter
- Configure a modern all-in-one tool through a project's central configuration file
- Recognize the tradeoffs when migrating an existing project to a new toolchain

## Why This Matters
A typical Python project used to reach for three or four separate tools to keep code clean: one formatter for whitespace and line length, a second tool just to sort imports, and a third to catch style and correctness issues. Each tool has its own configuration format, its own execution time, and its own chance of disagreeing with the others. Every extra tool in the chain is also an extra dependency to install, an extra step to run in CI, and an extra thing a new contributor has to learn before their first commit is accepted. Consolidating into one fast, unified tool reduces that surface area dramatically.

## The Concept
Modern Python tooling has moved toward single binaries, often written in a faster systems language, that combine what used to be three or four separate responsibilities:

- **Formatting** — enforcing consistent whitespace, quotes, and line breaks
- **Import sorting** — ordering and grouping import statements consistently
- **Linting** — catching unused variables, undefined names, common bugs, and style violations

Because a consolidated tool shares one parser and one configuration file across all these checks, it runs faster than invoking three separate processes, and it eliminates the class of bugs where two tools "fight" — for example, a formatter reflowing a line in a way the linter then flags as too long.

The general lesson extends beyond Python: whenever a project accumulates several single-purpose CLI tools that operate on the same input, it's worth checking whether a newer, consolidated tool has emerged that covers the same ground with fewer moving parts.

## Code Example

**Before** — three separate tools, each with its own config block, run as three separate commands:

```toml
# pyproject.toml (old setup)
[tool.black]
line-length = 100
target-version = ["py311"]

[tool.isort]
profile = "black"
line_length = 100

[tool.flake8]
max-line-length = 100
extend-ignore = ["E203", "W503"]
```

```bash
# old CI / pre-commit steps
black .
isort .
flake8 .
```

**After** — one tool, one configuration section, one invocation for formatting and another for linting:

```toml
# pyproject.toml (consolidated setup)
[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]  # pyflakes, pycodestyle, isort, pyupgrade, bugbear
ignore = ["E203"]

[tool.ruff.format]
quote-style = "double"
```

```bash
# new CI / pre-commit steps
ruff format .
ruff check . --fix
```

Note that the `I` rule set in `select` replaces the separate import-sorting tool entirely — imports are now sorted as part of the same lint pass rather than a distinct tool with its own config block.

A matching pre-commit snippet shows the same consolidation:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
```

## Common Pitfalls
- Migrating rule-by-rule without checking which rule codes map to the old tools' checks, leaving gaps in coverage
- Forgetting that a consolidated tool's default rule set may be narrower or broader than the sum of the old tools, requiring an explicit `select`/`ignore` review
- Running the new tool alongside the old ones "just in case," which reintroduces the exact friction the consolidation was meant to remove
- Not re-running the formatter across the whole codebase once, up front, leading to a huge unrelated diff mixed into the next real change
- Pinning the tool version loosely, letting its formatting rules drift between contributors' machines

## Try It Yourself
Pick a small project (or a scratch one) that currently uses a separate formatter and linter. Add a consolidated tool's configuration section to its central config file, run its format and lint-fix commands, and compare the resulting diff against what the old tools would have produced. Note any rules that behave differently.

## Further Reading
- Ruff official documentation (astral-sh/ruff on GitHub, and docs.astral.sh/ruff)
- Astral's "Ruff vs. Flake8/Black/isort" comparison notes in the Ruff documentation
- Python Packaging User Guide, section on tool configuration in `pyproject.toml`

## Key Takeaways
- Multiple single-purpose tools operating on the same files create configuration drag and speed penalties
- A consolidated tool sharing one parser can replace a formatter, import sorter, and linter at once
- Centralizing configuration in one file (like `pyproject.toml`) reduces the surface a new contributor must learn
- Migrating well means reviewing rule coverage explicitly, not assuming a 1:1 replacement
