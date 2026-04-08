---
title: "Context-Aware Recommendations: Beyond Long-Term History"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 2
---

# Context-Aware Recommendations: Beyond Long-Term History

## Learning Objectives
- Distinguish long-term user profiles from short-term contextual signals
- Learn how to blend session context (time, location, device) into a recommendation score
- Implement a simple context-weighted re-ranker in Python

## Why This Matters
A grocery delivery app that only recommends based on a user's all-time purchase history will keep suggesting ice cream in the middle of winter and recommend a large family pack to someone who has only ever ordered single-serving items while traveling. Long-term history captures *taste*, but context captures *situation*. Products that ignore context feel stale; products that ignore history feel random. The best systems combine both.

## The Concept
Context-aware recommendation adjusts a base "affinity" score (built from long-term history, collaborative filtering, or embeddings) using signals that are only true *right now*:

- **Temporal**: time of day, day of week, season
- **Spatial**: delivery zip code, store inventory at that location, local weather
- **Device**: mobile vs. desktop often correlates with browsing vs. buying intent
- **Session behavior**: what the user has viewed, added to cart, or searched in the last few minutes

A common pattern is a **contextual multiplier model**: keep the long-term affinity score as the base, then multiply or re-rank it by context-derived weights, rather than retraining the whole model per context. This keeps context signals cheap to update in real time.

## Code Example
```python
from dataclasses import dataclass
from datetime import datetime

@dataclass
class Item:
    item_id: str
    name: str
    category: str
    long_term_affinity: float  # from offline collaborative filtering, 0-1
    seasonal_tags: set[str]

@dataclass
class SessionContext:
    hour_of_day: int
    month: int
    device: str          # "mobile" | "desktop"
    recent_categories: list[str]  # viewed/added-to-cart in this session

def season_for_month(month: int) -> str:
    if month in (12, 1, 2):
        return "winter"
    if month in (3, 4, 5):
        return "spring"
    if month in (6, 7, 8):
        return "summer"
    return "fall"

def context_multiplier(item: Item, ctx: SessionContext) -> float:
    multiplier = 1.0

    # Seasonal boost/penalty
    season = season_for_month(ctx.month)
    if season in item.seasonal_tags:
        multiplier *= 1.4
    elif item.seasonal_tags and season not in item.seasonal_tags:
        multiplier *= 0.7

    # Time-of-day: breakfast items in the morning, snacks late at night
    if 6 <= ctx.hour_of_day <= 10 and item.category == "breakfast":
        multiplier *= 1.3
    if ctx.hour_of_day >= 21 and item.category == "snacks":
        multiplier *= 1.25

    # In-session intent: reinforce categories the user is actively browsing
    if item.category in ctx.recent_categories:
        multiplier *= 1.5

    # Mobile sessions during commute hours skew toward quick-add staples
    if ctx.device == "mobile" and item.category == "staples":
        multiplier *= 1.1

    return multiplier

def rank_items(items: list[Item], ctx: SessionContext) -> list[tuple[Item, float]]:
    scored = [
        (item, item.long_term_affinity * context_multiplier(item, ctx))
        for item in items
    ]
    return sorted(scored, key=lambda pair: pair[1], reverse=True)

items = [
    Item("i1", "Iced Cold Brew", "beverages", 0.6, {"summer"}),
    Item("i2", "Hot Cocoa Mix", "beverages", 0.5, {"winter"}),
    Item("i3", "Granola Bars", "snacks", 0.55, set()),
    Item("i4", "Oatmeal Packets", "breakfast", 0.5, set()),
]

now = datetime(2026, 8, 25, 7, 30)  # a summer morning
ctx = SessionContext(hour_of_day=now.hour, month=now.month, device="mobile",
                      recent_categories=["breakfast"])

for item, score in rank_items(items, ctx):
    print(f"{item.name:20s} -> {score:.3f}")
```

## Diagram
```mermaid
flowchart TD
    A[Long-term Affinity Model] --> D[Base Score]
    B[Session Context: time, location, device] --> E[Context Multiplier]
    C[In-session Behavior] --> E
    D --> F[Final Score = Base x Multiplier]
    E --> F
    F --> G[Ranked Recommendations]
```

## Common Pitfalls
- Overweighting context so heavily that recommendations become erratic session-to-session, undermining user trust.
- Using stale context (e.g., cached location from three days ago) instead of refreshing it per session.
- Ignoring inventory: a contextually perfect recommendation is useless if the local store is out of stock (see the companion tutorial on fallback/substitute recommendations).
- Not A/B testing context weights — multipliers tuned by intuition often overfit to the person who wrote them.

## Try It Yourself
Extend `SessionContext` with a `weather` field (e.g., "hot", "rainy") and add a rule that boosts cold beverages when `weather == "hot"` regardless of season. Re-run the ranking and confirm iced cold brew outranks hot cocoa even in a hypothetical warm winter day.

## Further Reading
- Adomavicius & Tuzhilin, "Context-Aware Recommender Systems" (survey chapter in *Recommender Systems Handbook*)
- Netflix Tech Blog posts on contextual and session-based recommendations
- Google's "Session-based Recommendations with Recurrent Neural Networks" (Hidasi et al., 2016)

## Key Takeaways
- Long-term affinity answers "what does this user generally like?"; context answers "what matters right now?"
- Multiplicative re-ranking lets you update context signals in real time without retraining the base model.
- Session behavior (views, cart adds) is often the strongest context signal available.
- Context weights should be tested, not guessed — they are easy to overfit.
