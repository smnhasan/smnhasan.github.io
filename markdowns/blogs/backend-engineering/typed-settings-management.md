---
title: "Typed, Validated Application Settings"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 4
---

# Typed, Validated Application Settings

## Learning Objectives
- Explain why reading configuration with `os.environ.get` scattered across a codebase is a maintenance and safety risk
- Define a typed settings class that loads and validates environment variables and `.env` files at startup
- Use an enum to model deployment environments and gate environment-specific behavior safely

## Why This Matters
Every non-trivial service needs configuration: database URLs, API keys, feature flags, timeouts. The naive approach — calling `os.environ.get("SOME_VAR")` wherever it's needed — has no single source of truth, no validation, and fails silently: a missing variable becomes `None` deep inside business logic instead of a clear error at startup. Typed settings management fixes this by declaring every configuration value once, with a type and a default (or lack of one), and validating the whole set the moment the process boots — so a misconfigured deployment fails fast and loudly, before it ever accepts traffic, instead of failing confusingly on the first request that touches the missing value.

## The Concept
A settings library builds on the same validation engine used for API schemas, but sources its values from environment variables and `.env` files instead of request bodies. You declare one class listing every setting the application needs, with types (`str`, `int`, `bool`, `SecretStr`, `AnyUrl`, enums) and either sane defaults or `...` to mark a value as required. The library then reads the process environment, coerces and validates each field, and raises a single aggregated error listing everything missing or malformed if validation fails — rather than the application limping along with partial configuration.

A recurring, high-value pattern is an `Environment` enum (`local`, `staging`, `production`) as one of the settings fields. Code that needs to behave differently by environment — enabling verbose logging locally, requiring TLS in production, choosing a different third-party API base URL — branches on this typed enum value instead of comparing loosely-typed strings, which the type checker and IDE can both verify.

## Code Example
Consider a hotel booking platform that needs a database URL, a payment-provider API key, a configurable booking-hold duration, and environment-aware behavior.

```python
# settings.py
from enum import Enum
from functools import lru_cache

from pydantic import AnyUrl, Field, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Environment(str, Enum):
    LOCAL = "local"
    STAGING = "staging"
    PRODUCTION = "production"


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
    )

    environment: Environment = Environment.LOCAL
    database_url: AnyUrl
    payment_provider_api_key: SecretStr
    booking_hold_minutes: int = Field(default=15, ge=1, le=60)
    max_rooms_per_booking: int = Field(default=4, ge=1)

    @property
    def is_production(self) -> bool:
        return self.environment is Environment.PRODUCTION


@lru_cache
def get_settings() -> Settings:
    # Cached so the environment is only parsed and validated once per process.
    return Settings()
```

```bash
# .env (local development only — never committed)
ENVIRONMENT=local
DATABASE_URL=postgresql://localhost:5432/hotel_bookings
PAYMENT_PROVIDER_API_KEY=sk_test_51NxYzExampleOnly
BOOKING_HOLD_MINUTES=20
```

Using it elsewhere in the application is now a single import, fully typed:

```python
from fastapi import FastAPI
from settings import get_settings, Environment

app = FastAPI()
settings = get_settings()

if settings.environment is not Environment.LOCAL:
    # Require HTTPS-only cookies, stricter CORS, etc. outside local dev.
    app.state.enforce_secure_cookies = True


@app.get("/booking-hold-window")
def booking_hold_window():
    return {"minutes": settings.booking_hold_minutes}
```

If `PAYMENT_PROVIDER_API_KEY` is missing when the process starts, `Settings()` raises immediately with a clear validation error naming the missing field — the process never comes up half-configured.

## Common Pitfalls
- Reading `os.environ` directly in scattered modules alongside the settings class, creating two competing sources of truth.
- Committing a `.env` file containing real secrets to version control instead of a `.env.example` template with placeholder values.
- Comparing environment as a raw string (`if env == "production"`) somewhere in the codebase, which a typo can silently break; the enum makes that a type error instead.
- Not caching the settings object, causing the environment to be re-parsed (and `.env` re-read) on every request.
- Loosening validation constraints (like `booking_hold_minutes` bounds) just to make a temporary hack work, instead of fixing the actual input.

## Try It Yourself
Add a `cors_allowed_origins: list[AnyUrl]` field to the settings class, sourced from a comma-separated environment variable, and write a small validator that requires it to be non-empty whenever `environment` is `PRODUCTION`.

## Further Reading
- Pydantic Settings official documentation ("pydantic-settings")
- The Twelve-Factor App, "Config" (the foundational argument for environment-based configuration)
- Python `enum` module documentation

## Key Takeaways
- Declare every configuration value once, in one typed class, instead of scattering `os.environ` lookups through the codebase.
- Fail fast at process startup on missing or malformed configuration, rather than failing confusingly mid-request.
- Model the deployment environment as an enum, not a string, so environment-specific branches are type-checked.
- Cache the parsed settings object so environment parsing happens once per process, not once per request.
