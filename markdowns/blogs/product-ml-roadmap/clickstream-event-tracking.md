---
title: "Designing a Generic Clickstream Event-Tracking Pipeline"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 16
---

# Designing a Generic Clickstream Event-Tracking Pipeline

## Learning Objectives
- Learn the core event schema patterns that work across different front-end stacks
- Understand client-side batching strategies to reduce network overhead
- Design tracking with privacy considerations built in from the start, not bolted on later

## Why This Matters
A music-streaming app has a web player, an iOS app, and an Android app, built by three different teams using three different frameworks. Product analytics needs a consistent view of page views, clicks, and scroll depth across all three to understand user behavior. If each platform invents its own event names and payload shapes, every analysis starts with weeks of data-cleaning to reconcile "song_play" vs "track_started" vs "playbackBegin" before any actual insight work can happen. A generic, stack-agnostic event schema and a shared batching/privacy contract solves this at the source instead of downstream.

## The Concept
A robust clickstream pipeline separates concerns into:

1. **A stable, generic event envelope**: every event, regardless of platform, carries the same top-level fields (`event_name`, `timestamp`, `session_id`, `anonymous_id`, `properties`), with platform-specific detail nested inside `properties` rather than invented as new top-level fields.
2. **Client-side batching**: events are queued locally and flushed periodically (time-based) or when the queue reaches a size threshold, rather than firing one network request per click — this reduces battery/network overhead on mobile and avoids overwhelming the ingestion endpoint under high-traffic pages.
3. **Privacy-by-design**: using a rotating or user-controlled anonymous identifier rather than raw device fingerprints by default, respecting consent state (many jurisdictions require opt-in before any tracking beyond strictly necessary functionality), and never putting personally identifiable information directly into free-form event properties without a documented reason and retention policy.

## Diagram
```mermaid
flowchart LR
    A[User Interaction:\nclick, scroll, page view] --> B[Client SDK: Enqueue Event]
    B --> C{Batch Threshold\nreached OR flush timer fires?}
    C -->|No| B
    C -->|Yes| D[Send Batch to Ingestion Endpoint]
    D --> E[Server-side Validation + Consent Check]
    E --> F[Event Warehouse]
```

## Code Example
```python
import time
import uuid
from dataclasses import dataclass, field

@dataclass
class Event:
    event_name: str
    timestamp: float
    session_id: str
    anonymous_id: str
    properties: dict

class ClickstreamTracker:
    """A minimal, stack-agnostic client-side tracker. The same shape can be
    reimplemented in JS, Swift, or Kotlin — only the transport layer differs."""

    def __init__(self, flush_interval_sec: float = 5.0, max_batch_size: int = 20, consent_given: bool = False):
        self.session_id = str(uuid.uuid4())
        self.anonymous_id = str(uuid.uuid4())  # rotated per install/session per privacy policy
        self.queue: list[Event] = []
        self.flush_interval_sec = flush_interval_sec
        self.max_batch_size = max_batch_size
        self.consent_given = consent_given
        self._last_flush = time.time()

    def track(self, event_name: str, properties: dict | None = None) -> None:
        if not self.consent_given:
            return  # respect consent state before even queuing, not just before sending
        event = Event(
            event_name=event_name,
            timestamp=time.time(),
            session_id=self.session_id,
            anonymous_id=self.anonymous_id,
            properties=properties or {},
        )
        self.queue.append(event)
        if len(self.queue) >= self.max_batch_size:
            self.flush()

    def maybe_flush_on_timer(self) -> None:
        if time.time() - self._last_flush >= self.flush_interval_sec and self.queue:
            self.flush()

    def flush(self) -> None:
        if not self.queue:
            return
        batch = self.queue
        self.queue = []
        self._last_flush = time.time()
        self._send(batch)

    def _send(self, batch: list[Event]) -> None:
        # In production: POST to an ingestion endpoint, with retry/backoff on failure.
        print(f"Flushing batch of {len(batch)} events for session {self.session_id[:8]}...")
        for e in batch:
            print(f"  {e.event_name} @ {e.timestamp:.0f} props={e.properties}")

tracker = ClickstreamTracker(flush_interval_sec=2.0, max_batch_size=3, consent_given=True)
tracker.track("page_view", {"page": "/playlists/discover-weekly"})
tracker.track("track_play", {"track_id": "t_9821", "source": "discover_weekly"})
tracker.track("scroll_depth", {"page": "/playlists/discover-weekly", "percent": 75})
# max_batch_size=3 triggers an automatic flush here
tracker.track("track_skip", {"track_id": "t_9821", "seconds_played": 8})
tracker.maybe_flush_on_timer()  # would flush once flush_interval_sec has elapsed
```

## Common Pitfalls
- Inventing a new event name per platform for the same conceptual action, fragmenting analysis and requiring constant reconciliation mapping tables.
- Sending one HTTP request per event on mobile, draining battery and generating excessive backend load under traffic spikes.
- Tracking before checking consent state, then only filtering data at analysis time — this is a compliance risk, not just a data-quality one, in jurisdictions requiring opt-in consent.
- Putting raw PII (email, full name) directly into `properties` without a documented retention and access policy, making later compliance requests (deletion, export) far harder to fulfill.

## Try It Yourself
Add a `retry_with_backoff` wrapper around `_send` that simulates a failed network call, re-queues the batch instead of dropping it, and retries with exponential backoff, capped at 3 attempts before giving up and logging the drop.

## Further Reading
- The W3C's "Beacon" API specification (a browser-native pattern for reliable event flushing on page unload)
- Segment's "Tracking Plan" documentation (widely referenced schema and naming convention guidance)
- GDPR and CCPA official guidance on consent requirements for behavioral tracking

## Key Takeaways
- Use one stable, generic event envelope across all platforms; keep platform-specific detail nested in properties, not as new top-level fields.
- Batch client-side by both size and time thresholds to reduce network and battery overhead.
- Check consent before queuing events, not just before sending them.
- Avoid raw PII in free-form event properties; document retention policy for whatever you do collect.
