---
title: "The Repository Pattern"
parent: "Design Patterns"
grand_parent: "Blog"
nav_order: 5
---

# The Repository Pattern

## Learning Objectives
- Explain what a Repository is and what problem it solves for data access.
- Implement a typed repository interface with at least two backing implementations.
- Recognize how the Repository pattern keeps business logic independent of storage details.

## Why This Matters
Business logic that calls a database driver, an ORM query, or a third-party API client directly — scattered across many functions — becomes fragile in predictable ways: switching from one data store to another means editing dozens of call sites, testing business rules requires a real database connection, and query logic duplicates itself slightly differently in each place it's needed. The Repository pattern collects all of that data-access code behind one purpose-named interface (like `UserRepository` or `InvoiceRepository`), so the rest of the application talks about *what* data it needs, never *how* that data is fetched or stored.

## The Pattern
Define an abstract repository interface with methods named for the domain operations they support (`get_by_id`, `save`, `list_active`, and so on) rather than for the mechanics underneath. Concrete implementations then wrap the actual storage technology — a SQL database, a document store, or even an in-memory dictionary for tests — behind that same interface. Business logic depends only on the interface, is handed a concrete implementation (often via dependency injection), and never constructs SQL, HTTP calls, or file I/O itself. Swapping storage technology, or testing against an in-memory fake, requires no changes to business logic at all.

## Diagram
```mermaid
classDiagram
    class SubscriberRepository {
        <<interface>>
        +get_by_email(email) Subscriber
        +save(subscriber)
        +list_active() list~Subscriber~
    }
    class SqlSubscriberRepository {
        +get_by_email(email) Subscriber
        +save(subscriber)
        +list_active() list~Subscriber~
    }
    class InMemorySubscriberRepository {
        +get_by_email(email) Subscriber
        +save(subscriber)
        +list_active() list~Subscriber~
    }
    class NewsletterService {
        -repo: SubscriberRepository
        +subscribe(email)
        +active_count() int
    }
    SubscriberRepository <|.. SqlSubscriberRepository
    SubscriberRepository <|.. InMemorySubscriberRepository
    NewsletterService --> SubscriberRepository : depends on
```

## Code Example
```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Optional


@dataclass
class Subscriber:
    email: str
    active: bool = True


class SubscriberRepository(ABC):
    @abstractmethod
    def get_by_email(self, email: str) -> Optional[Subscriber]:
        ...

    @abstractmethod
    def save(self, subscriber: Subscriber) -> None:
        ...

    @abstractmethod
    def list_active(self) -> list[Subscriber]:
        ...


class InMemorySubscriberRepository(SubscriberRepository):
    """Useful for tests and local development — no real database needed."""

    def __init__(self):
        self._data: dict[str, Subscriber] = {}

    def get_by_email(self, email: str) -> Optional[Subscriber]:
        return self._data.get(email)

    def save(self, subscriber: Subscriber) -> None:
        self._data[subscriber.email] = subscriber

    def list_active(self) -> list[Subscriber]:
        return [s for s in self._data.values() if s.active]


class SqlSubscriberRepository(SubscriberRepository):
    """Illustrative only — represents a real SQL-backed implementation."""

    def __init__(self, connection):
        self._conn = connection

    def get_by_email(self, email: str) -> Optional[Subscriber]:
        row = self._conn.execute(
            "SELECT email, active FROM subscribers WHERE email = ?", (email,)
        ).fetchone()
        return Subscriber(email=row[0], active=bool(row[1])) if row else None

    def save(self, subscriber: Subscriber) -> None:
        self._conn.execute(
            "INSERT OR REPLACE INTO subscribers (email, active) VALUES (?, ?)",
            (subscriber.email, subscriber.active),
        )

    def list_active(self) -> list[Subscriber]:
        rows = self._conn.execute(
            "SELECT email, active FROM subscribers WHERE active = 1"
        ).fetchall()
        return [Subscriber(email=r[0], active=bool(r[1])) for r in rows]


class NewsletterService:
    """Business logic — knows nothing about SQL, files, or APIs."""

    def __init__(self, repo: SubscriberRepository):
        self._repo = repo

    def subscribe(self, email: str) -> str:
        existing = self._repo.get_by_email(email)
        if existing and existing.active:
            return f"{email} is already subscribed"
        self._repo.save(Subscriber(email=email, active=True))
        return f"{email} subscribed"

    def active_count(self) -> int:
        return len(self._repo.list_active())


if __name__ == "__main__":
    # No database required to exercise the business logic:
    repo = InMemorySubscriberRepository()
    service = NewsletterService(repo)

    print(service.subscribe("reader@example.com"))
    print(service.subscribe("reader@example.com"))  # already subscribed
    print(service.subscribe("second@example.com"))
    print("Active subscribers:", service.active_count())
```

## Common Pitfalls
- Naming methods after storage mechanics (`run_query`, `execute_sql`) instead of domain operations — that leaks the implementation into the interface and defeats the purpose.
- Building a generic `save(table, data)`-style repository that just wraps a database client one-to-one; a true repository is purpose-named per aggregate, not a thin ORM re-export.
- Adding a repository layer around a trivial script that only ever reads one static file — the extra abstraction adds indirection without a corresponding benefit.
- Letting business logic reach past the repository "just this once" for a special query, which reintroduces the coupling the pattern exists to prevent.

## Try It Yourself
Add a `deactivate(email)` method to the interface and both implementations, then extend `NewsletterService` with an `unsubscribe(email)` method that uses it. Verify the in-memory implementation is enough to test `unsubscribe` fully, with no real database involved.

## Further Reading
- Eric Evans — *Domain-Driven Design*, which formalized the Repository pattern's role around aggregates.
- Martin Fowler — *Patterns of Enterprise Application Architecture*, "Repository" entry.
- Refactoring.Guru — general discussion of separating data access from business logic (see also the related "Data Mapper" pattern).

## Key Takeaways
- A Repository hides *how* data is stored behind an interface named for *what* the domain needs.
- Business logic depends on the repository interface, never on SQL, HTTP clients, or file I/O directly.
- Swapping or faking the storage backend requires no change to business logic.
- Repository methods should read like domain operations, not like thin wrappers over query syntax.
