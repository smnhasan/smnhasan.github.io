---
title: "Polyglot Persistence: Using the Right Datastore for Each Job"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 6
---

# Polyglot Persistence: Using the Right Datastore for Each Job

## Learning Objectives
- Explain why a single database, however capable, is rarely the right fit for every access pattern in a system
- Map common access patterns (transactional records, flexible documents, hot lookups, similarity search) to the datastore category best suited to each
- Design a system that combines multiple datastores without turning consistency into an unmanageable problem

## Why This Matters
It's tempting to keep everything in one relational database because it's familiar and transactionally safe. But real systems accumulate access patterns a relational database handles poorly: sub-millisecond lookups by key under heavy read load, loosely structured records whose shape varies by type, or "find things similar to this one" queries over high-dimensional data. Forcing all of these into one engine either works badly (slow, awkward queries) or requires expensive workarounds. Polyglot persistence means deliberately choosing more than one type of datastore in a single system, each doing the job it was built for, and being explicit about how data flows and stays consistent between them.

## The Concept
Four broad datastore categories cover most access patterns:

- **Relational** — strong schema, multi-row transactions, joins. Best for data with strict integrity rules and relationships that must never go inconsistent (money, inventory counts, orders).
- **Document** — flexible, often nested schema, good for data whose shape varies by type or evolves quickly without a migration. Best when you mostly read and write whole records by their own key.
- **Cache / key-value** — extremely fast reads and writes, usually in memory, often with expiration. Best for data that's expensive to compute or fetch but tolerates being briefly stale.
- **Vector** — stores embeddings and supports similarity search ("find the nearest N to this point"). Best for recommendation, semantic search, and matching problems that don't reduce to exact lookups.

The discipline that makes polyglot persistence work rather than becoming a mess is picking one system as the **source of truth** for each piece of data, and treating every other copy as a derived, rebuildable projection. If the cache or vector index is lost, it should be possible to rebuild it entirely from the source of truth — never the other way around.

```mermaid
flowchart LR
    Client[API Client] --> API[Ticket Booking API]
    API -->|orders, seat holds, payments| SQL[(Relational DB\nsource of truth)]
    API -->|event descriptions, venue metadata| Doc[(Document Store)]
    API -->|hot seat-map lookups| Cache[(Key-Value Cache)]
    API -->|"similar events" search| Vec[(Vector Store)]
    SQL -.rebuilds.-> Cache
    Doc -.embeds into.-> Vec
```

## Code Example
Consider a ticket-booking system for live events. Orders and seat inventory need strict transactional correctness; event descriptions vary wildly by category (concert, sports, theater) and don't fit one fixed schema; seat-map availability is read constantly and must be fast; and a "you might also like this event" feature needs similarity search over event descriptions.

```python
from dataclasses import dataclass

import psycopg
import redis.asyncio as redis
from pymongo import AsyncMongoClient
import numpy as np

pg_conn = psycopg.connect("postgresql://localhost/tickets")     # relational: source of truth for orders
mongo = AsyncMongoClient("mongodb://localhost")["events"]        # document: flexible event metadata
cache = redis.Redis(host="localhost", decode_responses=True)     # key-value: hot seat availability
# A vector index client (e.g. pgvector, Pinecone, Weaviate) would be initialized similarly.


def reserve_seat(order_id: str, event_id: str, seat_id: str, price_cents: int) -> None:
    """Transactional write — correctness matters more than speed here."""
    with pg_conn.transaction():
        pg_conn.execute(
            "UPDATE seats SET status = 'held', order_id = %s "
            "WHERE event_id = %s AND seat_id = %s AND status = 'available'",
            (order_id, event_id, seat_id),
        )
        pg_conn.execute(
            "INSERT INTO order_items (order_id, seat_id, price_cents) VALUES (%s, %s, %s)",
            (order_id, seat_id, price_cents),
        )
    # The cache is a derived projection: invalidate rather than trying to keep it
    # perfectly in sync inside the transaction above.
    cache.delete(f"seatmap:{event_id}")


async def get_seat_map(event_id: str) -> dict:
    """Hot read path — served from cache, falling back to the source of truth."""
    cached = await cache.get(f"seatmap:{event_id}")
    if cached:
        return json.loads(cached)
    rows = pg_conn.execute(
        "SELECT seat_id, status FROM seats WHERE event_id = %s", (event_id,)
    ).fetchall()
    seat_map = {seat_id: status for seat_id, status in rows}
    await cache.set(f"seatmap:{event_id}", json.dumps(seat_map), ex=30)
    return seat_map


async def store_event_description(event_id: str, description: dict) -> None:
    """Flexible, category-dependent shape — a document store fits better than
    a rigid relational schema with dozens of mostly-null columns."""
    await mongo.events.update_one(
        {"event_id": event_id}, {"$set": description}, upsert=True
    )


def find_similar_events(embedding: np.ndarray, top_k: int = 5) -> list[str]:
    """Similarity search over event embeddings — not an exact-match query,
    so a relational WHERE clause cannot express this efficiently."""
    # vector_index.query(embedding, top_k=top_k) -> list of event_ids
    raise NotImplementedError("illustrative — depends on chosen vector store")
```

## Common Pitfalls
- Treating a derived store (cache, search index) as if it were authoritative, so a bug in it corrupts data with no way to recover from the source of truth.
- Adding a new datastore for every new access pattern without weighing the operational cost — each store is another thing to back up, monitor, and keep available.
- Skipping cache invalidation logic and relying purely on short expirations, which quietly serves stale data during the gap and can mask real bugs.
- Splitting a single logical transaction across two datastores (e.g. writing the order to SQL and decrementing inventory in a separate document store) without a compensating mechanism for partial failure.

## Try It Yourself
Sketch (in comments or a short doc, no need to run it) what happens if the relational write in `reserve_seat` succeeds but the cache invalidation call fails outright. Then write the retry or fallback logic that keeps the seat map from serving stale "available" data indefinitely.

## Further Reading
- Martin Fowler, "PolyglotPersistence" (the article that named the pattern)
- *Designing Data-Intensive Applications* by Martin Kleppmann, chapters on data models and replication
- Redis documentation, "Caching Patterns" (cache-aside, write-through)

## Key Takeaways
- Different access patterns are genuinely best served by different categories of datastore — relational, document, key-value, vector.
- Always designate one system as the source of truth per piece of data; every other copy should be rebuildable from it.
- Each additional datastore adds operational surface area, so add one only when the access pattern actually demands it.
- Cache invalidation and cross-store consistency need explicit design — they don't happen automatically just because you picked the "right" store for each job.
