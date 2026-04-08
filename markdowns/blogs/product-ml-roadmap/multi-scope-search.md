---
title: "Multi-Scope Search: One Query Box, Many Domains"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 1
---

# Multi-Scope Search: One Query Box, Many Domains

## Learning Objectives
- Understand why a single search box often needs to serve multiple distinct content types ("scopes")
- Learn strategies for routing a query to the right scope(s): classification, fan-out, and hybrid approaches
- Build a minimal query router with confidence-based disambiguation

## Why This Matters
Most consumer products eventually outgrow a single, homogeneous search index. An online bookstore might need to search across book titles, author bios, editorial articles, and customer-help documentation, all from the same search bar. Users don't want to pick a tab before they search — they want to type "tax software for freelancers" and get relevant books *and* the help article about downloadable formats. Getting this wrong means either flooding users with irrelevant results from the wrong scope, or hiding genuinely relevant results behind a scope they didn't think to select.

## The Concept
A "scope" is a logically distinct corpus with its own schema, ranking signals, and freshness requirements — products, articles, FAQs, seller profiles, etc. Multi-scope search systems generally pick between three strategies:

1. **Query classification (route-then-search):** A lightweight classifier predicts which scope(s) a query belongs to before searching, then only queries those indexes. Fast and cheap, but a wrong classification hides an entire scope.
2. **Fan-out (search-then-merge):** Query every scope in parallel, then merge and re-rank results globally using a shared relevance score. More expensive, but robust to ambiguous queries.
3. **Hybrid:** Use classification to set a *prior* weight per scope, then fan out and blend, so a "books" query surfaces a help article only if it scores exceptionally well.

The hybrid approach is the industry default because pure classification is brittle for short, ambiguous queries, while pure fan-out wastes latency budget on scopes that are almost never relevant.

## Diagram
```mermaid
flowchart LR
    Q[User Query] --> C[Scope Classifier]
    C -->|prior weights| F1[Search: Products Index]
    C -->|prior weights| F2[Search: Articles Index]
    C -->|prior weights| F3[Search: Help-Docs Index]
    F1 --> M[Merge + Re-rank]
    F2 --> M
    F3 --> M
    M --> R[Blended Results Page]
```

## Code Example
```python
from dataclasses import dataclass
from typing import Callable

@dataclass
class ScopeResult:
    scope: str
    doc_id: str
    title: str
    base_score: float

def classify_scope_priors(query: str) -> dict[str, float]:
    """Toy classifier: keyword heuristics stand in for a trained model."""
    q = query.lower()
    priors = {"products": 0.5, "articles": 0.3, "help_docs": 0.2}
    if any(w in q for w in ["how do i", "cancel", "return policy", "refund"]):
        priors = {"products": 0.15, "articles": 0.15, "help_docs": 0.70}
    elif any(w in q for w in ["review", "recommend", "best books on"]):
        priors = {"products": 0.35, "articles": 0.55, "help_docs": 0.10}
    return priors

# Stand-in search functions per scope (in production these hit separate indexes)
def search_products(query: str) -> list[ScopeResult]:
    return [ScopeResult("products", "bk_101", "Deep Learning for Beginners", 0.82)]

def search_articles(query: str) -> list[ScopeResult]:
    return [ScopeResult("articles", "art_44", "Top 10 ML Books of 2026", 0.77)]

def search_help_docs(query: str) -> list[ScopeResult]:
    return [ScopeResult("help_docs", "help_9", "How to download an eBook offline", 0.60)]

SCOPE_FNS: dict[str, Callable[[str], list[ScopeResult]]] = {
    "products": search_products,
    "articles": search_articles,
    "help_docs": search_help_docs,
}

def multi_scope_search(query: str, min_prior: float = 0.1) -> list[ScopeResult]:
    priors = classify_scope_priors(query)
    fanned_out = []
    for scope, prior in priors.items():
        if prior < min_prior:
            continue  # skip scopes the classifier considers very unlikely
        fanned_out.extend(SCOPE_FNS[scope](query))

    def blended_score(r: ScopeResult) -> float:
        return r.base_score * priors[r.scope]

    return sorted(fanned_out, key=blended_score, reverse=True)

for result in multi_scope_search("how do i cancel my ebook subscription"):
    print(f"[{result.scope}] {result.title}")
```

## Common Pitfalls
- Treating scope classification as a hard gate instead of a soft prior — this hides valid cross-scope results.
- Using one global relevance score across scopes without normalizing (BM25 scores from different indexes are not directly comparable).
- Forgetting to budget latency: fanning out to five scopes at full depth multiplies your p99 latency by the slowest scope.
- Not instrumenting per-scope click-through separately, which hides that one scope is systematically under- or over-triggered.

## Try It Yourself
Add a fourth scope, `seller_profiles`, to the example above, write a classifier rule that routes queries like "trusted sellers near me" toward it, and verify that a generic query like "python programming" still ranks `products` first after blending.

## Further Reading
- "Introduction to Information Retrieval" by Manning, Raghavan, and Schütze (federated/aggregated search chapter)
- Elastic's documentation on cross-cluster and multi-index search
- Diaz, F. et al., "Aggregated Search" survey papers on federated ranking

## Key Takeaways
- Multi-scope search means running multiple logical corpora behind one interface.
- A hybrid of classification (priors) and fan-out (parallel search) balances relevance and latency.
- Scores must be normalized before merging across scopes.
- Instrument each scope independently to catch silent routing failures.
