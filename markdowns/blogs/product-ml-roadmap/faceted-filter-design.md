---
title: "Faceted Filter Design: Numeric Ranges Done Right"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 6
---

# Faceted Filter Design: Numeric Ranges Done Right

## Learning Objectives
- Understand the difference between categorical facets and numeric range facets
- Learn how to handle open-ended bounds ("under $10,000") and multi-currency filtering correctly
- Write SQL and Python that apply range facets efficiently and safely

## Why This Matters
A used-car marketplace lets customers filter by make, mileage, year, and price. Categorical facets (make, body type) are simple: exact match, count per bucket. Price and mileage are numeric ranges, and they are where most faceted search implementations quietly break — off-by-one boundaries that drop the exact max value, currency mismatches when a marketplace spans regions, and "open" bounds (no minimum, or no maximum) that get mishandled as literal zero or infinity.

## The Concept
A numeric range facet needs to support:

- **Closed ranges**: `$10,000–$20,000`
- **Open-ended lower bound**: "$20,000 and up"
- **Open-ended upper bound**: "under $10,000"
- **Bucketed facet counts**: showing the user how many listings fall in each price bucket *before* they filter, usually computed via a histogram query
- **Currency normalization**: if listings are priced in different currencies, the filter must compare against a normalized value (e.g., always store and index a `price_usd` column, and only convert for display)

The critical design rule: never build range filter buckets by re-running currency conversion per query. Convert once at write time (when the listing is created or its price updates) and store the normalized value; filtering and faceting then operate on a single consistent numeric column.

## Code Example
```python
from dataclasses import dataclass

@dataclass
class Listing:
    listing_id: str
    make: str
    price_local: float
    currency: str
    price_usd: float   # normalized at write time, not query time
    mileage: int

FX_RATES_TO_USD = {"USD": 1.0, "EUR": 1.08, "GBP": 1.27}

def normalize_price(price_local: float, currency: str) -> float:
    rate = FX_RATES_TO_USD.get(currency)
    if rate is None:
        raise ValueError(f"Unsupported currency: {currency}")
    return round(price_local * rate, 2)

def apply_price_filter(
    listings: list[Listing],
    min_usd: float | None,
    max_usd: float | None,
) -> list[Listing]:
    def in_range(listing: Listing) -> bool:
        if min_usd is not None and listing.price_usd < min_usd:
            return False
        if max_usd is not None and listing.price_usd > max_usd:
            return False
        return True
    return [l for l in listings if in_range(l)]

listings = [
    Listing("c1", "Honda", 18000, "USD", normalize_price(18000, "USD"), 42000),
    Listing("c2", "VW", 16500, "EUR", normalize_price(16500, "EUR"), 30000),
    Listing("c3", "Toyota", 9500, "GBP", normalize_price(9500, "GBP"), 61000),
]

# "$15,000 and up" -> min bound only, max is open-ended (None)
for listing in apply_price_filter(listings, min_usd=15000, max_usd=None):
    print(f"{listing.make}: ${listing.price_usd:,.2f} (orig {listing.price_local} {listing.currency})")
```

## SQL Example
```sql
-- Faceted price-bucket histogram, computed on the normalized column, before the user filters
SELECT
    CASE
        WHEN price_usd < 10000 THEN 'under_10k'
        WHEN price_usd < 20000 THEN '10k_to_20k'
        WHEN price_usd < 30000 THEN '20k_to_30k'
        ELSE '30k_and_up'
    END AS price_bucket,
    COUNT(*) AS listing_count
FROM listings
WHERE status = 'active'
GROUP BY price_bucket;

-- Applying an open-ended lower-bound filter ("$20,000 and up") safely with NULL-able params
SELECT listing_id, make, price_usd, mileage
FROM listings
WHERE status = 'active'
  AND (:min_price_usd IS NULL OR price_usd >= :min_price_usd)
  AND (:max_price_usd IS NULL OR price_usd <= :max_price_usd)
ORDER BY price_usd ASC;
```
Using `(:param IS NULL OR column >= :param)` lets one parameterized query serve closed ranges, "and up," and "under" without branching query strings in application code — and it lets the query planner still use an index on `price_usd` in most engines when the bind parameter is non-null.

## Common Pitfalls
- Treating "no minimum" as `min = 0`, which silently breaks for listings with legitimately negative or zero adjustments (e.g., trade-in credits).
- Computing FX conversion at query time using live rates, causing facet counts to shift between page loads and breaking cache consistency.
- Using strict `<` for upper bucket boundaries inconsistently with the filter's `<=`, so an item priced exactly at a boundary appears in a bucket count but disappears when the user clicks that exact filter.
- Not indexing the normalized numeric column, forcing a full scan on every range filter as the catalog grows.

## Try It Yourself
Add a `mileage` range facet using the same `(min, max)` open-ended pattern, and write the histogram SQL for mileage buckets (`under_20k`, `20k_60k`, `60k_and_up`). Confirm a car with exactly 60,000 miles lands in exactly one bucket.

## Further Reading
- Elasticsearch documentation on range queries and range aggregations
- "Relevant Search" by Turnbull & Berryman — faceting and filtering chapters
- PostgreSQL documentation on range types (`numrange`) as an alternative modeling approach

## Key Takeaways
- Numeric facets need explicit, consistent handling of open-ended bounds — don't default them to zero or infinity implicitly.
- Normalize currency (or any unit) at write time; filter and facet on the normalized column only.
- Keep bucket boundary logic (`<` vs `<=`) consistent between the histogram query and the actual filter query.
- Index normalized numeric columns used for range filtering.
