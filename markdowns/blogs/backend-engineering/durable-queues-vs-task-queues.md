---
title: "Durable Logs vs. Task Queues: Two Different Problems"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 12
---

# Durable Logs vs. Task Queues: Two Different Problems

## Learning Objectives
- Distinguish the "always-on consumer processing a continuous stream" problem from the "run this one job" problem
- Choose between a durable log/stream (Kafka, Redis Streams) and a task queue (Celery, RQ, an async queue) based on the actual access pattern
- Recognize the symptoms of using the wrong one for a given workload

## Why This Matters
"Message queue," "task queue," and "event stream" get used almost interchangeably in casual conversation, but they solve genuinely different problems, and picking the wrong one causes real pain later: either fighting a task queue to make it behave like a replayable stream, or fighting a stream to make it behave like a simple one-off job runner. Understanding the distinction up front — before infrastructure decisions calcify — saves a painful migration later.

## The Concept
A **task queue** models discrete, independent units of work: "resize this image," "send this email," "charge this card." Each task is typically consumed exactly once by exactly one worker, then it's done — there's no notion of multiple independent consumers replaying the same task later, and once processed, the task is normally discarded. Task queues are built around at-least-once (or at-most-once) delivery of individual jobs, often with retry and priority semantics per job.

A **durable log/stream** (Kafka, Redis Streams, or similar) models a continuous, ordered sequence of events that can be read by multiple independent consumers, each tracking its own position, and — crucially — can be **replayed**: a new consumer added six months later can still read events from the beginning (or from any retained offset), not just from the moment it started listening. This fits "always-on" consumers: a service that needs to react to every trip-completed event as part of an ongoing stream, an analytics pipeline that needs the full history, a second team's service that wants to consume the same events independently without coordinating with the first consumer.

The deciding question is usually: **is this one job that should run once and disappear, or is this a fact about something that happened, which other current and future consumers might independently need to see, possibly more than once, possibly starting from history?** Jobs go in a task queue; facts go in a stream.

```mermaid
flowchart TB
    subgraph "Task Queue: one-off jobs"
        T1[send_receipt_email task] --> W1[Worker picks up, runs once, done]
    end

    subgraph "Durable Log: ongoing facts"
        E1[trip_completed event] --> S[(Stream, retained + ordered)]
        S --> C1[Billing service consumer]
        S --> C2[Analytics service consumer]
        S --> C3[Loyalty-points service consumer, added later, replays from start]
    end
```

## Code Example
Consider a ride-sharing app. When a trip completes, sending the rider a one-off receipt email is a task; the fact that the trip completed is an event that billing, fraud-detection, and a loyalty-points service — added at different times — all need to independently consume.

```python
# --- Task queue: fire this one job, it's done when it's done ---
from celery import Celery

celery_app = Celery("rides", broker="redis://localhost:6379/0")


@celery_app.task(bind=True, max_retries=3)
def send_receipt_email(self, trip_id: str, rider_email: str):
    try:
        # ... call the email provider
        print(f"receipt sent to {rider_email} for trip {trip_id}")
    except Exception as exc:
        raise self.retry(exc=exc, countdown=30)


def on_trip_completed_side_task(trip_id: str, rider_email: str) -> None:
    send_receipt_email.delay(trip_id, rider_email)
```

```python
# --- Durable stream: publish the fact once, let independent consumers read it ---
import redis

r = redis.Redis(host="localhost", decode_responses=True)
STREAM_KEY = "trip_events"


def publish_trip_completed(trip_id: str, rider_id: str, fare_cents: int) -> None:
    r.xadd(STREAM_KEY, {
        "type": "trip_completed",
        "trip_id": trip_id,
        "rider_id": rider_id,
        "fare_cents": fare_cents,
    })


def run_consumer(group: str, consumer_name: str, handle_event) -> None:
    """Each service runs this with its own consumer group name, tracking
    its own position independently of every other consumer."""
    try:
        r.xgroup_create(STREAM_KEY, group, id="0", mkstream=True)
    except redis.ResponseError:
        pass  # group already exists

    while True:
        entries = r.xreadgroup(group, consumer_name, {STREAM_KEY: ">"}, count=10, block=5000)
        for _stream, messages in entries or []:
            for msg_id, fields in messages:
                handle_event(fields)
                r.xack(STREAM_KEY, group, msg_id)


def billing_handler(fields: dict) -> None:
    print(f"billing: charge finalized for trip {fields['trip_id']}, {fields['fare_cents']}c")


def loyalty_handler(fields: dict) -> None:
    print(f"loyalty: award points for rider {fields['rider_id']}")

# billing service:  run_consumer("billing", "billing-1", billing_handler)
# loyalty service, added months later, can still start from id="0" and
# replay every historical trip_completed event the stream has retained.
```

## Common Pitfalls
- Using a task queue as a substitute for a stream by fanning one job out to N hardcoded consumers — every new consumer requires editing the producer's code, instead of just subscribing independently to the stream.
- Using a stream for simple one-off jobs, adding operational overhead (consumer group management, offset tracking, retention tuning) that a task queue would have handled with far less code.
- Forgetting that a durable stream needs an explicit retention policy — unbounded retention grows storage forever, while too-short retention breaks the "a new consumer can replay history" property that justified using a stream in the first place.
- Assuming task-queue-style exactly-once semantics on a stream consumer without deduplication logic; most streams guarantee at-least-once delivery, so consumers must be idempotent.
- Treating a task queue's result backend as durable history — most are designed to expire task results quickly, not serve as an event archive.

## Try It Yourself
Sketch out (as a short list, no need to fully implement) which category — task queue or durable stream — fits each of these: "resend a failed webhook delivery," "record every price change for a product for future audit," "generate a PDF invoice on demand," "notify three unrelated services whenever a user closes their account." Justify each choice in one sentence.

## Further Reading
- Apache Kafka documentation, "Introduction" and "Log Compaction" (the canonical durable-log implementation)
- Redis documentation, "Redis Streams"
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter on stream processing

## Key Takeaways
- Task queues suit discrete, one-off jobs consumed once and then discarded.
- Durable logs/streams suit ongoing facts that multiple independent, possibly-future consumers need to read, replay, and process at their own pace.
- The deciding question is whether the data is "a job to run" or "a fact that happened" that others may need to see more than once.
- Stream consumers must be designed for at-least-once delivery and idempotency; task queues generally do not need replay support at all.
