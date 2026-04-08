---
title: "Rule-Based Ranking vs. Learning-to-Rank"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 9
---

# Rule-Based Ranking vs. Learning-to-Rank

## Learning Objectives
- Compare heuristic/rule-based ranking against learned ranking models
- Understand the classic learning-to-rank (LTR) approaches: pointwise, pairwise, listwise
- Know when the added complexity of a learned model is (and isn't) justified

## Why This Matters
A music-streaming app's "Recommended Playlists" row started as a simple rule: sort by genre-match then popularity. That worked fine at launch. Two years and twenty million users later, product wants ranking that accounts for dozens of interacting signals — skip rate, time of day, device, recent listening diversity — and hand-tuned if/else rules become unmaintainable. This is the point where teams reach for learning-to-rank. The mistake many teams make is reaching for it *too early*, before they have the labeled interaction data to make it worthwhile, or reaching for it *too late*, after their heuristic has become an unmanageable pile of special cases.

## The Concept
**Rule-based/heuristic ranking**: a hand-authored scoring formula, typically a weighted sum of a handful of features (recency, popularity, genre match). Transparent, fast to ship, easy to debug — "why did this rank first?" has a one-line answer. Breaks down as the number of relevant signals grows, because manually tuning interaction effects between more than 4-5 features by hand becomes guesswork.

**Learning-to-rank (LTR)**: trains a model on historical interaction data (clicks, plays, skips) to learn the ranking function instead of hand-specifying it. Three standard formulations:
- **Pointwise**: predict a relevance score for each item independently (e.g., regression on "will this be played?"). Simplest, but ignores relative ordering between items in the same list.
- **Pairwise**: train on pairs, learning "item A should rank above item B" (e.g., RankNet, LambdaMART). Better captures relative preference.
- **Listwise**: optimize a metric over the whole ranked list directly (e.g., NDCG), the most aligned with the actual product goal but the most complex to train (e.g., LambdaRank, ListNet).

The decision of which to use is a data and maturity question, not a sophistication contest: LTR needs enough labeled interaction volume per segment to generalize, plus infrastructure to serve model inference within latency budget, plus monitoring for feature drift. A well-tuned heuristic with 4 clear signals often outperforms an undertrained learned model with sparse data.

## Diagram
```mermaid
flowchart LR
    A[Raw Features: recency, popularity,\ngenre match, skip rate, time of day] --> B{Enough labeled\ninteraction data?}
    B -->|No / early stage| C[Rule-Based Weighted Sum]
    B -->|Yes / mature stage| D[Learning-to-Rank Model]
    D --> D1[Pointwise]
    D --> D2[Pairwise]
    D --> D3[Listwise]
    C --> E[Ranked Playlist Row]
    D1 --> E
    D2 --> E
    D3 --> E
```

## Code Example
```python
from dataclasses import dataclass
import random

@dataclass
class Playlist:
    playlist_id: str
    genre_match: float     # 0-1
    popularity: float      # 0-1
    recency_days: int
    historical_skip_rate: float  # 0-1, lower is better

# --- Rule-based ranking: hand-tuned weighted sum ---
def rule_based_score(p: Playlist) -> float:
    recency_score = max(0.0, 1.0 - p.recency_days / 30.0)
    return (0.4 * p.genre_match + 0.3 * p.popularity
            + 0.2 * recency_score - 0.5 * p.historical_skip_rate)

# --- Pairwise learning-to-rank (simplified logistic pairwise model) ---
# In production this would be LightGBM's LambdaMART or similar; here we hand-roll
# a minimal linear pairwise model trained via gradient steps to show the mechanics.
def train_pairwise_weights(training_pairs: list[tuple[Playlist, Playlist]], lr: float = 0.05, epochs: int = 200):
    weights = {"genre_match": 0.1, "popularity": 0.1, "recency": 0.1, "skip_rate": -0.1}

    def feat(p: Playlist) -> dict[str, float]:
        return {
            "genre_match": p.genre_match,
            "popularity": p.popularity,
            "recency": max(0.0, 1.0 - p.recency_days / 30.0),
            "skip_rate": p.historical_skip_rate,
        }

    for _ in range(epochs):
        for better, worse in training_pairs:
            fb, fw = feat(better), feat(worse)
            diff = {k: fb[k] - fw[k] for k in weights}
            score_diff = sum(weights[k] * diff[k] for k in weights)
            # Pairwise logistic loss gradient: push score_diff to be positive
            grad_scale = lr * (1 - 1 / (1 + pow(2.71828, -score_diff)))
            for k in weights:
                weights[k] += grad_scale * diff[k]
    return weights

playlists = [
    Playlist("p1", genre_match=0.9, popularity=0.6, recency_days=2, historical_skip_rate=0.1),
    Playlist("p2", genre_match=0.5, popularity=0.9, recency_days=20, historical_skip_rate=0.3),
    Playlist("p3", genre_match=0.7, popularity=0.4, recency_days=5, historical_skip_rate=0.2),
]

print("Rule-based ranking:")
for p in sorted(playlists, key=rule_based_score, reverse=True):
    print(f"  {p.playlist_id}: score={rule_based_score(p):.3f}")

# Historical labels: users preferred p1 over p2, and p3 over p2 (from click logs)
training_pairs = [(playlists[0], playlists[1]), (playlists[2], playlists[1])]
learned_weights = train_pairwise_weights(training_pairs)
print("\nLearned pairwise weights:", {k: round(v, 3) for k, v in learned_weights.items()})
```

## Common Pitfalls
- Adopting listwise LTR before having a reliable, high-volume, low-noise interaction signal to train on — it will overfit and generalize poorly.
- Treating LTR as a black box with no feature-level sanity checks, missing when an upstream feature pipeline silently breaks (e.g., popularity always returns 0).
- Ignoring position bias in training data: items shown higher get clicked more regardless of true relevance, which biases naive pointwise models unless corrected for.
- Keeping a heuristic system running forever "because it's simple," even after its weight-tuning has clearly become guesswork with diminishing returns.

## Try It Yourself
Add a fourth feature, `is_new_release` (boolean), to both the rule-based formula and the pairwise feature function, then add a training pair where a new release beats an older but more popular playlist, and check whether the learned weight for `is_new_release` comes out positive.

## Further Reading
- Liu, Tie-Yan, "Learning to Rank for Information Retrieval" (comprehensive LTR survey)
- Burges, C., "From RankNet to LambdaRank to LambdaMART: An Overview" (Microsoft Research)
- Joachims et al., "Accurately Interpreting Clickthrough Data as Implicit Feedback" (position bias)

## Key Takeaways
- Rule-based ranking is transparent and cheap but doesn't scale past a handful of interacting signals.
- Learning-to-rank comes in pointwise, pairwise, and listwise flavors, trading off simplicity against alignment with the true ranking objective.
- LTR requires sufficient labeled interaction volume and serving infrastructure — it is a maturity step, not a default starting point.
- Position bias must be accounted for when using historical click data to train any ranking model.
