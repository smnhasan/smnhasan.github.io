---
title: "Hybrid ORM/Validation Models: One Class, Two Jobs"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 2
---

# Hybrid ORM/Validation Models: One Class, Two Jobs

## Learning Objectives
- Understand the difference between a database mapping layer and an API validation layer, and why they traditionally require separate classes
- Use a hybrid ORM library to define a single model class that is simultaneously a SQL table mapping and a request/response schema
- Recognize when to split the hybrid model back into separate read/write/table variants as an API grows

## Why This Matters
In a typical layered backend, you end up writing the same shape three times: an ORM model describing the database table, an input schema validating what a client is allowed to send, and an output schema describing what a client is allowed to see. Keeping all three in sync by hand is a steady source of drift — a column gets added to the table but never exposed in the API, or a validation rule lives in the schema but not the model. Hybrid ORM libraries collapse this duplication for the common case, letting one class definition serve as both the table mapping and the API contract, falling back to specialized subclasses only where the shapes genuinely diverge.

## The Concept
A hybrid model class is built on top of a data-validation library (fields, types, defaults, validators) and a SQL ORM (table name, primary keys, relationships) at the same time. When you mark a class as a "table" model, it behaves like a normal ORM entity you can add to a session and commit. When you use the same class — or a subclass without the table flag — purely as a schema, it behaves like a plain validated data object, useful for request bodies and response payloads.

The pattern that keeps this maintainable in real projects is to define three related classes per resource: a shared base with the common fields, a table-mapped subclass for persistence, and one or two schema-only subclasses for what comes in over the API versus what goes back out (hiding fields like internal IDs or timestamps you don't want a client setting).

## Code Example
Consider a library lending system tracking book copies and loans.

```python
from datetime import datetime
from typing import Optional

from sqlmodel import Field, SQLModel, create_engine, Session, select


class BookCopyBase(SQLModel):
    isbn: str = Field(index=True)
    shelf_location: str
    is_reference_only: bool = False


class BookCopy(BookCopyBase, table=True):
    """The persisted row — has a database identity."""
    id: Optional[int] = Field(default=None, primary_key=True)
    added_at: datetime = Field(default_factory=datetime.utcnow)


class BookCopyCreate(BookCopyBase):
    """What a librarian is allowed to submit when cataloging a new copy."""
    pass


class BookCopyPublic(BookCopyBase):
    """What the API returns — includes the generated id, hides nothing sensitive."""
    id: int
    added_at: datetime


engine = create_engine("sqlite:///library.db")
SQLModel.metadata.create_all(engine)


def catalog_copy(payload: BookCopyCreate) -> BookCopyPublic:
    with Session(engine) as session:
        copy = BookCopy.model_validate(payload)  # validated schema -> table row
        session.add(copy)
        session.commit()
        session.refresh(copy)
        return BookCopyPublic.model_validate(copy)


def find_copies_by_isbn(isbn: str) -> list[BookCopyPublic]:
    with Session(engine) as session:
        rows = session.exec(select(BookCopy).where(BookCopy.isbn == isbn)).all()
        return [BookCopyPublic.model_validate(r) for r in rows]
```

Wiring this into a web framework is what makes the pattern pay off — the same `BookCopyCreate` class serves as the request-body type and its own validator, and `BookCopyPublic` serves as the declared response type, with no separate serializer code:

```python
from fastapi import FastAPI

app = FastAPI()


@app.post("/copies", response_model=BookCopyPublic)
def create_copy(payload: BookCopyCreate):
    return catalog_copy(payload)


@app.get("/copies", response_model=list[BookCopyPublic])
def list_copies(isbn: str):
    return find_copies_by_isbn(isbn)
```

## Common Pitfalls
- Using a single `table=True` class directly as the request schema, which lets clients set database-internal fields (primary keys, timestamps) that should only ever be server-assigned.
- Forgetting that relationship fields on a hybrid model can trigger lazy-loading queries outside of an active session, producing a runtime error when serializing a response after the session closed.
- Treating the hybrid model as a replacement for migrations — schema changes to the table-mapped class still need a migration tool to apply them to an existing database.
- Over-sharing one schema for both create and update operations, when updates usually need every field optional and creates usually need most fields required.

## Try It Yourself
Add a `BookCopyUpdate` schema where every field is optional, and write a `PATCH /copies/{copy_id}` handler that loads the existing row, applies only the fields the client actually sent, and commits — without ever letting the client change `id` or `added_at`.

## Further Reading
- SQLModel official documentation (by the author of FastAPI, built explicitly to unify Pydantic and SQLAlchemy)
- SQLAlchemy ORM documentation, "Mapping Classes"
- Pydantic documentation, "Models"

## Key Takeaways
- Hybrid ORM/schema classes remove the duplication between "how it's stored" and "how it's exposed" for the common, non-divergent case.
- Splitting into base/table/create/public subclasses keeps server-only fields out of client-writable schemas while still sharing field definitions.
- The hybrid model does not replace a migration tool — it only removes duplicate class definitions, not schema versioning.
- Reach for separate, hand-written schemas the moment the API shape and the storage shape genuinely diverge (denormalized views, computed fields, versioned APIs).
