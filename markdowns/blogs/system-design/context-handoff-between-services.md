---
title: "Context Handoff Between Services"
parent: "System Design"
grand_parent: "Blog"
nav_order: 2
---

# Context Handoff Between Services

## Learning Objectives
- Understand why passing full raw history between services doesn't scale
- Design a compact, summarized context object for handoffs between independent services
- Use a fast store with a TTL to hold handoff state safely

## Why This Matters
Many systems split the handling of a single long-lived entity — a support case, a
conversation, an order — across multiple independent services that each own a phase of
its lifecycle. When work moves from one service to the next, the receiving service needs
enough context to act correctly, but re-sending or re-fetching the entire raw history on
every handoff is expensive, slow, and often unnecessary. The standard solution is to hand
off a compact, purpose-built summary instead of the raw log.

## The Concept
A **context handoff** is a small, structured object that captures *just what the next
service needs to know* about an entity's state so far — not a transcript of everything
that happened. It's built by the sending service (or a shared summarization step),
written to a fast, shared store (like an in-memory cache) keyed by the entity's ID, and
read by the receiving service when it picks up the work.

Two design decisions matter most:
1. **What goes in the summary.** Include decisions already made, key facts extracted,
   and any state the next stage cannot cheaply re-derive. Exclude anything the next
   service can look up itself or doesn't need.
2. **A TTL (time-to-live) on the stored context.** Handoff state is transient — it's
   only useful while the entity is actively moving between services. A TTL bounds how
   long stale context can linger and get accidentally reused, and keeps the store from
   growing unbounded.

This pattern trades a small amount of "staleness risk" (the summary might miss a nuance
from the raw history) for a large reduction in payload size, coupling, and latency.

## Diagram
```mermaid
sequenceDiagram
    participant Triage as Triage Service
    participant Store as Fast Store (TTL cache)
    participant Resolver as Resolution Service

    Triage->>Triage: Build case summary (category, priority, key facts)
    Triage->>Store: SET case:{id}:context (TTL = 30 min)
    Triage->>Resolver: Route case_id
    Resolver->>Store: GET case:{id}:context
    alt context found
        Store-->>Resolver: summary
        Resolver->>Resolver: Resume work with summary
    else expired or missing
        Store-->>Resolver: nil
        Resolver->>Resolver: Fall back to fetching case record directly
    end
```

## Code Example
```python
# context_handoff.py
import json
import time
from dataclasses import dataclass, asdict

import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

CONTEXT_TTL_SECONDS = 30 * 60  # 30 minutes


@dataclass
class CaseContext:
    case_id: str
    category: str
    priority: str
    key_facts: list[str]
    last_updated_by: str
    created_at: float


def write_handoff_context(ctx: CaseContext) -> None:
    """Sending service: store a compact summary, not the full case history."""
    key = f"case:{ctx.case_id}:context"
    r.set(key, json.dumps(asdict(ctx)), ex=CONTEXT_TTL_SECONDS)


def read_handoff_context(case_id: str) -> CaseContext | None:
    """Receiving service: try the fast path first."""
    raw = r.get(f"case:{case_id}:context")
    if raw is None:
        return None
    return CaseContext(**json.loads(raw))


def resolve_case(case_id: str, case_repository) -> str:
    ctx = read_handoff_context(case_id)
    if ctx is not None:
        return f"Resolving '{case_id}' using handoff summary: {ctx.key_facts}"

    # Fallback: context expired or was never written. Rebuild from the
    # system of record instead of failing the request.
    case = case_repository.load(case_id)
    return f"Resolving '{case_id}' from full case record (no handoff context found)"


# Example handoff at the point of transfer
context = CaseContext(
    case_id="case-8841",
    category="billing_dispute",
    priority="high",
    key_facts=["customer disputes a duplicate charge", "refund already issued once"],
    last_updated_by="triage-service",
    created_at=time.time(),
)
write_handoff_context(context)
```

## Common Pitfalls
- **No fallback path**: if the store evicts or expires the context and the receiving
  service has no way to reconstruct state from the system of record, the handoff becomes
  a single point of failure.
- **TTL too short or too long**: too short causes routine handoffs to miss context; too
  long lets stale, possibly-wrong summaries get reused long after they're accurate.
- **Summary drift**: if the summary format changes but old entries in the store use the
  old shape, readers can crash on deserialization — version your context schema.
- **Treating the fast store as durable**: a cache is not a database; never make it the
  only copy of information you can't afford to lose.

## Try It Yourself
Design a `CaseContext`-style object for a food-delivery order that moves from an
"order placed" service to a "dispatch" service. Decide which three or four fields are
essential, and write the TTL you'd choose along with a one-sentence justification.

## Further Reading
- Redis official docs on `EXPIRE`/`TTL` semantics
- "Designing Data-Intensive Applications" by Martin Kleppmann — chapters on caching and
  derived data
- Enterprise Integration Patterns (Hohpe & Woolf) — the Message and Content Enricher
  patterns

## Key Takeaways
- Hand off a compact summary, not the full raw history, between independent services.
- Store the summary in a fast, shared store keyed by entity ID with a TTL.
- Always have a fallback path for when the handoff context is missing or expired.
- Version the summary schema so producers and consumers can evolve independently.
