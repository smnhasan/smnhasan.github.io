---
title: "Multi-Stage Processing Pipelines"
parent: "System Design"
grand_parent: "Blog"
nav_order: 1
---

# Multi-Stage Processing Pipelines

## Learning Objectives
- Recognize when a single processing step has grown too many responsibilities
- Split a monolithic step into a pipeline of specialized, independently testable stages
- Understand the tradeoffs (latency, complexity) that come with more stages

## Why This Matters
It's common for a single function or service call to start small and quietly accumulate
responsibilities: fetch data, apply business rules, rank results, format output, log
metrics — all in one place. Once that function is 400 lines long, it's hard to test any
one part in isolation, hard to tune one concern without risking the others, and hard to
onboard a new engineer who needs to understand the whole thing before touching any of it.
Breaking a large step into a pipeline of smaller stages is one of the oldest and most
reliable techniques in system design for restoring testability and clarity.

## The Concept
A processing pipeline decomposes one large unit of work into an ordered sequence of
stages, where each stage has a single, well-defined responsibility and a clear
input/output contract. A classic split is "compute the raw result" followed by "shape the
result for the caller" — for example, a recommendation service might separate *candidate
generation* (what could we show this viewer?) from *ranking* (what order should we show
them in?) from *presentation formatting* (what does the API response actually look like?).

Each stage can then be:
- **Tested independently** — you can unit test the ranking logic with a fixed set of
  candidates, without needing a real candidate-generation call.
- **Tuned independently** — you can swap the ranking model without touching formatting.
- **Scaled or cached independently** — candidate generation might be expensive and
  cacheable; formatting is cheap and always fresh.

The cost is added latency (each stage is a hop) and more moving parts to monitor. The
rule of thumb: split when stages have genuinely different concerns, change at different
rates, or need different testing strategies — not just to make a file shorter.

## Diagram
```mermaid
flowchart LR
    A[Viewer requests home feed] --> B[Stage 1: Candidate Generation]
    B --> C[Stage 2: Ranking]
    C --> D[Stage 3: Presentation Formatting]
    D --> E[JSON response to client]

    B -.reads.-> F[(Watch History Store)]
    C -.reads.-> G[(Ranking Model)]
```

## Code Example
```python
# recommendation_pipeline.py
from dataclasses import dataclass


@dataclass
class Candidate:
    video_id: str
    raw_score: float


@dataclass
class RankedItem:
    video_id: str
    rank: int
    score: float


def generate_candidates(viewer_id: str, catalog) -> list[Candidate]:
    """Stage 1: cheap, broad recall. No formatting or ranking logic here."""
    watched_genres = catalog.get_recent_genres(viewer_id)
    return [
        Candidate(video_id=v.id, raw_score=v.popularity)
        for v in catalog.find_by_genres(watched_genres, limit=200)
    ]


def rank_candidates(candidates: list[Candidate], model) -> list[RankedItem]:
    """Stage 2: applies the ranking model. Pure function of its inputs,
    so it can be unit tested with a fixed candidate list and a fake model."""
    scored = sorted(
        candidates, key=lambda c: model.score(c.raw_score), reverse=True
    )
    return [
        RankedItem(video_id=c.video_id, rank=i, score=model.score(c.raw_score))
        for i, c in enumerate(scored[:20])
    ]


def format_for_client(ranked: list[RankedItem], catalog) -> dict:
    """Stage 3: shapes the output. No ranking or scoring decisions here —
    just presentation."""
    return {
        "items": [
            {
                "id": item.video_id,
                "title": catalog.get_title(item.video_id),
                "position": item.rank,
            }
            for item in ranked
        ]
    }


def build_home_feed(viewer_id: str, catalog, model) -> dict:
    candidates = generate_candidates(viewer_id, catalog)
    ranked = rank_candidates(candidates, model)
    return format_for_client(ranked, catalog)
```

## Common Pitfalls
- **Splitting too early**: adding stages before there's a real reason (different owners,
  different scaling needs, different test strategies) just adds latency and glue code.
- **Leaky contracts**: letting a later stage reach back into an earlier stage's internal
  data instead of using its declared output — this defeats the point of separation.
- **No stage-level observability**: without per-stage timing/error metrics, a slow
  pipeline is hard to debug because you can't tell which stage regressed.
- **Synchronous chaining when async would do**: if stages don't need to run in strict
  sequence, forcing them into one blocking call chain wastes latency budget.

## Try It Yourself
Take a function you've written (or one from an open-source project) that both computes a
result and formats it for an API response. Split it into two functions with a clear data
contract between them, and write a unit test for the computation function that doesn't
touch the formatting code at all.

## Further Reading
- Martin Fowler, *Patterns of Enterprise Application Architecture* — Pipeline and
  Pipes-and-Filters patterns
- "Enterprise Integration Patterns" by Hohpe & Woolf — the Pipes and Filters chapter
- Unix philosophy essays (e.g., "The Art of Unix Programming" by Eric S. Raymond) on
  composing small single-purpose tools

## Key Takeaways
- A pipeline splits one overloaded step into stages with single responsibilities.
- Each stage should be independently testable and tunable.
- Split along genuine differences in concern, change rate, or scaling needs — not just
  for the sake of shorter files.
- The cost is added latency and operational surface area; weigh it against the gain.
