---
title: "Phased Vendor Migration: Avoiding the Big-Bang Cutover"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 18
---

# Phased Vendor Migration: Avoiding the Big-Bang Cutover

## Learning Objectives
- Learn how to stage a risky infrastructure or vendor migration in incremental phases
- Understand why testing must be built into each phase rather than saved for the end
- Design a feature-flag-driven rollout plan with a rollback path at every stage

## Why This Matters
A grocery delivery app relies on a cloud AI provider for its search-query understanding (parsing "gluten free snacks under $5" into structured filters). The team decides to switch providers for cost and latency reasons. Someone proposes: build the new integration, test it in staging, then cut every production call site over on the same release. This is a big-bang cutover, and it concentrates all migration risk into one deploy — if the new provider behaves subtly differently under real production traffic patterns (which staging traffic never fully replicates), every user hits the problem simultaneously, and rollback under pressure is far riskier than a rollback that was planned as part of the process from day one.

## The Concept
A phased migration deliberately trades a longer timeline for sharply reduced blast radius. The typical structure:

1. **Shadow phase**: send production traffic to both old and new providers, but only serve the old provider's response to users. Compare outputs offline to catch discrepancies with zero user-facing risk.
2. **Core-path canary**: cut over the single highest-value, best-understood call site first (not the most complex one), behind a feature flag, to a small percentage of real traffic. Monitor error rates, latency, and business metrics (e.g., search-to-purchase conversion) before expanding.
3. **Progressive rollout**: increase the traffic percentage on the core path, then extend to remaining call sites one at a time, each starting again at a small percentage — a call site succeeding doesn't guarantee the next one will, since different call sites can stress the new vendor differently (different query shapes, different volume).
4. **Full cutover and old-vendor decommission**: only after every call site has run at 100% on the new vendor for a sufficient bake-in period, keeping the old vendor integration (and the ability to flip back) intact until confidence is high — then, and only then, remove the legacy code path.

The core principle: every phase has its own success criteria checked *before* advancing, and every phase preserves an immediate rollback path. Testing isn't a gate before phase 1 — it's baked into the transition between every phase.

## Diagram
```mermaid
flowchart TD
    A[Phase 0: Shadow Mode\nboth vendors run, only old vendor served] --> B{Outputs match\nwithin tolerance?}
    B -->|No| A
    B -->|Yes| C[Phase 1: Canary Core Path\n5% traffic, feature flag]
    C --> D{Error rate / latency /\nconversion within bounds?}
    D -->|No| R1[Rollback: flag off]
    D -->|Yes| E[Phase 2: Ramp Core Path\nto 100%]
    E --> F[Phase 3: Migrate Remaining\nCall Sites, one at a time]
    F --> G{All call sites stable\nat 100% for bake-in period?}
    G -->|No| R2[Rollback affected call site]
    G -->|Yes| H[Phase 4: Decommission Old Vendor]
```

## Code Example
```python
from dataclasses import dataclass
from enum import Enum

class RolloutStage(Enum):
    SHADOW = "shadow"
    CANARY = "canary"
    RAMPING = "ramping"
    FULL = "full"

@dataclass
class MigrationFlag:
    call_site: str
    stage: RolloutStage
    traffic_percent: int   # percent of requests routed to the new vendor

def route_query_understanding(call_site: str, request_id: str, flags: dict[str, MigrationFlag]):
    flag = flags.get(call_site)
    if flag is None or flag.stage == RolloutStage.SHADOW:
        # Shadow mode: call both, but only return/serve the old vendor's result
        old_result = call_old_vendor(request_id)
        new_result = call_new_vendor(request_id)
        log_shadow_comparison(call_site, request_id, old_result, new_result)
        return old_result

    # Deterministic bucketing so the same request_id always routes consistently
    bucket = hash(request_id) % 100
    if bucket < flag.traffic_percent:
        try:
            return call_new_vendor(request_id)
        except VendorError:
            log_fallback(call_site, request_id)
            return call_old_vendor(request_id)  # automatic fallback on error
    return call_old_vendor(request_id)

class VendorError(Exception):
    pass

def call_old_vendor(request_id: str) -> dict:
    return {"vendor": "old", "parsed_filters": {"category": "snacks", "diet": "gluten_free", "max_price": 5}}

def call_new_vendor(request_id: str) -> dict:
    return {"vendor": "new", "parsed_filters": {"category": "snacks", "diet": "gluten_free", "max_price": 5}}

def log_shadow_comparison(call_site: str, request_id: str, old: dict, new: dict) -> None:
    match = old["parsed_filters"] == new["parsed_filters"]
    print(f"[shadow:{call_site}] request={request_id} match={match}")

def log_fallback(call_site: str, request_id: str) -> None:
    print(f"[fallback:{call_site}] new vendor failed for request={request_id}, served old vendor")

flags = {
    "search_query_parsing": MigrationFlag("search_query_parsing", RolloutStage.CANARY, traffic_percent=5),
    "recipe_recommendation_parsing": MigrationFlag("recipe_recommendation_parsing", RolloutStage.SHADOW, traffic_percent=0),
}

for req_id in ["req_1", "req_2", "req_3"]:
    result = route_query_understanding("search_query_parsing", req_id, flags)
    print(f"search_query_parsing -> {result['vendor']} vendor served for {req_id}")

route_query_understanding("recipe_recommendation_parsing", "req_9", flags)
```

## Common Pitfalls
- Skipping the shadow phase to save time, then discovering output-format discrepancies only after users are already affected.
- Starting the canary on the most complex or highest-traffic call site "to get it out of the way," maximizing risk exactly when the team has the least production confidence in the new vendor.
- Not building automatic fallback to the old vendor on error during the ramp phases, turning transient new-vendor issues into full outages instead of graceful degradation.
- Decommissioning the old vendor's integration code immediately after reaching 100% traffic, removing the rollback path before confidence has actually been earned through a bake-in period.

## Try It Yourself
Add a `bake_in_days` field to `MigrationFlag` and a check that a call site cannot advance from `CANARY` to `RAMPING` until it has been stable at its current traffic percentage for at least that many days — track a `stage_entered_at` timestamp and enforce the check before allowing a stage transition.

## Further Reading
- Fowler, Martin, "Feature Toggles (Feature Flags)" on martinfowler.com — canonical reference on flag-driven rollout patterns
- Google SRE Workbook, chapter on canarying releases
- "Release It!" by Michael Nygard — stability patterns including circuit breakers and fallback design relevant to vendor migrations

## Key Takeaways
- Phased migration trades timeline length for dramatically reduced blast radius compared to a big-bang cutover.
- Shadow mode validates correctness with zero user-facing risk before any real traffic shifts.
- Start canaries on the best-understood call site, not the most convenient or most complex one.
- Preserve automatic fallback and rollback paths through every phase, and only decommission the old vendor after a genuine bake-in period at full traffic.
