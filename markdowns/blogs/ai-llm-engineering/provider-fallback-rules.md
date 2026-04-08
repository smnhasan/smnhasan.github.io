---
title: "Encoding Provider Fallback Rules as Data, Not Conditionals"
parent: "AI & LLM Engineering"
grand_parent: "Blog"
nav_order: 2
---

# Encoding Provider Fallback Rules as Data, Not Conditionals

## Learning Objectives
- Recognize why scattered `if/else` fallback logic becomes unmaintainable.
- Learn to express compatibility and fallback rules as declarative data structures.
- Practice writing a small rules engine that consults that data at request time.

## Why This Matters
In a system with multiple LLM providers, some models are incompatible with certain fallback targets — maybe a fine-tuned model has no equivalent elsewhere, or a provider's content policy makes it unsafe to reroute a medical-advice model to a general-purpose one. As these exceptions accumulate, teams often bolt on another `if model == "x" and target != "y": skip`. Within a few months this logic is unreadable and untestable. Treating the rules as data fixes that.

## The Concept
Instead of writing conditionals in the routing function itself, define the fallback policy as a lookup structure — sets, frozensets, or a small table — that the routing function reads. For example: a mapping from model name to a `frozenset` of providers it must never fall back to, plus a default fallback order. The routing function becomes a few lines of generic lookup code, and every future policy change is a data edit, not a code change. This also makes the rules independently testable, auditable by non-engineers, and easy to load from a config file or feature-flag system instead of a code deploy.

## Diagram
```mermaid
flowchart TD
    A[Incoming request: model + task] --> B[Load fallback rules table]
    B --> C{Primary provider available?}
    C -->|Yes| D[Call primary provider]
    C -->|No| E[Look up forbidden fallback set for this model]
    E --> F{Is next candidate in forbidden set?}
    F -->|Yes| G[Skip candidate, try next]
    F -->|No| H[Call fallback provider]
    G --> F
```

## Code Example
```python
from dataclasses import dataclass, field

# The policy lives as data: no branching logic mixed in.
NEVER_FALLBACK_TO: dict[str, frozenset[str]] = {
    # A fine-tuned support-triage model has no equivalent on provider "delta";
    # routing there would silently degrade answer quality.
    "support-triage-ft-v3": frozenset({"delta"}),
    # A model cleared for medical-adjacent phrasing must not fall back to a
    # provider whose safety review hasn't covered that use case yet.
    "clinical-summary-v1": frozenset({"beta", "delta"}),
}

DEFAULT_FALLBACK_ORDER: list[str] = ["alpha", "beta", "gamma", "delta"]


@dataclass
class RoutingDecision:
    model: str
    chosen_provider: str
    skipped: list[str] = field(default_factory=list)


def choose_provider(
    model: str,
    primary_provider: str,
    is_available: dict[str, bool],
) -> RoutingDecision:
    """Pick a provider for `model`, respecting the never-fallback rules."""
    if is_available.get(primary_provider, False):
        return RoutingDecision(model, primary_provider)

    forbidden = NEVER_FALLBACK_TO.get(model, frozenset())
    skipped = []

    for candidate in DEFAULT_FALLBACK_ORDER:
        if candidate == primary_provider:
            continue
        if candidate in forbidden:
            skipped.append(candidate)
            continue
        if is_available.get(candidate, False):
            return RoutingDecision(model, candidate, skipped)
        skipped.append(candidate)

    raise RuntimeError(f"No eligible provider found for model={model!r}")


# Example usage
decision = choose_provider(
    model="clinical-summary-v1",
    primary_provider="alpha",
    is_available={"alpha": False, "beta": True, "gamma": True, "delta": True},
)
print(decision)
# RoutingDecision(model='clinical-summary-v1', chosen_provider='gamma',
#                  skipped=['beta'])   # beta was forbidden, so gamma was used
```

## Common Pitfalls
- Hardcoding the rules inline in the routing function "just this once" — it always grows back into spaghetti.
- Using mutable lists where a `frozenset` would prevent accidental in-place edits shared across requests.
- Forgetting to unit-test the *absence* of a fallback (i.e., asserting a forbidden provider is never chosen), not just the happy path.
- Letting the rules table silently go stale when a model is deprecated — pair it with a periodic audit or a linter that flags unknown model names.

## Try It Yourself
Add a new rule stating that a hypothetical `"realtime-voice-v2"` model must never fall back to `"gamma"` because that provider doesn't support the required audio format, then write a test that asserts `choose_provider` never returns `"gamma"` for that model even when it is the only available candidate.

## Further Reading
- Martin Fowler, "Replace Conditional with Polymorphism" and "Data-Driven Design" discussions on martinfowler.com
- Cloud provider architecture guides on multi-region/multi-provider failover (e.g. AWS Well-Architected Framework, reliability pillar)

## Key Takeaways
- Fallback and compatibility rules should live as data structures, not conditional branches.
- A generic routing function that reads the data stays simple even as rules grow.
- Frozensets communicate "this is a fixed policy, not a mutable list" and prevent accidental mutation.
- Data-driven rules are easier to test, audit, and update without a full deploy.
