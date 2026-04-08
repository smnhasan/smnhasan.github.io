---
title: "Correlation IDs and Context Propagation"
parent: "System Design"
grand_parent: "Blog"
nav_order: 10
---

# Correlation IDs and Context Propagation

## Learning Objectives
- Understand why request IDs threaded through function parameters don't scale
- Use context variables to propagate a correlation ID through async call chains
- Correlate logs and traces end-to-end across services without polluting signatures

## Why This Matters
In a ride-hailing dispatch system, a single trip request might touch a dozen functions
and cross two or three services before a driver is matched: validate the request, check
rider eligibility, query nearby drivers, score candidates, confirm the match, notify both
parties. When something goes wrong three layers deep, pulling every log line and trace
span related to *that one trip request* — across every function and service — is the
difference between a five-minute investigation and an hour of guessing. That's what a
correlation ID, consistently propagated, buys you.

## The Concept
A **correlation ID** (also called a request ID or trace ID) is a unique identifier
generated once at the entry point of a request and attached to every log line, metric,
and outbound call made while handling it. The naive way to propagate it is to add an
`id` parameter to every function signature along the call path — but this pollutes
every function with plumbing that has nothing to do with its actual job, and it's easy
to forget on a new code path.

The cleaner approach uses **context variables** — a mechanism (Python's `contextvars`,
similar constructs elsewhere) that stores a value scoped to the current logical
"thread of execution," readable from anywhere in that call chain without being passed
explicitly. Set it once, near the top (usually in request-handling middleware), and any
code deeper in the call stack — including entirely different modules — can read it
without needing it as a parameter. Async-aware context variable implementations follow
the value correctly across `await` boundaries, unlike a naive thread-local.

Crucially, the same ID must also be **forwarded on outbound calls** (as an HTTP header,
a message attribute) so the next service in the chain can pick it up and continue the
same correlation — this is what makes tracing end-to-end across service boundaries
possible, not just within one process.

## Diagram
```mermaid
sequenceDiagram
    participant Client
    participant API as Trip Request API
    participant Match as Driver Matching Service
    participant Logs as Centralized Logging

    Client->>API: POST /trips (no request ID yet)
    API->>API: correlation_id = generate(); set in context
    API->>Logs: log "trip validated" (correlation_id auto-attached)
    API->>Match: call match_driver() [header: X-Correlation-ID]
    Match->>Match: set correlation_id from incoming header
    Match->>Logs: log "driver matched" (same correlation_id)
    API-->>Client: 201 Created
```

## Code Example
```python
# correlation.py
import contextvars
import logging
import uuid

_correlation_id: contextvars.ContextVar[str] = contextvars.ContextVar(
    "correlation_id", default="unset"
)


def set_correlation_id(value: str | None = None) -> str:
    cid = value or str(uuid.uuid4())
    _correlation_id.set(cid)
    return cid


def get_correlation_id() -> str:
    return _correlation_id.get()


class CorrelationIdLogFilter(logging.Filter):
    """Attaches the current correlation ID to every log record automatically —
    no need to pass it into each logger.info() call."""

    def filter(self, record: logging.LogRecord) -> bool:
        record.correlation_id = get_correlation_id()
        return True
```

```python
# trip_api.py
import logging
import httpx
from correlation import set_correlation_id, get_correlation_id

logger = logging.getLogger("trip_api")


async def handle_trip_request(request, http_client: httpx.AsyncClient) -> dict:
    incoming_id = request.headers.get("X-Correlation-ID")
    set_correlation_id(incoming_id)  # reuse if present, else a new one is generated

    logger.info("trip_request_received")  # correlation_id attached via the log filter

    await validate_rider(request.rider_id)

    # Forward the same ID to the next service — this is what stitches the
    # trace together across a service boundary.
    response = await http_client.post(
        "https://matching.internal/match",
        json={"trip_id": request.trip_id},
        headers={"X-Correlation-ID": get_correlation_id()},
    )
    return response.json()


async def validate_rider(rider_id: str) -> None:
    # No correlation_id parameter needed here at all — it's still logged
    # correctly by any logger.info() call made inside this function.
    logger.info("validating_rider", extra={"rider_id": rider_id})
```

## Common Pitfalls
- **Passing the ID as an explicit parameter everywhere**: works, but pollutes every
  function signature along the path and is easy to miss on new code paths — context
  variables solve exactly this.
- **Using thread-locals in async code**: a plain thread-local does not follow execution
  across `await` boundaries reliably when multiple coroutines share a thread; use an
  async-aware context mechanism instead.
- **Forgetting to forward the ID on outbound calls**: without propagating it in request
  headers or message metadata, correlation breaks at every service boundary, and you
  can trace within a service but not across the whole request.
- **Not resetting context between requests in a worker pool**: a context variable set on
  one request can leak into the next if not scoped and reset correctly by the framework.

## Try It Yourself
Add a `contextvars`-based correlation ID to a small async script with two or three
functions that call each other and log messages. Confirm the same ID appears in every
log line for one "request" and a different one for a concurrent second "request" running
at the same time.

## Further Reading
- Python official docs: the `contextvars` module
- OpenTelemetry documentation on distributed tracing and context propagation
  (W3C Trace Context standard)
- Google's Dapper paper ("Dapper, a Large-Scale Distributed Systems Tracing
  Infrastructure") — the origin of modern trace/span propagation design

## Key Takeaways
- A correlation ID lets you stitch together every log and trace related to one request.
- Context variables propagate the ID implicitly through a call chain, avoiding parameter
  pollution.
- Async-aware context mechanisms are required for this to work correctly in async code.
- The ID must be forwarded on outbound calls to correlate across service boundaries, not
  just within one process.
