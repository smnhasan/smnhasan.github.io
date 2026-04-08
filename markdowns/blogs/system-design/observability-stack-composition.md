---
title: "Observability Stack Composition"
parent: "System Design"
grand_parent: "Blog"
nav_order: 11
---

# Observability Stack Composition

## Learning Objectives
- Understand the distinct responsibilities of tracing, APM, metrics, and logging
- Recognize where each tool's coverage starts and stops
- Compose a coherent observability stack rather than one tool trying to do everything

## Why This Matters
A hotel booking platform made of several services — search, pricing, inventory,
payment, confirmation — will eventually have an incident where a customer's booking
"just didn't complete," and someone has to figure out why. Answering that well usually
needs several kinds of signal: which service was slow (metrics), where the request
spent its time across services (tracing), what the code was doing at the moment of
failure (logs), and how it fits the service's overall health trend (APM). One tool
trying to answer all of these tends to do all of them poorly. Composing purpose-built
tools, each covering its own layer well, is the more reliable design.

## The Concept
Four pillars are commonly composed, each answering a different question:

- **Distributed tracing** answers "where did the time go, across which services, for
  this one request?" A trace is a tree of spans, each one unit of work, linked by a
  shared trace ID as a request crosses service boundaries. Tools: Jaeger, Zipkin, the
  OpenTelemetry SDK/collector.
- **APM (Application Performance Monitoring)** answers "how is this service performing
  overall, and where are the hot spots inside it?" — language-level instrumentation
  giving per-endpoint latency percentiles, error rates, and code-level profiling, often
  built on the same traces but aggregated and correlated with deploys. Tools: Datadog
  APM, New Relic, Elastic APM.
- **Metrics** answer "what is the aggregate numeric behavior of the system over time?" —
  counters, gauges, histograms like request rate, error rate, queue depth, CPU usage.
  Cheap to store at high cardinality-of-time (many points over long windows) but low
  cardinality-of-label (no unique label per user). Tools: Prometheus, Grafana, StatsD.
- **Centralized logging** answers "what exactly happened, in detail, at this specific
  moment?" — structured log lines carrying arbitrary context (correlation ID, user ID,
  stack trace), searchable after the fact. Tools: ELK/OpenSearch, Loki, or a managed
  log platform.

These overlap in places (a trace span and a log line might reference the same
correlation ID) but optimize for different query patterns: metrics for trends over
time, traces for the shape of one request, logs for fine-grained detail, APM for a
service owner's dashboard. A mature stack wires them together via shared identifiers
(trace ID, correlation ID) so an engineer can go from a metrics dashboard, to a trace
for a slow request, to the exact log line for that failure.

## Diagram
```mermaid
flowchart TB
    subgraph Signals
        M[Metrics: rates, latencies, error %\nover time] 
        T[Tracing: per-request span tree\nacross services]
        L[Logs: detailed structured events\nsearchable after the fact]
        A[APM: per-service performance\ndashboard + code-level detail]
    end

    Incident[Booking failure investigation] --> M
    M -->|"payment service p99 spiked"| T
    T -->|"trace shows 4s in inventory-service"| A
    A -->|"correlate with deploy + hot path"| L
    L -->|"exact error + stack trace found"| RootCause[Root cause identified]
```

## Code Example
```python
# instrumented_booking_service.py — wiring one request through all four pillars
import logging
import time
from opentelemetry import trace
from prometheus_client import Counter, Histogram

tracer = trace.get_tracer("booking-service")
logger = logging.getLogger("booking-service")

BOOKING_REQUESTS = Counter(
    "booking_requests_total", "Total booking attempts", ["outcome"]
)
BOOKING_LATENCY = Histogram(
    "booking_request_duration_seconds", "Booking request latency"
)


def create_booking(request, inventory_client, payment_client):
    # Tracing: this span nests under the request's parent span automatically,
    # and children spans (inventory call, payment call) attach beneath it.
    with tracer.start_as_current_span("create_booking") as span:
        span.set_attribute("hotel_id", request.hotel_id)
        start = time.monotonic()

        try:
            with tracer.start_as_current_span("check_inventory"):
                inventory_client.reserve_room(request.hotel_id, request.room_type)

            with tracer.start_as_current_span("charge_payment"):
                payment_client.charge(request.payment_token, request.amount)

            BOOKING_REQUESTS.labels(outcome="success").inc()
            logger.info(
                "booking_created",
                extra={"hotel_id": request.hotel_id, "trace_id": span.get_span_context().trace_id},
            )
            return {"status": "confirmed"}

        except Exception:
            BOOKING_REQUESTS.labels(outcome="failure").inc()
            span.record_exception(Exception("booking_failed"))
            logger.exception("booking_failed", extra={"hotel_id": request.hotel_id})
            raise
        finally:
            BOOKING_LATENCY.observe(time.monotonic() - start)
```

## Common Pitfalls
- **Expecting one tool to replace all four**: a logging platform alone can't show you a
  latency trend at a glance; a metrics system alone can't show you a specific failed
  request's detail. Each pillar has a job the others don't do well.
- **No shared identifier across pillars**: without a common trace or correlation ID
  linking logs and spans, engineers can't jump between them during an investigation —
  each tool becomes an island.
- **High-cardinality labels in metrics**: putting a user ID as a metric label can blow
  up storage and query cost; that detail belongs in logs or trace attributes instead.
- **Under-instrumenting internal calls**: tracing only the top-level request without
  child spans hides where time is actually spent — the whole point of tracing.

## Try It Yourself
Pick one endpoint you control and, for a single request, add: one counter metric
(request outcome), one histogram metric (latency), a trace span with a child span, and
a structured log line tagged with the trace ID. Confirm you can navigate metric to
trace to log for that request.

## Further Reading
- OpenTelemetry official documentation — the current standard for traces, metrics, and
  logs instrumentation
- Google SRE Book, chapter on "Monitoring Distributed Systems"
- "Distributed Tracing in Practice" by Austin Parker et al. (O'Reilly)

## Key Takeaways
- Tracing, APM, metrics, and logging each answer a different question and are optimized
  for different query patterns.
- Compose purpose-built tools rather than expecting one tool to cover all four well.
- Shared identifiers (trace ID, correlation ID) are what let engineers move between
  pillars during an investigation.
- Instrument internal calls with child spans, not just the top-level request boundary.
