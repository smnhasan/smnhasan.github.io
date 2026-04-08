---
title: "Handling Database Statement Timeouts"
parent: "System Design"
grand_parent: "Blog"
nav_order: 6
---

# Handling Database Statement Timeouts

## Learning Objectives
- Treat query timeouts as an expected, first-class error case rather than a crash
- Match specific database error/SQLSTATE codes instead of catching everything broadly
- Design a graceful fallback for when a query times out

## Why This Matters
A matchmaking service computing a live leaderboard might run a query that's normally
fast but occasionally slow — a spike in concurrent players, a missing index kicking in
on an edge case, a lock held by a competing write. If that query has a statement timeout
configured (as it should), it will sometimes fail with a specific "query canceled due to
statement timeout" error. How the application responds to that specific error is a
design decision, not an accident: crash the request, or degrade gracefully and keep
serving players a usable (if slightly stale) response.

## The Concept
A **statement timeout** is a limit the database enforces on how long a single query is
allowed to run before it's forcibly canceled. Configuring one is good practice — it
protects the database from runaway queries holding resources indefinitely. But
configuring a timeout only helps if the application *handles* the resulting error
correctly.

Handling it well means:
- **Matching the specific error**, not a broad `except Exception`. PostgreSQL, for
  example, raises SQLSTATE `57014` ("query_canceled") for a statement timeout — distinct
  from other transient errors like connection failures. Catching precisely lets you
  respond differently to a timeout than to, say, a constraint violation.
- **Treating it as expected, not exceptional in the alarming sense.** A timeout under
  load is a known, anticipated failure mode. It should be logged and metriced, but it
  should not page someone at 3am on its own (a *rate* of timeouts might), and it
  should not crash the whole request unnecessarily.
- **Falling back gracefully.** Depending on the use case: serve a cached/last-known-good
  result, serve a degraded (e.g., unranked or partial) response, or retry once with a
  narrower query. The fallback should be cheap and safe — never a fallback that could
  itself time out the same way.

## Code Example
```python
# leaderboard_query.py
import logging
import psycopg2
import psycopg2.errorcodes

logger = logging.getLogger("matchmaking.leaderboard")

STATEMENT_TIMEOUT_MS = 800  # aggressive: this endpoint must stay snappy


def fetch_live_leaderboard(conn, region: str) -> list[dict]:
    """Runs a potentially expensive ranking query with a tight timeout,
    and degrades gracefully instead of failing the whole request."""
    try:
        with conn.cursor() as cur:
            cur.execute(f"SET LOCAL statement_timeout = {STATEMENT_TIMEOUT_MS}")
            cur.execute(
                """
                SELECT player_id, display_name, rating
                FROM live_ratings
                WHERE region = %s
                ORDER BY rating DESC
                LIMIT 50
                """,
                (region,),
            )
            rows = cur.fetchall()
            return [
                {"player_id": r[0], "display_name": r[1], "rating": r[2]}
                for r in rows
            ]

    except psycopg2.errors.QueryCanceled as exc:
        # SQLSTATE 57014 — this is the specific "statement timeout" error.
        # Confirm the code explicitly rather than assuming every QueryCanceled
        # is a timeout (a manual pg_cancel_backend() raises the same class).
        sqlstate = exc.pgcode
        if sqlstate == psycopg2.errorcodes.QUERY_CANCELED:
            logger.warning(
                "leaderboard_query_timed_out",
                extra={"region": region, "timeout_ms": STATEMENT_TIMEOUT_MS},
            )
            return fetch_cached_leaderboard(region)
        raise  # a different cause of cancellation — don't mask it

    except psycopg2.Error:
        logger.exception("leaderboard_query_failed", extra={"region": region})
        raise  # a real, unexpected DB error — this should surface normally


def fetch_cached_leaderboard(region: str) -> list[dict]:
    """Cheap, fast fallback: last computed snapshot, may be a few minutes stale."""
    cached = cache.get(f"leaderboard:{region}")
    return cached or []  # empty is an acceptable degraded state for this endpoint
```

```sql
-- Per-session default so every connection has a sane ceiling even if the
-- application forgets to set one explicitly for a given query.
ALTER ROLE matchmaking_service SET statement_timeout = '2s';
```

## Common Pitfalls
- **Catching every exception the same way**: lumping timeouts in with syntax errors or
  connection drops means you can't respond appropriately to each, and you lose the
  ability to alert on timeout *rate* specifically.
- **No statement timeout configured at all**: without one, a slow query can hold
  connections and locks indefinitely, eventually starving the whole connection pool.
- **A fallback that can also time out**: if the "graceful" fallback is another slow
  query against the same contended table, you haven't actually degraded gracefully.
- **Silent fallback with no metric**: if timeouts aren't tracked, a rising timeout rate
  (an early warning sign of a real problem) goes unnoticed until it's an outage.

## Try It Yourself
Add a statement timeout to a query in a project you control, deliberately trigger it
(e.g., with `pg_sleep()` in a test), and write a handler that catches the specific
timeout error code and falls back to a cached or default value instead of raising.

## Further Reading
- PostgreSQL official docs: `statement_timeout` configuration parameter and Appendix A
  (Error Codes) for SQLSTATE `57014`
- psycopg2 documentation on exception classes and `pgcode`
- "Release It!" by Michael Nygard — chapter on timeouts as a stability pattern

## Key Takeaways
- Configure statement timeouts deliberately; don't rely on defaults.
- Match specific error/SQLSTATE codes so timeouts are handled differently from other
  failures.
- Treat a timeout as an expected outcome with a graceful fallback, not a crash.
- Monitor timeout *rate* — an occasional timeout is normal, a rising rate is a signal.
