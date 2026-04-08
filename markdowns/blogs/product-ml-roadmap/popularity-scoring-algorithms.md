---
title: "Popularity and Trending Scores: The \"Hot Ranking\" Problem"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 5
---

# Popularity and Trending Scores: The "Hot Ranking" Problem

## Learning Objectives
- Understand why raw counts are a poor popularity signal
- Learn recency-weighted, exponential time-decay, and Bayesian-average scoring approaches
- Implement and compare all three on a small dataset

## Why This Matters
A job-listings platform wants a "Trending Roles" section on its homepage. If it just sorts by total application count, a role posted eight months ago with 10,000 stale applications will permanently bury a role posted yesterday that is attracting applicants five times faster. This is the classic "hot ranking" problem, first popularized by link-aggregation sites, and it applies anywhere items accumulate engagement over time: listings, reviews, forum posts, or product views.

## The Concept
Three common families of popularity scoring, in increasing order of typical sophistication:

1. **Recency-weighted counts**: restrict the count window (e.g., "applications in the last 48 hours") instead of using all-time totals. Simple, but a hard window boundary creates score discontinuities and ignores older-but-still-relevant momentum.

2. **Exponential time decay**: weight each engagement event by how long ago it happened, using a decay constant. This is the basis of the famous Hacker News and Reddit "hot" formulas, which combine a log-scaled score with an age penalty:

   `score = log10(max(votes, 1)) + (sign * seconds_since_posted) / 45000`

   The logarithm means early votes matter much more than later ones (diminishing returns), and the linear age term steadily pushes older items down regardless of vote count, guaranteeing new items surface.

3. **Bayesian average**: useful when comparing *rates* (e.g., application-to-view ratio, star ratings) rather than raw counts, so an item with 3 applications out of 3 views doesn't outrank one with 400 out of 500 views. It pulls small-sample rates toward a global prior mean until enough data accumulates.

## Diagram
```mermaid
flowchart LR
    E[Raw Engagement Events] --> A[Recency Window Filter]
    E --> B[Exponential Time Decay]
    E --> C[Bayesian Rate Smoothing]
    A --> S[Popularity Score]
    B --> S
    C --> S
    S --> T[Trending Roles Ranking]
```

## Code Example
```python
import math
from dataclasses import dataclass
from datetime import datetime, timedelta

@dataclass
class Listing:
    listing_id: str
    title: str
    applications: int
    views: int
    posted_at: datetime

now = datetime(2026, 8, 25, 12, 0, 0)

listings = [
    Listing("j1", "Senior Backend Engineer", applications=400, views=500, posted_at=now - timedelta(days=240)),
    Listing("j2", "Data Analyst (New Grad)", applications=12, views=40, posted_at=now - timedelta(hours=20)),
    Listing("j3", "Product Designer", applications=90, views=700, posted_at=now - timedelta(days=10)),
]

# --- 1. Exponential time decay (Hacker News / Reddit "hot" style) ---
def hot_score(applications: int, posted_at: datetime, gravity: float = 1.5, half_life_hours: float = 48.0) -> float:
    age_hours = max((now - posted_at).total_seconds() / 3600, 0.1)
    decay = math.pow(2, -age_hours / half_life_hours)
    return math.log10(max(applications, 1) + 1) * decay * gravity

# --- 2. Bayesian average for an application rate (applications / views) ---
def bayesian_rate(applications: int, views: int, prior_rate: float = 0.1, prior_weight: float = 50) -> float:
    # Pulls small-sample rates toward the global prior until sample size is large.
    return (applications + prior_rate * prior_weight) / (views + prior_weight)

print(f"{'Title':30s} {'HotScore':>10s} {'BayesRate':>10s}")
for listing in listings:
    hot = hot_score(listing.applications, listing.posted_at)
    bayes = bayesian_rate(listing.applications, listing.views)
    print(f"{listing.title:30s} {hot:10.3f} {bayes:10.3f}")
```

Sample output shows `j2` (posted 20 hours ago, few applications) scoring competitively on `hot_score` against `j1` (240 days old, high raw count), because the decay term dominates once age exceeds a few half-lives — exactly the desired trending behavior.

## SQL Example
Recomputing a decayed popularity score directly in SQL for a nightly batch job:

```sql
SELECT
    listing_id,
    title,
    applications,
    LOG(10, applications + 1)
      * POWER(2.0, -1.0 * EXTRACT(EPOCH FROM (NOW() - posted_at)) / 3600 / 48.0) AS hot_score
FROM job_listings
WHERE status = 'active'
ORDER BY hot_score DESC
LIMIT 20;
```

## Common Pitfalls
- Using a fixed recency window (e.g., "last 7 days only") that abruptly drops an item's entire history at the boundary, causing visible score cliffs.
- Choosing a decay half-life that doesn't match the product's actual engagement cadence — too short and everything churns hourly, too long and stale items linger.
- Applying Bayesian smoothing with a prior mean computed from a biased subset (e.g., only featured listings), skewing all Bayesian rates.
- Recomputing scores too infrequently for a "trending" feature, so the badge visibly lags real behavior.

## Try It Yourself
Change `half_life_hours` to `12.0` and `168.0` and observe how much faster or slower `j2` overtakes `j1`. Pick the half-life that best matches "trending" as your intuition defines it for a fast-moving job market versus a slow one.

## Further Reading
- Evan Miller, "How Not to Sort by Average Rating" (Bayesian rating explanation)
- Hacker News ranking algorithm writeups (Amir Salihefendic's "How Reddit ranking algorithms work")
- "Programming Collective Intelligence" by Toby Segaran, ranking and ratings chapters

## Key Takeaways
- Raw counts alone make popularity scores biased toward old items with cumulative advantage.
- Exponential time decay lets recent momentum compete fairly against historical volume.
- Bayesian averaging prevents small-sample rates from gaming rate-based popularity metrics.
- Tune decay half-life and prior weight against your product's actual engagement velocity, not by copying another product's constants verbatim.
