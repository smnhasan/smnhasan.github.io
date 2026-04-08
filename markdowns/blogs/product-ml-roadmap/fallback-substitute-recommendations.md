---
title: "Fallback and Substitute Recommendations"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 3
---

# Fallback and Substitute Recommendations

## Learning Objectives
- Understand why substitute recommendations need a different design than "you might also like"
- Learn how to keep substitute suggestions honest against real-time inventory
- Build a substitute-ranking function that filters on live availability before ranking by similarity

## Why This Matters
On a home-goods marketplace, a customer searches for a specific oak coffee table and finds it sold out at their nearest fulfillment center. Showing nothing is a lost sale; showing an unrelated item erodes trust. The product needs a *substitute* recommendation: something similar enough to satisfy the same need, and — critically — actually available right now. This is a narrower, higher-stakes problem than general recommendation, because the system is implicitly promising "this is a reasonable stand-in," and it must never promise that about an item that will just bounce at checkout.

## The Concept
Substitute recommendation systems combine two independent pipelines that must both pass before an item is shown:

1. **Similarity retrieval**: candidates ranked by attribute or embedding similarity to the unavailable item (material, category, price band, dimensions).
2. **Availability filtering**: a real-time check against inventory/fulfillment data, scoped to the customer's delivery location, which is the *gate*, not a re-ranking signal.

The key design decision is ordering: filter by availability **first**, then rank by similarity among the survivors — never rank first and filter afterward, because that lets a highly "similar" but out-of-stock item silently displace a slightly-less-similar but purchasable one if the filter is applied loosely (e.g., only filtering the top-1 result instead of the full candidate set).

## Code Example
```python
from dataclasses import dataclass

@dataclass
class Product:
    sku: str
    name: str
    category: str
    material: str
    price_cents: int

@dataclass
class InventoryStatus:
    sku: str
    fulfillment_center: str
    in_stock: bool
    eta_days: int

def similarity_score(target: Product, candidate: Product) -> float:
    """Toy attribute-based similarity; production systems typically use
    learned embeddings, but the availability-gating logic is identical."""
    score = 0.0
    if candidate.category == target.category:
        score += 0.5
    if candidate.material == target.material:
        score += 0.3
    price_diff_ratio = abs(candidate.price_cents - target.price_cents) / max(target.price_cents, 1)
    score += max(0.0, 0.2 - price_diff_ratio)  # closer price = higher score, capped
    return score

def get_available_skus(fulfillment_center: str, inventory: list[InventoryStatus]) -> set[str]:
    return {
        rec.sku for rec in inventory
        if rec.fulfillment_center == fulfillment_center and rec.in_stock
    }

def find_substitutes(
    unavailable_item: Product,
    candidates: list[Product],
    inventory: list[InventoryStatus],
    fulfillment_center: str,
    top_k: int = 3,
) -> list[tuple[Product, float]]:
    # STEP 1: filter by live availability BEFORE ranking, on the full candidate pool
    available_skus = get_available_skus(fulfillment_center, inventory)
    eligible = [c for c in candidates if c.sku in available_skus and c.sku != unavailable_item.sku]

    # STEP 2: rank the *already-filtered* survivors by similarity
    scored = [(c, similarity_score(unavailable_item, c)) for c in eligible]
    scored.sort(key=lambda pair: pair[1], reverse=True)
    return scored[:top_k]

# --- Example data ---
oak_table = Product("tbl_001", "Oakridge Coffee Table", "coffee_table", "oak", 24900)
candidates = [
    Product("tbl_002", "Birchwood Coffee Table", "coffee_table", "birch", 21900),
    Product("tbl_003", "Oakhill Coffee Table (Small)", "coffee_table", "oak", 18900),
    Product("shelf_010", "Oak Bookshelf", "bookshelf", "oak", 26900),
]
inventory = [
    InventoryStatus("tbl_002", "west-3", in_stock=True, eta_days=2),
    InventoryStatus("tbl_003", "west-3", in_stock=False, eta_days=14),
    InventoryStatus("shelf_010", "west-3", in_stock=True, eta_days=3),
]

for product, score in find_substitutes(oak_table, candidates, inventory, "west-3"):
    print(f"{product.name:30s} score={score:.2f}")
```

## Diagram
```mermaid
flowchart LR
    A[Requested Item Unavailable] --> B[Candidate Pool by Category/Attributes]
    B --> C{Filter: In Stock at\nCustomer Location?}
    C -->|No| X[Drop Candidate]
    C -->|Yes| D[Rank by Similarity]
    D --> E[Top-K Substitutes Shown]
```

## Common Pitfalls
- Filtering only the final displayed list instead of the full candidate pool, letting stale results leak through under cache pressure.
- Using a global "in stock" flag instead of location-scoped inventory, showing items unavailable in the customer's actual delivery zone.
- Ranking by similarity alone and treating availability as a minor re-ranking signal rather than a hard gate.
- Not refreshing inventory checks at render time — a substitute can go out of stock between search and page load on high-velocity items.

## Try It Yourself
Add a `max_eta_days` parameter to `find_substitutes` that also excludes items whose `eta_days` exceeds the caller's threshold, and confirm the bookshelf is excluded when a customer sets `max_eta_days=1`.

## Further Reading
- Sarwar et al., "Item-Based Collaborative Filtering Recommendation Algorithms" (foundational similarity techniques)
- Amazon Science blog posts on real-time inventory-aware recommendations
- "Designing Data-Intensive Applications" by Martin Kleppmann, chapters on consistency for read-time filtering against live state

## Key Takeaways
- Substitute recommendations must gate on live, location-scoped availability before ranking by similarity, not after.
- Similarity scoring can reuse the same techniques as general recommendation, but the availability filter is the differentiator.
- Applying the filter to the full candidate pool (not just the top result) avoids subtle staleness bugs.
- Treat "show nothing" as a valid, honest fallback when no eligible substitute exists.
