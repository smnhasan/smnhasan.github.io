---
title: "Distributed Locking"
parent: "System Design"
grand_parent: "Blog"
nav_order: 5
---

# Distributed Locking

## Learning Objectives
- Understand why scheduled jobs running on multiple replicas need coordination
- Implement a Redis-based distributed lock with a TTL
- Handle "lock not owned" errors safely without corrupting shared state

## Why This Matters
When a service runs several replicas for availability, any scheduler that fires the same
job on every replica will run that job multiple times concurrently unless something
prevents it. For a ride-hailing dispatch system recalculating surge-pricing zones every
five minutes, running that job twice at once could double-apply price adjustments or
race on the same rows. A distributed lock ensures only one replica actually executes the
job at a time, while the others detect the lock and skip their turn.

## The Concept
A distributed lock is a lock whose state lives in a shared store (commonly Redis) rather
than in a single process's memory, so that multiple independent processes can check and
respect it. The essential properties:

- **Atomic acquire.** Acquiring the lock must be a single atomic operation — "set this
  key only if it doesn't already exist" — so two replicas can never both believe they
  hold it. Redis's `SET key value NX EX ttl` does this in one round trip.
- **A TTL, always.** If the process holding the lock crashes before releasing it, the
  lock must expire on its own. Without a TTL, a crashed holder would leave the lock held
  forever, permanently blocking the job.
- **Ownership-checked release.** Only the process that acquired the lock should be able
  to release it. Releasing indiscriminately risks releasing a lock that a *different*
  process has since acquired (because your TTL expired mid-run and someone else grabbed
  it) — this is normally done with a unique token per acquisition and a check-then-delete
  script.
- **Graceful handling of "not owned."** If your release attempt discovers the lock
  is no longer yours, that is an expected outcome (your TTL was too short, or you ran
  long) — log it and move on, don't crash or retry destructively.

## Diagram
```mermaid
sequenceDiagram
    participant R1 as Replica 1
    participant R2 as Replica 2
    participant Redis

    R1->>Redis: SET lock:surge_pricing token1 NX EX 60
    Redis-->>R1: OK (acquired)
    R2->>Redis: SET lock:surge_pricing token2 NX EX 60
    Redis-->>R2: nil (already held)
    R2->>R2: Skip this run
    R1->>R1: Run surge pricing recalculation
    R1->>Redis: Compare-and-delete lock:surge_pricing if value == token1
    Redis-->>R1: Released
```

## Code Example
```python
# distributed_lock.py
import uuid
import logging
import redis

logger = logging.getLogger("dispatch.locks")
r = redis.Redis(host="localhost", port=6379, decode_responses=True)

# Lua script for safe, atomic release: only delete if we still own the lock.
_RELEASE_SCRIPT = """
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
"""


class LockNotOwnedError(Exception):
    pass


class DistributedLock:
    def __init__(self, client, key: str, ttl_seconds: int = 60):
        self.client = client
        self.key = key
        self.ttl_seconds = ttl_seconds
        self.token = str(uuid.uuid4())
        self._release_script = client.register_script(_RELEASE_SCRIPT)

    def acquire(self) -> bool:
        # NX: only set if not already present. EX: auto-expire as a safety net.
        return bool(
            self.client.set(self.key, self.token, nx=True, ex=self.ttl_seconds)
        )

    def release(self) -> None:
        result = self._release_script(keys=[self.key], args=[self.token])
        if result == 0:
            # Expected outcome under TTL expiry or a long-running job — not a bug.
            raise LockNotOwnedError(
                f"Lock '{self.key}' was not held by this process at release time "
                f"(likely expired before the job finished)."
            )


def recalculate_surge_pricing(zones_repository) -> None:
    lock = DistributedLock(r, "lock:surge_pricing_recalc", ttl_seconds=60)

    if not lock.acquire():
        logger.info("surge_pricing_recalc_skipped", extra={"reason": "lock_held"})
        return

    try:
        zones_repository.recalculate_all()
    finally:
        try:
            lock.release()
        except LockNotOwnedError:
            # Safe to ignore: our TTL expired, another replica may have already
            # picked up the lock. Log for visibility, don't re-raise.
            logger.warning("surge_pricing_recalc_lock_expired_before_release")
```

## Common Pitfalls
- **No TTL on the lock**: a crashed holder leaves the job permanently blocked for every
  future run.
- **TTL too short for the job's real runtime**: the lock expires mid-run, a second
  replica starts the same job, and now two replicas are working concurrently — defeats
  the purpose entirely. Measure actual job duration and set TTL with margin.
- **Release without ownership check**: deleting the lock key unconditionally can release
  a lock a different process now legitimately owns.
- **Treating "lock not owned" as fatal**: it's an expected race outcome under TTL
  expiry, not a bug to crash on — log and continue.
- **Single point of failure**: a lock in one Redis instance with no replication can make
  the whole locking mechanism unavailable if that instance goes down; consider Redlock or
  a managed equivalent for higher-stakes locking.

## Try It Yourself
Implement `acquire`/`release` for a lock guarding a nightly reconciliation job, then
simulate a crash: acquire the lock, don't release it, and confirm a second acquire
attempt succeeds only after the TTL has elapsed.

## Further Reading
- Redis official docs: "Distributed Locks with Redis" (the Redlock algorithm page)
- Martin Kleppmann's essay "How to do distributed locking" (a well-known critique of
  Redlock's guarantees, useful for understanding the pattern's limits)
- "Designing Data-Intensive Applications" by Martin Kleppmann — chapter on
  distributed system consistency

## Key Takeaways
- A distributed lock coordinates exclusive execution across multiple independent
  processes using a shared store.
- Always set a TTL so a crashed holder can't block the job forever.
- Release only with an ownership check (a unique token), never unconditionally.
- Treat "lock not owned" at release time as an expected, loggable outcome — not a crash.
