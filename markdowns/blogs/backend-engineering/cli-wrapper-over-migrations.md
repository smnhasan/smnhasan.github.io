---
title: "Building a Friendly Management CLI Over a Migration Tool"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 3
---

# Building a Friendly Management CLI Over a Migration Tool

## Learning Objectives
- Explain why raw migration-tool commands are often too low-level for day-to-day developer workflow
- Build a project-specific CLI that wraps a migration tool with short, memorable subcommands
- Add convenience commands (running the dev server, seeding data) alongside migration commands in one entry point

## Why This Matters
Migration tools are powerful but generic — they don't know your project's conventions, environment loading, or the handful of commands your team runs fifty times a day. Teams that work in a framework with a built-in "management command" pattern (create a migration, apply migrations, run the dev server, open a shell) get a real productivity edge: one discoverable entry point, one place to inject environment setup, and short names that hide the tool's more verbose native invocation. When your framework doesn't ship this for you, it's worth building a thin one yourself — it's a small amount of code that pays for itself within a week.

## The Concept
The pattern is: pick a CLI framework (argument parsing plus subcommands), write one subcommand per common developer action, and have each subcommand shell out to (or import and call) the underlying tool with your project's defaults already filled in — the right database URL, the right migrations directory, the right naming convention for new migration files. The wrapper is deliberately thin: it should never reimplement migration logic, only make the existing tool easier to invoke correctly and consistently across every developer's machine and CI.

A good management CLI typically grows to include: a migration pair (`make-migrations` / `migrate`), a `run-server` command, a `shell` command that drops into a REPL with your models pre-imported, and a `seed` command for local fixture data.

## Code Example
Consider a ride-sharing app's backend, built with a migration tool that has a verbose native CLI, wrapped in a project-specific `manage.py`.

```python
# manage.py
"""Project management CLI. Run `python manage.py --help` for commands."""
import subprocess
import sys

import typer
import uvicorn
from alembic import command
from alembic.config import Config

app = typer.Typer(help="Ride-sharing backend management commands")


def _alembic_config() -> Config:
    cfg = Config("alembic.ini")
    # Centralize the DB URL here so every command uses the same source of truth,
    # instead of every developer exporting env vars slightly differently.
    from app.settings import get_settings
    cfg.set_main_option("sqlalchemy.url", get_settings().database_url)
    return cfg


@app.command("make-migrations")
def make_migrations(message: str = typer.Option(..., "-m", help="Short description")):
    """Autogenerate a new migration from current model state."""
    command.revision(_alembic_config(), message=message, autogenerate=True)
    typer.echo(f"Created migration: {message}")


@app.command("migrate")
def migrate(revision: str = "head"):
    """Apply pending migrations up to REVISION (default: latest)."""
    command.upgrade(_alembic_config(), revision)
    typer.echo(f"Database upgraded to {revision}")


@app.command("rollback")
def rollback(steps: int = 1):
    """Undo the last STEPS migrations."""
    command.downgrade(_alembic_config(), f"-{steps}")
    typer.echo(f"Rolled back {steps} migration(s)")


@app.command("run-server")
def run_server(reload: bool = True, port: int = 8000):
    """Start the API with autoreload for local development."""
    uvicorn.run("app.main:app", host="0.0.0.0", port=port, reload=reload)


@app.command("seed")
def seed():
    """Populate local dev data: sample drivers, riders, and open trip requests."""
    subprocess.run([sys.executable, "-m", "app.scripts.seed_dev_data"], check=True)


if __name__ == "__main__":
    app()
```

A developer's daily workflow collapses from remembering Alembic's flags to three short commands:

```bash
python manage.py make-migrations -m "add surge_multiplier to trip_requests"
python manage.py migrate
python manage.py run-server
```

Compare that to the equivalent raw invocations, which require knowing the config file path, the correct autogenerate flag, and exporting the database URL by hand:

```bash
DATABASE_URL=postgresql://localhost/rides alembic revision --autogenerate -m "add surge_multiplier"
DATABASE_URL=postgresql://localhost/rides alembic upgrade head
```

## Common Pitfalls
- Wrapping `autogenerate` blindly and never reviewing the generated migration file — autogeneration misses renames, some constraint changes, and data migrations entirely.
- Letting the wrapper's defaults silently diverge from CI's invocation of the same tool, so "works on my machine" migrations fail in the pipeline.
- Building so much convenience logic into the wrapper that it becomes a second migration tool to maintain, instead of a thin pass-through.
- Not exposing an escape hatch — developers occasionally need the underlying tool's advanced flags, so document how to drop down to it directly when the wrapper doesn't cover a case.

## Try It Yourself
Add a `status` subcommand to the CLI above that prints the current database revision alongside the latest available revision in the migrations directory, so a developer can tell at a glance whether their local database is behind.

## Further Reading
- Alembic official documentation, "Auto Generating Migrations"
- Django documentation, "django-admin and manage.py" (the canonical example of this pattern)
- Typer documentation (or Click, which Typer is built on) for building CLI entry points in Python

## Key Takeaways
- A management CLI is a thin, opinionated wrapper — it should centralize configuration, not reimplement the migration tool.
- Short, memorable subcommands reduce the chance of a developer running migrations against the wrong database by hand.
- Always review autogenerated migrations before applying them; autogeneration is a starting draft, not a guarantee of correctness.
- Keep an documented escape hatch to the underlying tool's full command set for cases the wrapper doesn't anticipate.
