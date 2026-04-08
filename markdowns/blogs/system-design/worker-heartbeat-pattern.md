---
title: "Worker Heartbeat Pattern"
parent: "System Design"
grand_parent: "Blog"
nav_order: 7
---

# Worker Heartbeat Pattern

## Learning Objectives
- Understand why external monitoring can't detect a stalled worker without help
- Implement a heartbeat that a background worker writes on a regular interval
- Design alerting thresholds around heartbeat staleness

## Why This Matters
A video-transcoding worker that pulls jobs from a queue can fail in a way that's
invisible from the outside: the process is still running, still shows up as "alive" to
the process supervisor, but it's stuck — deadlocked on a lock, wedged on a bad input
file, or spinning in an infinite retry loop. From the outside, a stalled worker and a
healthy-but-idle worker look identical unless the worker actively reports its own
liveness. The heartbeat pattern closes that gap.

## The Concept
A **heartbeat** is a small, regular signal a worker writes to a shared, externally
visible location — a database row, a cache key, a metrics endpoint — saying "I was alive
and making progress as of this timestamp." External monitoring then watches the *age* of
the last heartbeat, not the worker's own self-report of health (a wedged worker will
happily report "I'm fine" if you ask it directly; it may not even notice it's stuck).

Key design points:
- **Write the heartbeat from the work loop itself**, ideally after completing each unit
  of work or on a fixed timer — not just once at startup. A worker that heartbeats only
  at startup looks alive forever even after it wedges.
- **Store more than just a timestamp** when useful: current job ID, queue depth seen,
  worker version. This turns "is it alive" into "is it alive *and* making the progress
  we expect."
- **Alert on staleness, not absence.** Missing heartbeats and stale (old) heartbeats are
  the same failure mode — define a max acceptable age (e.g., 3x the expected heartbeat
  interval) and alert when the last heartbeat exceeds it.
- **Make heartbeat writes cheap and non-blocking on the critical path** — a heartbeat
  write should never be slow enough to become part of the problem it's meant to detect.

## Diagram
```mermaid
sequenceDiagram
    participant Worker as Transcode Worker
    participant Store as Heartbeat Store
    participant Monitor as Health Monitor

    loop every job / every 30s
        Worker->>Worker: pull job, transcode
        Worker->>Store: SET heartbeat:worker-7 {ts, current_job}
    end

    Monitor->>Store: GET heartbeat:worker-7 (every 60s)
    alt heartbeat age < threshold
        Store-->>Monitor: recent timestamp
        Monitor->>Monitor: mark healthy
    else heartbeat age > threshold
        Store-->>Monitor: stale timestamp
        Monitor->>Monitor: page on-call: worker stalled
    end
```

## Code Example
```python
# transcode_worker.py
import time
import json
import logging
import redis

logger = logging.getLogger("transcode.worker")
r = redis.Redis(host="localhost", port=6379, decode_responses=True)

HEARTBEAT_INTERVAL_SECONDS = 30
HEARTBEAT_KEY_TEMPLATE = "heartbeat:transcode_worker:{worker_id}"


def write_heartbeat(worker_id: str, current_job_id: str | None) -> None:
    payload = {
        "worker_id": worker_id,
        "timestamp": time.time(),
        "current_job_id": current_job_id,
    }
    key = HEARTBEAT_KEY_TEMPLATE.format(worker_id=worker_id)
    # TTL slightly longer than the interval: if the worker dies, the key
    # eventually disappears too, which also reads as "unhealthy."
    r.set(key, json.dumps(payload), ex=HEARTBEAT_INTERVAL_SECONDS * 3)


def run_worker(worker_id: str, job_queue, transcoder) -> None:
    last_heartbeat = 0.0
    while True:
        job = job_queue.pop(timeout=5)

        now = time.time()
        if now - last_heartbeat >= HEARTBEAT_INTERVAL_SECONDS:
            write_heartbeat(worker_id, current_job_id=job.id if job else None)
            last_heartbeat = now

        if job is None:
            continue

        try:
            transcoder.process(job)
        except Exception:
            logger.exception("transcode_job_failed", extra={"job_id": job.id})
            job_queue.requeue(job)


def check_worker_health(worker_id: str, max_age_seconds: int = 90) -> bool:
    """Used by an external monitor, not the worker itself."""
    raw = r.get(HEARTBEAT_KEY_TEMPLATE.format(worker_id=worker_id))
    if raw is None:
        return False  # no heartbeat at all: worker is down or key expired
    payload = json.loads(raw)
    age = time.time() - payload["timestamp"]
    return age <= max_age_seconds
```

## Common Pitfalls
- **Heartbeat written only at process startup**: catches crashes but not stalls — the
  most important failure mode heartbeats exist to catch.
- **Heartbeat write on the same blocking call that can hang**: if the write itself waits
  on the same resource the worker might be stuck on, it can't report the stall.
- **No staleness threshold, only presence checks**: a key that never expires can look
  "present" forever even if it stopped updating.
- **Heartbeat interval and alert threshold too close together**: normal jitter (a slightly
  longer-than-usual job) triggers false alarms; give the threshold real margin (2-3x the
  interval is a common starting point).

## Try It Yourself
Add a heartbeat write to a long-running loop in a script you have (even a simple polling
loop), store it with a TTL, and write a separate function that reports "healthy" or
"stalled" based on the heartbeat's age.

## Further Reading
- Google SRE Book, chapter on "Monitoring Distributed Systems" — freshness and staleness
  as monitoring signals
- Kubernetes documentation on liveness and readiness probes (a related, container-level
  version of the same idea)
- Celery documentation on worker heartbeats and `celery events`/Flower monitoring

## Key Takeaways
- A heartbeat is a worker actively reporting "I'm alive and making progress," not an
  external system merely checking if the process exists.
- Write heartbeats from inside the active work loop, not just at startup.
- Alert on heartbeat *staleness* (age past a threshold), treating missing and stale the
  same way.
- Keep heartbeat writes cheap so they can't themselves become part of a stall.
