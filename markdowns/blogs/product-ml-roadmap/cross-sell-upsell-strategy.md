---
title: "Cross-Sell vs. Upsell: Two Different Algorithms"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 8
---

# Cross-Sell vs. Upsell: Two Different Algorithms

## Learning Objectives
- Distinguish cross-sell (complementary items) from upsell (better version of the same item) algorithmically
- Learn complementary-item mining and bundle recommendation approaches
- Implement a simple co-purchase-based cross-sell miner and a tiered upsell selector

## Why This Matters
On a home-goods marketplace, a customer adds a dining table to their cart. Two very different recommendations both feel natural but come from different logic: "Chairs that go with this table" (cross-sell — a complementary category) and "This table, but in solid walnut for $120 more" (upsell — a higher-tier variant of the same item). Treating these as one undifferentiated "related items" widget produces confusing, low-converting recommendations, because the retrieval and ranking signals for each are fundamentally different.

## The Concept
**Cross-sell**: recommends items from a *different but complementary* category, based on co-occurrence in past orders. The classic technique is complementary-item mining — computing which categories/items frequently appear *together* in the same order, then ranking candidates within the complementary category by co-purchase strength. Bundling (offering a discount for buying the base item plus its top complements together) is a common cross-sell activation pattern.

**Upsell**: recommends a *higher-value variant of the same item or category* — same function, better tier (higher price, better material, larger size). This is not a co-occurrence problem; it's a same-category ranking problem, ordering variants by a "tier" attribute and filtering to only those strictly better along the dimension that justifies the higher price.

Conflating the two means an upsell slot might show a lamp when the customer wanted a better table, or a cross-sell slot might show three tiers of the same table with no chairs at all — the widget technically has "related items" but satisfies neither shopping goal.

## Diagram
```mermaid
flowchart TD
    A[Item in Cart: Dining Table] --> B{Recommendation Type}
    B -->|Cross-sell| C[Mine Co-purchased Categories]
    C --> D[Rank Complementary Items:\nChairs, Placemats, Rugs]
    B -->|Upsell| E[Same Category: Dining Tables]
    E --> F[Filter to Higher Tier Variants]
    F --> G[Rank by Tier Delta / Price Delta]
```

## Code Example
```python
from collections import defaultdict
from dataclasses import dataclass
from itertools import combinations

@dataclass
class Product:
    sku: str
    name: str
    category: str
    tier: int        # 1 = base, 2 = mid, 3 = premium, within the same category
    price_cents: int

past_orders = [
    ["table_oak_base", "chair_set_4"],
    ["table_oak_base", "chair_set_4", "rug_wool"],
    ["table_oak_base", "placemat_set"],
    ["table_walnut_premium", "chair_set_6"],
    ["table_oak_base", "chair_set_4"],
]

catalog = {
    "table_oak_base": Product("table_oak_base", "Oak Dining Table (Base)", "dining_table", 1, 45000),
    "table_oak_mid": Product("table_oak_mid", "Oak Dining Table (Extendable)", "dining_table", 2, 58000),
    "table_walnut_premium": Product("table_walnut_premium", "Walnut Dining Table (Premium)", "dining_table", 3, 78000),
    "chair_set_4": Product("chair_set_4", "Chair Set of 4", "seating", 1, 32000),
    "chair_set_6": Product("chair_set_6", "Chair Set of 6", "seating", 2, 46000),
    "rug_wool": Product("rug_wool", "Wool Area Rug", "rugs", 1, 21000),
    "placemat_set": Product("placemat_set", "Placemat Set", "table_linens", 1, 4500),
}

# --- Cross-sell: co-occurrence mining across DIFFERENT categories ---
def mine_cross_sell(base_sku: str, orders: list[list[str]], catalog: dict[str, Product], top_k: int = 3):
    base_category = catalog[base_sku].category
    co_counts: dict[str, int] = defaultdict(int)
    for order in orders:
        if base_sku not in order:
            continue
        for sku in order:
            if sku != base_sku and catalog[sku].category != base_category:
                co_counts[sku] += 1
    ranked = sorted(co_counts.items(), key=lambda kv: kv[1], reverse=True)
    return [(catalog[sku], count) for sku, count in ranked[:top_k]]

# --- Upsell: same category, strictly higher tier, ranked by tier proximity ---
def find_upsell(base_sku: str, catalog: dict[str, Product], max_tier_jump: int = 2):
    base = catalog[base_sku]
    candidates = [
        p for p in catalog.values()
        if p.category == base.category and p.tier > base.tier and (p.tier - base.tier) <= max_tier_jump
    ]
    return sorted(candidates, key=lambda p: p.tier)

print("Cross-sell for table_oak_base:")
for product, count in mine_cross_sell("table_oak_base", past_orders, catalog):
    print(f"  {product.name} (co-purchased {count}x)")

print("\nUpsell for table_oak_base:")
for product in find_upsell("table_oak_base", catalog):
    delta = (product.price_cents - catalog["table_oak_base"].price_cents) / 100
    print(f"  {product.name} (+${delta:.2f})")
```

## SQL Example
```sql
-- Complementary-category co-purchase counts, the SQL equivalent of mine_cross_sell
SELECT
    o2.category AS complementary_category,
    o2.sku,
    COUNT(*) AS co_purchase_count
FROM order_items o1
JOIN order_items o2
  ON o1.order_id = o2.order_id
 AND o1.sku != o2.sku
WHERE o1.sku = 'table_oak_base'
  AND o2.category != (SELECT category FROM products WHERE sku = 'table_oak_base')
GROUP BY o2.category, o2.sku
ORDER BY co_purchase_count DESC
LIMIT 5;
```

## Common Pitfalls
- Showing same-category items in a "frequently bought together" (cross-sell) widget — customers rarely buy two dining tables together, so this signal is naturally sparse and often noise.
- Ranking upsell candidates purely by price instead of by a deliberate tier attribute, which can surface a more expensive but not meaningfully "better" item.
- Mining cross-sell co-occurrence globally without conditioning on recency, so discontinued complementary products keep surfacing.
- Not capping the upsell tier jump — recommending a premium item 5 tiers above the cart item reads as tone-deaf rather than aspirational.

## Try It Yourself
Extend `mine_cross_sell` to normalize co-purchase counts by the base item's total order count (i.e., compute a *lift* metric: how much more likely is this pairing than chance) rather than raw counts, which avoids simply recommending whatever is generally most popular.

## Further Reading
- Agrawal & Srikant, "Fast Algorithms for Mining Association Rules" (foundational co-occurrence mining, also relevant to market basket analysis)
- Kohavi & Longbotham, industry writings on upsell/cross-sell experimentation at scale
- "Recommender Systems: The Textbook" by Charu Aggarwal — bundle recommendation chapter

## Key Takeaways
- Cross-sell mines co-occurrence across complementary categories; upsell ranks tiers within the same category.
- These require different candidate pools and different ranking signals — do not merge them into one "related items" model.
- Lift-based normalization (co-occurrence relative to base popularity) beats raw co-purchase counts for cross-sell.
- Cap upsell tier jumps so recommendations stay plausible rather than aspirational to the point of irrelevance.
