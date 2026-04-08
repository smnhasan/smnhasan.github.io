---
title: "Self-Healing Consumer Loops"
parent: "System Design"
grand_parent: "Blog"
nav_order: 8
---

# Self-Healing Consumer Loops

## Learning Objectives
- Understand why one bad message shouldn't be able to kill a whole consumer process
- Wrap a consumer loop's message handling in retry/backoff logic that isolates failures
- Distinguish transient failures (retry) from poison messages (route aside, keep going)

## Why This Matters
A consumer process for a food-delivery order-events queue might run for weeks, handling
millions of messages, before it encounters one it can't process — a malformed payload,
a downstream dependency that's briefly down, a message referencing an order that was
since deleted. If the consumer loop has no failure isolation, that single message can
throw an unhandled exception, crash the process, and take the entire consumer offline
until someone notices and restarts it — along with every other message waiting behind it.
A self-healing loop treats failure at the per-message level as normal and keeps running.

## The Concept
A self-healing consumer loop wraps the processing of *each message* in its own error
boundary, rather than letting an exception from one message propagate up and kill the
loop. The design has a few standard ingredients:

- **Per-message try/except inside the loop**, not around the loop. The loop itself
  should be nearly impossible to exit due to a message-processing error.
- **Retry with backoff for transient failures** (a downstream timeout, a brief network
  blip) — a fixed number of attempts with increasing delay, not an infinite retry that
  could wedge the consumer on one message forever.
- **A dead-letter path for messages that keep failing** — after retries are exhausted,
  move the message aside (a dead-letter queue or table) instead of dropping it silently
  or retrying forever. This keeps the main queue flowing while preserving the failed
  message for later investigation.
- **Metrics and logs per outcome** (processed / retried / dead-lettered) so a rising
  failure rate is visible before it becomes a backlog crisis.

## Diagram
```mermaid
flowchart TD
    A[Consumer loop: pull next message] --> B[Process message]
    B -->|success| C[ack + continue loop]
    B -->|transient error| D{Retries left?}
    D -- yes --> E[Backoff, retry same message]
    E --> B
    D -- no --> F[Send to dead-letter queue]
    F --> C
```

## Code Example
```python
# order_events_consumer.py
import time
import logging

logger = logging.getLogger("order_events.consumer")

MAX_RETRIES = 3
BASE_BACKOFF_SECONDS = 1.0


class TransientProcessingError(Exception):
    """Raised for errors expected to succeed on retry (timeouts, brief outages)."""


def process_order_event(event: dict) -> None:
    """Business logic. Raises TransientProcessingError for retryable failures,
    and lets programming errors (bugs) surface as-is so they're visible, not
    silently retried forever."""
    if event.get("type") == "order_created":
        _update_dispatch_board(event)
    else:
        logger.warning("unknown_event_type", extra={"event_type": event.get("type")})


def _update_dispatch_board(event):
    # Simulated downstream call that can fail transiently.
    ...


def handle_message_with_retries(event: dict, dead_letter_queue) -> None:
    """This is the failure boundary: nothing raised in here should ever
    escape and kill the outer consumer loop."""
    attempt = 0
    while True:
        attempt += 1
        try:
            process_order_event(event)
            return  # success
        except TransientProcessingError as exc:
            if attempt >= MAX_RETRIES:
                logger.error(
                    "event_dead_lettered_after_retries",
                    extra={"event_id": event.get("id"), "attempts": attempt},
                )
                dead_letter_queue.send(event, reason=str(exc))
                return
            backoff = BASE_BACKOFF_SECONDS * (2 ** (attempt - 1))
            logger.warning(
                "event_retry_scheduled",
                extra={"event_id": event.get("id"), "attempt": attempt, "backoff": backoff},
            )
            time.sleep(backoff)
        except Exception:
            # Not a known transient case — could be a real bug or a poison
            # message (bad schema). Dead-letter immediately; don't retry
            # something that will never succeed.
            logger.exception(
                "event_processing_failed_unexpectedly",
                extra={"event_id": event.get("id")},
            )
            dead_letter_queue.send(event, reason="unexpected_error")
            return


def run_consumer_loop(queue, dead_letter_queue) -> None:
    """The outer loop itself has no try/except around processing — it doesn't
    need one, because handle_message_with_retries never lets an exception
    escape. This is what makes the loop self-healing rather than fragile."""
    while True:
        event = queue.receive(timeout=5)
        if event is None:
            continue
        handle_message_with_retries(event, dead_letter_queue)
        queue.acknowledge(event)
```

## Common Pitfalls
- **Catching exceptions around the whole loop instead of per message**: this can leave
  the loop in an inconsistent state (e.g., message partially processed, offset not
  committed correctly) rather than cleanly isolating the one failure.
- **Infinite retries on the same message**: a message that can never succeed (bad
  schema, permanently missing dependency) will block the queue forever if there's no
  retry cap and dead-letter path.
- **No distinction between transient and permanent failures**: retrying a bug (like a
  `KeyError` from a malformed payload) wastes time and delays dead-lettering; retrying
  only truly transient errors keeps recovery fast.
- **Losing the message on dead-letter failure**: if sending to the dead-letter queue
  itself can fail, make sure that failure doesn't silently drop the original message.

## Try It Yourself
Take a simple message-processing loop (even a toy one reading from a Python list acting
as a fake queue) and inject a message that always raises. Add retry-with-backoff and a
dead-letter list, then confirm the loop keeps processing subsequent messages instead of
crashing.

## Further Reading
- AWS documentation on SQS dead-letter queues and redrive policies
- "Designing Data-Intensive Applications" by Martin Kleppmann — chapter on stream
  processing and fault tolerance
- Kafka documentation on consumer error handling and the "poison pill" problem

## Key Takeaways
- Isolate failure per message, not per loop iteration as a whole — one bad message
  should never crash the consumer process.
- Use bounded retries with backoff for transient errors, and dead-letter for the rest.
- Distinguish retryable failures from permanent ones; don't retry something that can
  never succeed.
- Track outcomes (processed/retried/dead-lettered) so failure rates are visible early.
