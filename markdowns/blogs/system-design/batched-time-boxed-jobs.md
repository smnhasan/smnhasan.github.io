---
title: "Batched, Time-Boxed Jobs"
parent: "System Design"
grand_parent: "Blog"
nav_order: 4
---

# Batched, Time-Boxed Jobs

## Learning Objectives
- Design a batch job with explicit batch size, batch count, and runtime caps
- Understand why unbounded batch jobs are dangerous in production
- Implement a time-boxed cleanup job that stops itself safely

## Why This Matters
Cleanup and maintenance jobs — expiring stale records, archiving old data, reconciling
counts — tend to start small and grow with the dataset. A job that processes "all stale
reservations" was fine when there were a thousand rows; a year later there are ten
million, and the same job now runs for six hours, holds row locks the whole time, and
overlaps with the next scheduled run. Bounding a batch job's size and runtime up front is
what keeps this failure mode from ever happening.

## The Concept
A well-designed batch job has three independent caps, each protecting against a
different failure mode:

1. **Batch size** — how many records are processed per unit of work (e.g., per SQL
   statement or per transaction). Keeps any single operation fast and its lock
   footprint small.
2. **Max batches per run** — an upper bound on how many batches one invocation will
   process, regardless of how much backlog exists. This guarantees the job makes bounded
   progress per run rather than trying to drain an arbitrarily large backlog in one go.
3. **Max runtime** — a wall-clock ceiling on the whole run. Even if batch size and count
   look safe on paper, real systems have variance (lock contention, slow replicas), so a
   hard time budget is the last line of defense against a job overrunning its schedule
   window and colliding with the next scheduled run.

When any cap is hit, the job stops cleanly, logs how much work remains, and relies on the
next scheduled run to continue — rather than trying to "finish no matter what." This
turns an open-ended cleanup problem into a steady, predictable trickle of bounded work.

## Diagram
```mermaid
flowchart TD
    Start([Job run starts]) --> Init[batches_done = 0, start_time = now]
    Init --> Check{"batches_done < max_batches\nAND elapsed < max_runtime?"}
    Check -- no --> Stop([Stop cleanly, log remaining backlog])
    Check -- yes --> Fetch[Fetch next batch of stale reservations\nLIMIT batch_size]
    Fetch --> Empty{Batch empty?}
    Empty -- yes --> Stop
    Empty -- no --> Process[Expire/cancel this batch]
    Process --> Inc[batches_done += 1]
    Inc --> Check
```

## Code Example
```python
# expire_stale_reservations.py
import time
from dataclasses import dataclass


@dataclass
class BatchJobConfig:
    batch_size: int = 500
    max_batches_per_run: int = 100
    max_runtime_seconds: int = 300  # 5-minute time box


def expire_stale_reservations(db, config: BatchJobConfig) -> dict:
    """Cancels reservations that were never confirmed within the hold window.
    Bounded on three axes so it can never lock the table indefinitely or
    run past its scheduling window."""
    start_time = time.monotonic()
    batches_done = 0
    total_expired = 0

    while batches_done < config.max_batches_per_run:
        elapsed = time.monotonic() - start_time
        if elapsed >= config.max_runtime_seconds:
            break

        # Each batch is its own short transaction — small lock footprint.
        stale_ids = db.fetch_stale_reservation_ids(limit=config.batch_size)
        if not stale_ids:
            break

        with db.transaction():
            db.expire_reservations(stale_ids)

        total_expired += len(stale_ids)
        batches_done += 1

    remaining = db.count_stale_reservations()
    return {
        "batches_done": batches_done,
        "total_expired": total_expired,
        "elapsed_seconds": round(time.monotonic() - start_time, 2),
        "estimated_remaining_backlog": remaining,
    }
```

```sql
-- fetch_stale_reservation_ids: kept cheap and index-backed, LIMIT enforces batch_size
SELECT id
FROM reservations
WHERE status = 'pending'
  AND created_at < NOW() - INTERVAL '30 minutes'
ORDER BY created_at
LIMIT :batch_size;
```

```yaml
# scheduler config: run every 10 minutes, well clear of the 5-minute time box
expire-stale-reservations:
  schedule: "*/10 * * * *"
  timeout_seconds: 360  # slightly above max_runtime_seconds as a hard kill switch
```

## Common Pitfalls
- **Only capping batch size**: without a max-batches-per-run cap, a large backlog still
  makes the job run indefinitely — it just does so in small, well-behaved steps.
- **No wall-clock cap**: batch size and count assume normal conditions; a slow database
  or lock contention can blow past expectations without a runtime ceiling.
- **Scheduling overlap**: if the job's timeout isn't comfortably shorter than its
  schedule interval, a slow run can overlap the next one — pair this pattern with
  distributed locking (see the dedicated tutorial) to prevent concurrent runs.
- **Silently dropping backlog**: stopping without logging or alerting on remaining
  backlog hides a growing problem until it's an emergency.

## Try It Yourself
Pick a cleanup task in a system you know (expiring sessions, archiving old logs,
deleting soft-deleted rows). Write out the three cap values you'd choose and justify each
one in one sentence, based on how large the table is and how often the job runs.

## Further Reading
- "Designing Data-Intensive Applications" by Martin Kleppmann — chapter on batch
  processing
- PostgreSQL docs on `LIMIT`/`OFFSET` and keyset pagination for efficient batch fetching
- Google SRE Book, chapter on "Handling Overload" — the same bounding logic applies to
  background jobs as to request traffic

## Key Takeaways
- Bound batch jobs on three axes: batch size, max batches per run, and max runtime.
- Stopping cleanly and letting the next scheduled run continue is safer than trying to
  finish an unbounded backlog in one go.
- Always log or alert on remaining backlog so growth is visible before it's a crisis.
- Pair time-boxing with distributed locking to prevent overlapping runs.
