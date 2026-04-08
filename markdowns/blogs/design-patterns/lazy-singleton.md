---
title: "The Lazy Singleton Pattern"
parent: "Design Patterns"
grand_parent: "Blog"
nav_order: 3
---

# The Lazy Singleton Pattern

## Learning Objectives
- Understand what "lazy" initialization means and why it matters for Singletons.
- Implement a lazily-created Singleton using Python-specific idioms.
- Recognize the well-known criticisms of the Singleton pattern and when to avoid it.

## Why This Matters
Some resources genuinely need exactly one instance for the lifetime of a process: a connection pool, an in-memory cache, a configuration loader that parses a file once. Creating that instance eagerly at import time is wasteful if the module is imported but the resource is never used, and it can even crash the program at import time if construction depends on something not yet available (a config file, an environment variable, a database being reachable). Lazy initialization defers the actual construction until the first real use, so importing the module is always cheap and safe, and the expensive or fallible work only happens if and when it's needed.

## The Pattern
A lazy Singleton exposes an access point — a classmethod, a module-level function, or a `__new__` override — that checks whether an instance already exists. If not, it constructs one and stores it (typically in a class attribute or module-level variable); if one already exists, it returns that instance instead of building a new one. In Python, because modules themselves are already singletons (imported once and cached in `sys.modules`), a very idiomatic approach is a module-level "lazy holder" function rather than a class with private constructors, which is more common in languages like Java or C++.

## Diagram
```mermaid
sequenceDiagram
    participant CallerA as Caller A
    participant CallerB as Caller B
    participant Accessor as get_cache()
    participant Instance as CacheStore instance

    CallerA->>Accessor: get_cache()
    Accessor->>Accessor: instance is None?
    Accessor->>Instance: construct CacheStore()
    Accessor-->>CallerA: return instance

    CallerB->>Accessor: get_cache()
    Accessor->>Accessor: instance already exists
    Accessor-->>CallerB: return same instance
```

## Code Example
```python
from __future__ import annotations
import threading
from typing import Optional


class CacheStore:
    """An expensive-to-build in-memory cache, meant to exist once per process."""

    def __init__(self) -> None:
        print("Building CacheStore... (expensive: warming up buffers)")
        self._data: dict[str, str] = {}

    def get(self, key: str) -> Optional[str]:
        return self._data.get(key)

    def set(self, key: str, value: str) -> None:
        self._data[key] = value


_instance: Optional[CacheStore] = None
_lock = threading.Lock()


def get_cache() -> CacheStore:
    """Return the process-wide CacheStore, building it on first use."""
    global _instance
    if _instance is None:
        with _lock:
            # Re-check inside the lock in case another thread built it
            # while we were waiting.
            if _instance is None:
                _instance = CacheStore()
    return _instance


if __name__ == "__main__":
    # Nothing is built yet just from importing this module.
    print("Module imported, no CacheStore built yet.")

    cache_a = get_cache()      # triggers construction
    cache_a.set("theme", "dark")

    cache_b = get_cache()      # reuses the same instance
    print("Same instance:", cache_a is cache_b)
    print("Read from cache_b:", cache_b.get("theme"))
```

A class-based variant, closer to the classic Gang-of-Four shape, overrides `__new__`:

```python
class ConfigLoader:
    _instance: Optional["ConfigLoader"] = None

    def __new__(cls) -> "ConfigLoader":
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance._settings = {"debug": False}
        return cls._instance
```

## Common Pitfalls
- Reaching for Singleton as a substitute for passing dependencies explicitly — it easily becomes a global variable in disguise, making tests fragile because state leaks between them.
- Forgetting thread safety: two threads can race past a naive `if _instance is None` check and build two instances; use a lock, as shown above.
- Building eagerly at module import time "for simplicity," which reintroduces the startup cost and failure modes lazy initialization was meant to avoid.
- Using a Singleton for something that actually needs multiple, independently configured instances (e.g., connecting to two different databases) — that's a sign you need a regular class, not a Singleton.
- Not resetting Singleton state between tests, which causes test pollution and order-dependent failures.

## Try It Yourself
Add a `reset_cache_for_tests()` function that sets the module-level instance back to `None`, and write two tiny test functions that each call `get_cache()`, mutate it, and call `reset_cache_for_tests()` at the end to prove they don't interfere with each other.

## Further Reading
- Gamma, Helm, Johnson, Vlissides — *Design Patterns: Elements of Reusable Object-Oriented Software*, Singleton chapter.
- Refactoring.Guru — "Singleton" pattern guide (including its explicit "when to use it" and "how to implement" sections).
- Google's engineering culture essay "Singletons Considered Stupid" (a widely cited critique of Singleton overuse, aka "Global State is Evil" style writeups referenced by many style guides).

## Key Takeaways
- Lazy initialization defers construction until first actual use, keeping imports cheap and safe.
- Python's module system already gives you a natural Singleton via `sys.modules` caching — a module-level accessor function is often simpler than a class with `__new__` tricks.
- Thread safety matters: guard the lazy-build check with a lock in multi-threaded code.
- Singleton is one of the most overused patterns; prefer explicit dependency passing unless global, single-instance state is a genuine requirement.
