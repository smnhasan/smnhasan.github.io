---
title: "Evolving a Search API Schema Without Breaking Callers"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 7
---

# Evolving a Search API Schema Without Breaking Callers

## Learning Objectives
- Learn additive-only schema evolution for a public search/query API
- Understand versioning strategies and deprecation windows
- Practice designing a request schema change that stays backward-compatible

## Why This Matters
An online bookstore exposes a public search API (`POST /v1/search`) used by its own web app, its mobile app, and third-party affiliate partners. Six months in, product wants to add sorting by "estimated delivery date" and needs to change how the `filters` field is structured to support it. Every caller of that endpoint — including partners the team has never talked to directly — is depending on the current shape of the request and response. A careless field rename or type change breaks integrations silently, often surfacing as a spike in partner support tickets days after deploy, long after the responsible engineer has moved on to other work.

## The Concept
Schema evolution for a public API rests on a small number of durable rules:

1. **Additive-only changes are free.** Adding a new optional request field, or a new optional response field, never breaks an existing caller that ignores unknown fields (which well-behaved JSON clients should).
2. **Never repurpose a field.** Changing what an existing field *means* (even without changing its type) is as breaking as removing it, because old callers keep sending the old semantics.
3. **Type-widening is usually safe; type-narrowing is not.** Turning an `int` into a `string` is breaking; accepting either is usually the safer additive move (or introduce a new field instead).
4. **Version the contract, not the endpoint URL exclusively.** A path version (`/v1/`, `/v2/`) is simplest for callers to reason about, but requires you to maintain parallel implementations during the deprecation window; a request-header version (`API-Version: 2026-08-25`) is more flexible for gradual per-field evolution but harder for partners to discover.
5. **Deprecate with a runway, not a cutoff.** Announce, emit deprecation warnings (response headers, changelog), give a concrete sunset date, and monitor real traffic on the deprecated shape before removing it — not before it hits zero.

## Diagram
```mermaid
flowchart TD
    A[v1 Schema: filters is a flat map] --> B{New requirement:\nsort by delivery date}
    B --> C[Add optional field: sort_by]
    C --> D[Add optional nested filters.delivery]
    D --> E[Both old and new callers work against v1]
    E --> F{Breaking change needed later?\ne.g. filters must become typed list}
    F -->|Yes| G[Introduce v2 endpoint\nRun v1 + v2 in parallel]
    G --> H[Deprecation window + warnings]
    H --> I[Sunset v1 after usage drops to ~0]
```

## Code Example
```python
from dataclasses import dataclass, field
from typing import Optional

# --- v1 request schema (already in production, used by partners) ---
@dataclass
class SearchRequestV1:
    query: str
    filters: dict[str, str] = field(default_factory=dict)   # e.g. {"genre": "fiction"}
    page: int = 1

# --- Additive evolution: new optional fields, old callers unaffected ---
@dataclass
class SearchRequestV1Extended:
    query: str
    filters: dict[str, str] = field(default_factory=dict)
    page: int = 1
    sort_by: Optional[str] = None            # NEW, optional -> safe
    delivery_filter: Optional[dict] = None   # NEW, optional -> safe

def handle_search(req: SearchRequestV1Extended) -> dict:
    results = {"query": req.query, "page": req.page, "items": []}
    if req.sort_by == "estimated_delivery":
        results["sort_applied"] = "estimated_delivery"
    else:
        results["sort_applied"] = "relevance"  # unchanged default behavior
    return results

# Old caller payload (no new fields) still parses and behaves identically:
old_caller_payload = {"query": "science fiction", "filters": {"genre": "sci-fi"}, "page": 2}
req_from_old_caller = SearchRequestV1Extended(**old_caller_payload)
print(handle_search(req_from_old_caller))

# New caller opts into the new capability without affecting anyone else:
new_caller_payload = {
    "query": "science fiction", "filters": {"genre": "sci-fi"},
    "page": 1, "sort_by": "estimated_delivery",
}
req_from_new_caller = SearchRequestV1Extended(**new_caller_payload)
print(handle_search(req_from_new_caller))
```

A genuinely breaking change — say, `filters` must become a typed list of `{field, op, value}` objects to support range operators — cannot be additive. That calls for a new versioned endpoint:

```python
def handle_search_v2(query: str, filters: list[dict], page: int = 1) -> dict:
    # filters: [{"field": "price", "op": "lte", "value": 20}, ...]
    ...
```
Run `v1` (translating internally to the new filter representation) and `v2` side by side, add a `Deprecation` and `Sunset` HTTP header to `v1` responses, and track per-partner traffic before removing it.

## Common Pitfalls
- Adding a required new field, which breaks every existing caller immediately — new fields must default to optional.
- Silently changing a field's units (e.g., `price` from dollars to cents) without renaming it — impossible for callers to detect.
- Removing a deprecated field on a fixed calendar date rather than based on observed usage dropping to near zero.
- Not versioning error response shapes — callers often parse error bodies too, and those need the same discipline.

## Try It Yourself
Design an additive way to let callers request results in a specific currency (currently the API always returns USD) without breaking existing callers who never pass a currency parameter. Write the extended request dataclass and the default-preserving handler logic.

## Further Reading
- Stripe's API versioning documentation (widely cited as an industry reference for header-based versioning with dated versions)
- "Design and Build Great Web APIs" by Mike Amundsen (schema evolution and versioning chapters)
- RFC 8594 (Sunset HTTP Header Field) for deprecation signaling

## Key Takeaways
- Prefer additive, optional fields; never repurpose or narrow an existing field's meaning or type.
- Version the contract explicitly (path or header) when a genuinely breaking change is unavoidable.
- Run old and new versions in parallel during a deprecation window, driven by observed usage, not a fixed date.
- Apply the same versioning discipline to response and error schemas, not just requests.
