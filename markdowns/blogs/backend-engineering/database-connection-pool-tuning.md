---
title: "Tuning a Database Connection Pool"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 5
---

# Tuning a Database Connection Pool

## Learning Objectives
- Explain why applications reuse a pool of database connections instead of opening one per request
- Configure pool size, overflow, timeout, recycling, and pre-ping settings, and state what each one protects against
- Diagnose common pool-related failures (exhaustion, stale connections) from their symptoms

## Why This Matters
Opening a new database connection is expensive — a TCP handshake, authentication, and often TLS negotiation — commonly tens of milliseconds. Doing that on every request would dominate latency and could overwhelm the database with connection churn alone. A connection pool amortizes that cost by keeping a set of already-authenticated connections open and handing them out to requests as needed. But a pool is not "set it and forget it": every one of its settings is a trade-off between throughput, resource usage on the database server, and how the application degrades under load or after a network blip. Getting these wrong causes some of the most confusing production incidents — requests timing out for no visible reason, or a service that works fine until the database restarts.

## The Concept
A connection pool sits between the application and the database, tracking connections in three rough states: **checked out** (in use by a request right now), **idle** (open, healthy, waiting to be reused), and **overflow** (extra connections created beyond the base pool size to absorb a burst). The key settings:

- **pool_size** — the number of connections kept open and ready even when idle. Too small and requests queue waiting for a free connection under normal load; too large and you waste connections the database has to hold state for, potentially hitting the database's own connection limit when multiplied across every application instance.
- **max_overflow** — how many additional connections beyond `pool_size` can be created temporarily during a burst. This absorbs spikes without permanently paying for that capacity at idle.
- **pool_timeout** — how long a request will wait for a connection to become available before giving up with an error. This turns "the pool is exhausted" into a bounded, visible failure instead of an indefinite hang.
- **pool_recycle** — the maximum age (in seconds) a connection is allowed to reach before the pool discards and replaces it, protecting against database-side or load-balancer-side idle timeouts that silently kill old connections.
- **pool_pre_ping** — issues a cheap "is this connection still alive" check before handing a pooled connection to a request, trading a small latency cost for eliminating a class of "stale connection" errors after network blips or database failovers.
- **LIFO vs FIFO** — LIFO (last-in-first-out) reuses the most recently returned connection first, which keeps a smaller working set warm under moderate load; FIFO cycles through all connections evenly, which can be preferable when you want to detect a dying connection sooner rather than leaving it idle at the bottom of the stack.

```mermaid
flowchart TB
    A[Request needs a connection] --> B{Idle connection available?}
    B -- yes --> C[Pre-ping check]
    C -- alive --> D[Hand connection to request]
    C -- dead --> E[Discard, open replacement]
    E --> D
    B -- no --> F{Below max_overflow?}
    F -- yes --> G[Open new overflow connection]
    G --> D
    F -- no --> H{Waited less than pool_timeout?}
    H -- yes --> B
    H -- no --> I[Raise: pool exhausted]
```

## Code Example
Consider a food-delivery service whose API handles bursty traffic around meal times, backed by a managed PostgreSQL instance that recycles idle connections after ten minutes.

```python
from sqlalchemy import create_engine
from sqlalchemy.pool import QueuePool

engine = create_engine(
    "postgresql+psycopg://app_user:secret@db.internal:5432/delivery",
    poolclass=QueuePool,
    pool_size=10,          # steady-state connections kept warm per app instance
    max_overflow=15,       # absorb lunch/dinner rush bursts beyond pool_size
    pool_timeout=5,        # fail fast rather than hang a request indefinitely
    pool_recycle=540,      # recycle before the DB's 600s idle timeout hits
    pool_pre_ping=True,    # detect connections killed by a failover or blip
)
```

Sizing `pool_size` correctly depends on how many application instances share the database: if this service runs on 8 instances and the database allows 200 connections, `pool_size=10` with `max_overflow=15` per instance caps worst-case usage at `8 * 25 = 200` — right at the ceiling, which is too tight in practice. A safer target leaves headroom for administrative connections and other services:

```python
# With 8 instances and a 200-connection database limit, aim for
# well under the ceiling at full overflow, e.g. 8 * (8 + 10) = 144.
engine = create_engine(
    "postgresql+psycopg://app_user:secret@db.internal:5432/delivery",
    pool_size=8,
    max_overflow=10,
    pool_timeout=5,
    pool_recycle=540,
    pool_pre_ping=True,
)
```

## Common Pitfalls
- Sizing `pool_size` per instance without accounting for the total number of instances, silently exceeding the database's max-connections limit as the service scales horizontally.
- Setting `pool_recycle` longer than (or equal to) the database's or load balancer's own idle-connection timeout, so connections die from the server side before the pool thinks to replace them.
- Skipping `pool_pre_ping` and then treating the resulting intermittent "connection closed" errors as a database reliability problem rather than a pool configuration gap.
- Setting `pool_timeout` very high (or unset) so that, under real exhaustion, requests hang for minutes instead of failing fast with a clear, actionable error.
- Forgetting that background jobs and request-serving code often need separate pools sized for their very different concurrency patterns.

## Try It Yourself
Given a database with a 100-connection limit and a service that runs 5 instances, compute a `pool_size` and `max_overflow` that leaves at least 20 connections of headroom at worst case, and write out the arithmetic justifying your numbers.

## Further Reading
- SQLAlchemy documentation, "Engine Configuration" and "Connection Pooling"
- PostgreSQL documentation, "max_connections" and the case for external pooling with PgBouncer
- The book *Designing Data-Intensive Applications* by Martin Kleppmann, chapter on reliability, for the broader context of resource exhaustion failures

## Key Takeaways
- A connection pool trades the cost of opening connections for the responsibility of sizing and maintaining them correctly.
- `pool_size` and `max_overflow` must be planned against the database's total connection limit across all application instances combined, not per instance in isolation.
- `pool_recycle` and `pool_pre_ping` exist specifically to survive connections that die silently on the server side.
- A bounded `pool_timeout` turns pool exhaustion into a fast, visible error instead of an indefinite hang.
