---
title: "Fire-and-Forget Background Tasks"
parent: "System Design"
grand_parent: "Blog"
nav_order: 3
---

# Fire-and-Forget Background Tasks

## Learning Objectives
- Understand when it's appropriate to dispatch work without waiting for its result
- Implement a fire-and-forget task from a request handler correctly
- Recognize the observability and error-handling obligations this pattern creates

## Why This Matters
Not every piece of work triggered by a request needs to finish before the caller gets a
response. Sending a receipt notification after an order is placed doesn't need to block
the checkout response — the customer cares that their order succeeded, not that the
email was sent. Dispatching such work "fire-and-forget" keeps request latency low, but it
removes the safety net of a return value and a caller who's watching for failure, so it
must be adopted deliberately, not by accident.

## The Concept
A fire-and-forget task is background work started by a request handler that the handler
does **not** wait on and does **not** receive a result from. The request completes and
returns to the client as soon as the task is scheduled — not when it finishes.

This is a legitimate and common pattern, but it comes with real tradeoffs:
- **No return value.** The caller can never learn the outcome through the original
  request/response cycle. If the caller needs to know success/failure, this is the
  wrong pattern.
- **The task needs its own error handling.** An exception inside a fire-and-forget task
  has nowhere to propagate to — if you don't catch and log it yourself, it disappears
  silently.
- **The task needs its own observability.** Since no caller is watching, you need
  metrics, logs, or traces on the task itself to know it ran, how long it took, and
  whether it failed.
- **Idempotency and retries become your problem.** If the task can fail, decide up front
  whether it retries, and whether retrying is safe to run twice.

Use fire-and-forget for side effects that are not required for the primary request to be
considered successful: notifications, analytics events, cache warming, non-critical
webhooks. Do not use it for anything the caller needs to confirm happened.

## Diagram
```mermaid
sequenceDiagram
    participant Client
    participant API as Order API
    participant Queue as Task Runner
    participant Notif as Notification Worker

    Client->>API: POST /orders
    API->>API: Persist order (critical path)
    API->>Queue: schedule(send_receipt, order_id)
    API-->>Client: 201 Created (does not wait on notification)
    Queue->>Notif: run send_receipt(order_id)
    Notif->>Notif: try: send email / except: log + metric
```

## Code Example
```python
# order_api.py
import asyncio
import logging

logger = logging.getLogger("order_api")


async def send_receipt_email(order_id: str, email_client) -> None:
    """Runs detached from the request. Must handle its own errors —
    there is no caller left to catch an exception raised here."""
    try:
        order = await email_client.load_order(order_id)
        await email_client.send(
            to=order.customer_email,
            template="order_receipt",
            context={"order_id": order_id, "total": order.total},
        )
        logger.info("receipt_sent", extra={"order_id": order_id})
    except Exception:
        # Never let a background task raise into the event loop unhandled.
        logger.exception("receipt_send_failed", extra={"order_id": order_id})
        # Optionally: push to a dead-letter queue for manual retry.


async def create_order(order_data: dict, db, email_client) -> dict:
    order = await db.insert_order(order_data)

    # Fire-and-forget: schedule the task and immediately move on.
    # asyncio.create_task starts it concurrently; we deliberately do not await it.
    task = asyncio.create_task(send_receipt_email(order.id, email_client))

    # Keep a reference so the task isn't garbage-collected mid-flight, and
    # attach a done-callback purely for observability — not to propagate errors.
    task.add_done_callback(
        lambda t: logger.debug("receipt_task_finished", extra={"order_id": order.id})
    )

    return {"id": order.id, "status": "created"}
```

```python
# What NOT to do: this silently swallows failures because nothing
# ever awaits the task or inspects its exception.
def create_order_unsafe(order_data, db, email_client):
    order = db.insert_order(order_data)
    asyncio.ensure_future(send_receipt_email(order.id, email_client))  # fire and forget the wrong way
    return {"id": order.id}
```

## Common Pitfalls
- **Letting the task get garbage-collected**: in Python's asyncio, an unreferenced task
  can be collected before it finishes; always hold a reference (a set of in-flight
  tasks, or a proper task queue) until completion.
- **No error handling inside the task**: an uncaught exception in a fire-and-forget
  coroutine is often just logged as a generic "Task exception was never retrieved"
  warning, or worse, silently dropped.
- **No metrics or alerting**: without dashboards on task success/failure rate, a broken
  background task can fail for weeks before anyone notices.
- **Using it for critical-path work**: if the caller needs to know the outcome (e.g., a
  payment charge), this pattern is the wrong tool — use a synchronous call or a
  task queue with a trackable status instead.

## Try It Yourself
Take an API endpoint you control (or write a small one) that currently does something
non-essential synchronously — like writing an analytics event. Convert it to a
fire-and-forget task, add explicit error logging inside the task, and add a counter
metric for success/failure.

## Further Reading
- Python `asyncio` docs, section on Tasks and "Task was destroyed but it is pending"
- Celery documentation on task queues, as the "durable" alternative to in-process
  fire-and-forget
- "Designing Data-Intensive Applications" by Martin Kleppmann — chapter on asynchronous
  processing and message-passing systems

## Key Takeaways
- Fire-and-forget dispatches work without the caller waiting for or receiving a result.
- It only belongs on non-critical side effects, never on work the caller must confirm.
- The task must handle its own errors and be observable on its own — no one else will
  notice if it fails.
- Hold a reference to in-flight tasks to avoid premature garbage collection.
