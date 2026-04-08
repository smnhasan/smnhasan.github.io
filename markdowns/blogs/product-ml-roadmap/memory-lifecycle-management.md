---
title: "Managing the Lifecycle of an Agent's Long-Term Memory"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 13
---

# Managing the Lifecycle of an Agent's Long-Term Memory

## Learning Objectives
- Understand retention windows, pruning, and consolidation as distinct stages of memory lifecycle management
- Learn why unbounded memory growth degrades both agent quality and cost
- Implement a simple memory store with expiry, relevance-based pruning, and periodic consolidation

## Why This Matters
A personal-finance assistant remembers that a user prefers low-risk investments, mentioned a wedding coming up next year, and once complained about a confusing fee. If it remembers everything forever verbatim, three problems emerge: the context fed to the model at each turn grows unbounded (cost and latency), older memories become stale or contradicted by newer ones (the wedding happened last year, but the agent still asks about "upcoming" plans), and irrelevant details crowd out what actually matters for the current conversation. Memory needs an explicit lifecycle, the same way a database needs a retention and archival policy — never designing one is a decision by default, and it's usually the wrong one.

## The Concept
A memory lifecycle typically has four stages:

1. **Capture**: deciding what's worth remembering at all (not every message; usually facts, preferences, and significant events extracted from conversation).
2. **Retention window**: how long a memory stays "active" and directly retrievable before it's a pruning candidate — often tiered by type (a stated preference might be long-lived; a one-off situational detail might expire in weeks).
3. **Pruning/forgetting**: removing or archiving memories that have expired, been contradicted by newer information, or fallen below a relevance/usage threshold. Forgetting is not a bug — it's what keeps the active memory set useful and keeps retrieval precise.
4. **Consolidation**: periodically summarizing many small, old memories into fewer, higher-level ones (e.g., collapsing twelve individual "asked about mortgage rates" events into one "generally interested in home-buying" preference), preserving the gist while shrinking storage and retrieval cost.

## Diagram
```mermaid
flowchart LR
    A[New Conversation Turn] --> B[Capture: Extract Candidate Facts]
    B --> C[Active Memory Store]
    C --> D{Retention Window Expired\nor Contradicted?}
    D -->|Yes| E[Prune / Archive]
    D -->|No| F[Stays Active]
    C --> G[Periodic Consolidation Job]
    G --> H[Summarized Long-Term Memories]
    H --> C
```

## Code Example
```python
from dataclasses import dataclass, field
from datetime import datetime, timedelta

@dataclass
class Memory:
    memory_id: str
    content: str
    memory_type: str       # "preference" | "situational" | "event"
    created_at: datetime
    last_used_at: datetime
    use_count: int = 0
    superseded_by: str | None = None

RETENTION_DAYS = {"preference": 365, "situational": 30, "event": 90}

def is_expired(memory: Memory, now: datetime) -> bool:
    window = RETENTION_DAYS.get(memory.memory_type, 30)
    return (now - memory.last_used_at).days > window

def prune_memories(memories: list[Memory], now: datetime) -> list[Memory]:
    active = []
    for m in memories:
        if m.superseded_by is not None:
            continue  # contradicted/replaced -> pruned regardless of age
        if is_expired(m, now):
            continue
        active.append(m)
    return active

def mark_superseded(memories: list[Memory], old_id: str, new_id: str) -> None:
    for m in memories:
        if m.memory_id == old_id:
            m.superseded_by = new_id

def consolidate(memories: list[Memory], memory_type: str, summary: str, now: datetime) -> Memory:
    """Collapse several old memories of one type into a single summarized memory."""
    to_collapse = [m for m in memories if m.memory_type == memory_type]
    for m in to_collapse:
        m.superseded_by = "consolidated"
    return Memory(
        memory_id=f"consolidated_{memory_type}_{now.date()}",
        content=summary,
        memory_type=memory_type,
        created_at=now,
        last_used_at=now,
        use_count=sum(m.use_count for m in to_collapse),
    )

now = datetime(2026, 8, 25)
memories = [
    Memory("m1", "Prefers low-risk investments", "preference", now - timedelta(days=200), now - timedelta(days=10)),
    Memory("m2", "Mentioned a wedding next year", "situational", now - timedelta(days=400), now - timedelta(days=400)),
    Memory("m3", "Asked about mortgage rates", "event", now - timedelta(days=40), now - timedelta(days=40)),
    Memory("m4", "Asked about mortgage rates again", "event", now - timedelta(days=20), now - timedelta(days=20)),
]

active = prune_memories(memories, now)
print("Active after pruning:", [m.memory_id for m in active])  # m2 (400-day-old situational) expires

consolidated = consolidate(active, "event", "Recurring interest in home-buying / mortgage topics", now)
active_after_consolidation = prune_memories(memories, now) + [consolidated]
print("Active after consolidation:", [m.memory_id for m in active_after_consolidation])
```

## Common Pitfalls
- Using one retention window for all memory types, letting stale situational details ("upcoming wedding") persist as long as durable preferences.
- Never marking memories as superseded when new information contradicts them, causing the agent to reference outdated facts alongside correct ones.
- Consolidating too aggressively, losing specific details a user might later need corrected or referenced precisely (e.g., collapsing "prefers low-risk investments" and "asked about crypto once" into one vague blob).
- Running consolidation reactively only when context windows overflow, rather than on a predictable schedule, causing inconsistent memory quality over time.

## Try It Yourself
Add a `relevance_score` field to `Memory` that decays over time (similar to the popularity time-decay tutorial) and use it, combined with `use_count`, to decide pruning order for `situational` memories that haven't formally expired yet but are rarely retrieved.

## Further Reading
- Park et al., "Generative Agents: Interactive Simulacra of Human Behavior" (2023) — memory stream, retrieval, and reflection/consolidation design
- Anthropic and OpenAI documentation on memory features in assistant products (design patterns for retention and summarization)
- "The Seven Sins of Memory" by Daniel Schacter — useful conceptual framing for forgetting as a feature, not a defect, applied metaphorically to system design

## Key Takeaways
- Memory lifecycle has four stages: capture, retention, pruning, and consolidation — skipping any of them causes predictable failure modes.
- Different memory types warrant different retention windows; one-size-fits-all retention is a common early mistake.
- Explicitly marking memories as superseded prevents contradictory information from lingering.
- Periodic, scheduled consolidation keeps active memory both compact and useful, rather than reactive cleanup under pressure.
