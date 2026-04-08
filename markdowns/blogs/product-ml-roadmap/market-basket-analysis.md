---
title: "Market Basket Analysis: From Apriori to Embeddings"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 10
---

# Market Basket Analysis: From Apriori to Embeddings

## Learning Objectives
- Understand association rule mining (Apriori and FP-Growth) for "frequently bought together"
- Learn how modern embedding-based co-occurrence approaches extend the same idea
- Work through a small hand-computable example of support, confidence, and lift

## Why This Matters
A grocery delivery app wants to power a "Frequently Bought Together" module underneath each product page. This is the original market basket analysis problem: given millions of past orders (baskets), find which items tend to appear together more often than chance would predict. It's one of the oldest problems in data mining, and it remains directly useful today, though it's now often complemented — not replaced — by embedding-based methods that generalize better to sparse or novel items.

## The Concept
**Association rule mining** (classic approach) finds rules like `{diapers} -> {formula}` from transaction data, scored by three metrics:

- **Support**: `count(A and B) / total_transactions` — how often the itemset appears overall.
- **Confidence**: `count(A and B) / count(A)` — given A is in the basket, how often B is too.
- **Lift**: `confidence(A -> B) / support(B)` — how much more likely B is *given A*, compared to B's baseline frequency. Lift > 1 means a genuine positive association, not just B being generally popular.

**Apriori** finds frequent itemsets by growing candidate sets level-by-level (single items, then pairs, then triples), pruning any candidate whose subset isn't already frequent — this "apriori property" (a superset of an infrequent set cannot be frequent) is what makes the search tractable on large catalogs. **FP-Growth** improves on Apriori's performance by building a compact tree structure (an FP-tree) and mining frequent patterns without generating explicit candidate sets, making it much faster on dense transaction data.

**Embedding-based co-occurrence** (modern approach) trains a model (often inspired by word2vec's skip-gram) where each item gets a vector such that items appearing in similar basket contexts end up nearby in vector space. This generalizes better than rule mining for large, sparse catalogs — it can suggest a *never-before-co-purchased* item pair if their embeddings are close, whereas Apriori/FP-Growth can only surface pairs that literally co-occurred in the training data.

## Code Example
```python
from itertools import combinations
from collections import defaultdict

baskets = [
    {"milk", "bread", "eggs"},
    {"milk", "bread"},
    {"milk", "diapers", "formula"},
    {"bread", "butter"},
    {"milk", "bread", "butter"},
    {"diapers", "formula"},
    {"milk", "diapers", "formula", "wipes"},
    {"bread", "eggs", "butter"},
]
n_transactions = len(baskets)

def item_counts(baskets: list[set]) -> dict[str, int]:
    counts: dict[str, int] = defaultdict(int)
    for basket in baskets:
        for item in basket:
            counts[item] += 1
    return counts

def pair_counts(baskets: list[set]) -> dict[tuple[str, str], int]:
    counts: dict[tuple[str, str], int] = defaultdict(int)
    for basket in baskets:
        for a, b in combinations(sorted(basket), 2):
            counts[(a, b)] += 1
    return counts

singles = item_counts(baskets)
pairs = pair_counts(baskets)

def support(count: int) -> float:
    return count / n_transactions

def association_rules(min_support: float = 0.2, min_lift: float = 1.0):
    rules = []
    for (a, b), pair_count in pairs.items():
        pair_support = support(pair_count)
        if pair_support < min_support:
            continue
        conf_a_to_b = pair_count / singles[a]
        conf_b_to_a = pair_count / singles[b]
        lift = pair_support / (support(singles[a]) * support(singles[b]))
        if lift >= min_lift:
            rules.append((a, b, pair_support, conf_a_to_b, conf_b_to_a, lift))
    return sorted(rules, key=lambda r: r[5], reverse=True)  # sort by lift

print(f"{'A':10s}{'B':10s}{'Support':>10s}{'Conf(A->B)':>12s}{'Conf(B->A)':>12s}{'Lift':>8s}")
for a, b, sup, ca_b, cb_a, lift in association_rules(min_support=0.2, min_lift=1.0):
    print(f"{a:10s}{b:10s}{sup:10.2f}{ca_b:12.2f}{cb_a:12.2f}{lift:8.2f}")
```
Running this surfaces `diapers <-> formula` with high lift (they almost always co-occur and rarely appear without each other), correctly separating a genuine association from `milk <-> bread`, which co-occurs often mostly because both are individually very popular.

## SQL Example
```sql
-- Pairwise co-occurrence support, computed directly over an orders table
WITH pair_counts AS (
    SELECT
        LEAST(a.sku, b.sku) AS sku_a,
        GREATEST(a.sku, b.sku) AS sku_b,
        COUNT(DISTINCT a.order_id) AS co_occurrences
    FROM order_items a
    JOIN order_items b
      ON a.order_id = b.order_id AND a.sku < b.sku
    GROUP BY 1, 2
),
total_orders AS (SELECT COUNT(DISTINCT order_id) AS n FROM order_items)
SELECT sku_a, sku_b, co_occurrences,
       co_occurrences::float / (SELECT n FROM total_orders) AS support
FROM pair_counts
WHERE co_occurrences >= 5
ORDER BY support DESC;
```

## Common Pitfalls
- Using support alone (ignoring lift), which surfaces popular-with-everything items rather than genuinely associated ones.
- Setting `min_support` too high for a long-tail catalog, missing meaningful but lower-frequency niche associations (e.g., specialty diet items).
- Applying association rules mined from all users globally without segmenting by region/store, where basket composition can differ sharply.
- Assuming embeddings fully replace rule mining — embeddings need meaningful training volume too, and rule-based confidence/lift remain more interpretable for merchandising teams who need to explain "why" a pairing is shown.

## Try It Yourself
Add a `min_confidence` threshold parameter to `association_rules` and filter out any rule where both `conf_a_to_b` and `conf_b_to_a` are below it, even if lift is high — this removes pairs that are statistically associated but too rare in absolute terms to act on confidently.

## Further Reading
- Agrawal & Srikant, "Fast Algorithms for Mining Association Rules" (1994) — the original Apriori paper
- Han, Pei & Yin, "Mining Frequent Patterns without Candidate Generation" (2000) — the FP-Growth paper
- Barkan & Koenigstein, "Item2Vec: Neural Item Embedding for Collaborative Filtering" (2016) — embedding-based co-occurrence

## Key Takeaways
- Support, confidence, and lift together — not any single metric alone — distinguish genuine associations from popularity coincidence.
- Apriori and FP-Growth solve the same problem; FP-Growth is generally faster on dense transaction data at scale.
- Embedding-based co-occurrence generalizes to unseen pairs but sacrifices some interpretability.
- Segment basket analysis by relevant context (region, store, season) rather than mining one global rule set.
