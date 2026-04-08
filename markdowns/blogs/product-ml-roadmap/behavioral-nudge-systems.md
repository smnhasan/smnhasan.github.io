---
title: "Behavioral Nudge Systems: Deciding When and What to Show"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 15
---

# Behavioral Nudge Systems: Deciding When and What to Show

## Learning Objectives
- Understand the components of a contextual nudge system: trigger, eligibility, and content selection
- Learn how to prevent nudge fatigue with frequency capping and suppression rules
- Implement a simple rules-based nudge decision engine

## Why This Matters
A job-listings platform notices that users who complete their profile within the first session are far more likely to apply to jobs later. Someone proposes: show a banner nudging incomplete profiles to finish setup. But naively, "show it whenever the profile is incomplete" leads to the same banner appearing on every page, every visit, forever — which trains users to ignore it (or leave). A well-designed nudge system decides not just *what* message might help, but *whether now is the right moment* and *whether this user has already seen enough nudges recently*. This is the same problem behind cart-abandonment popups, in-app upgrade prompts, and onboarding tooltips.

## The Concept
A nudge system has three distinct decision layers:

1. **Trigger detection**: an event or state that makes a nudge *potentially* relevant (e.g., profile completeness < 60%, user idled on a job posting for 30+ seconds without applying, cart sitting untouched for 10 minutes).
2. **Eligibility filtering**: rules that suppress a nudge even if triggered — frequency caps (don't show more than once per session, or more than N times per week), cooldowns after dismissal, and mutual exclusion (don't show two competing nudges at once).
3. **Content selection**: choosing which specific nudge to show when multiple are eligible, usually ranked by expected value (a simple priority score, or a learned model predicting uplift).

The critical design principle is **separating trigger from eligibility**: many systems conflate them and end up either spamming users (every trigger becomes a shown nudge) or suppressing everything (over-cautious global caps that block genuinely useful moments). Keeping them as distinct, composable checks makes the system tunable without rewriting trigger logic every time frequency policy changes.

## Diagram
```mermaid
flowchart TD
    E[User Event Stream] --> T{Trigger Conditions Met?}
    T -->|No| Z[No Nudge]
    T -->|Yes| EL{Eligibility Check:\nfrequency cap, cooldown,\nmutual exclusion}
    EL -->|Blocked| Z
    EL -->|Eligible| CS[Content Selection:\nrank candidate nudges]
    CS --> N[Show Nudge]
    N --> F[Log Outcome: dismissed/acted/ignored]
    F --> EL
```

## Code Example
```python
from dataclasses import dataclass, field
from datetime import datetime, timedelta

@dataclass
class NudgeCandidate:
    nudge_id: str
    trigger_fn: callable
    priority: float
    cooldown_hours: int
    max_shows_per_week: int

@dataclass
class UserNudgeHistory:
    shown_at: dict[str, list[datetime]] = field(default_factory=dict)
    dismissed_at: dict[str, datetime] = field(default_factory=dict)

def is_triggered(candidate: NudgeCandidate, user_state: dict) -> bool:
    return candidate.trigger_fn(user_state)

def is_eligible(candidate: NudgeCandidate, history: UserNudgeHistory, now: datetime) -> bool:
    dismissed = history.dismissed_at.get(candidate.nudge_id)
    if dismissed and (now - dismissed) < timedelta(hours=candidate.cooldown_hours):
        return False
    recent_shows = [t for t in history.shown_at.get(candidate.nudge_id, []) if (now - t) < timedelta(days=7)]
    if len(recent_shows) >= candidate.max_shows_per_week:
        return False
    return True

def profile_incomplete_trigger(state: dict) -> bool:
    return state.get("profile_completeness", 1.0) < 0.6

def idle_on_job_trigger(state: dict) -> bool:
    return state.get("seconds_idle_on_job_posting", 0) > 30

CANDIDATES = [
    NudgeCandidate("complete_profile", profile_incomplete_trigger, priority=0.8, cooldown_hours=48, max_shows_per_week=3),
    NudgeCandidate("apply_reminder", idle_on_job_trigger, priority=0.6, cooldown_hours=6, max_shows_per_week=5),
]

def select_nudge(user_state: dict, history: UserNudgeHistory, now: datetime) -> NudgeCandidate | None:
    eligible = [
        c for c in CANDIDATES
        if is_triggered(c, user_state) and is_eligible(c, history, now)
    ]
    if not eligible:
        return None
    chosen = max(eligible, key=lambda c: c.priority)
    history.shown_at.setdefault(chosen.nudge_id, []).append(now)
    return chosen

now = datetime(2026, 8, 25, 14, 0)
history = UserNudgeHistory()
state = {"profile_completeness": 0.4, "seconds_idle_on_job_posting": 45}

chosen = select_nudge(state, history, now)
print(f"Showing nudge: {chosen.nudge_id if chosen else 'none'}")

# Simulate the user dismissing it, then check re-eligibility shortly after
history.dismissed_at[chosen.nudge_id] = now
soon_after = now + timedelta(hours=2)
chosen_again = select_nudge(state, history, soon_after)
print(f"Second check (within cooldown): {chosen_again.nudge_id if chosen_again else 'none, correctly suppressed'}")
```

## Common Pitfalls
- Conflating trigger and eligibility into one condition, making the system hard to tune independently for "relevance" versus "frequency."
- No global cap across *all* nudges combined, so a user eligible for five different nudges gets bombarded even though each individually respects its own cap.
- Not logging dismissals distinctly from "shown but ignored," losing the signal needed to lengthen cooldowns for nudges users are actively rejecting.
- Prioritizing nudges by business value alone (e.g., always favoring upsell nudges) without weighing user-perceived intrusiveness, which increases uninstalls/opt-outs over time even if short-term click rates look fine.

## Try It Yourself
Add a global daily nudge cap (e.g., no more than 2 nudges of any kind per user per day) enforced as a separate eligibility layer that runs after per-nudge eligibility, and confirm it correctly suppresses the lower-priority nudge when both `complete_profile` and `apply_reminder` are simultaneously eligible on the same day.

## Further Reading
- Thaler & Sunstein, "Nudge: Improving Decisions About Health, Wealth, and Happiness" (foundational behavioral framing)
- Fogg, B.J., "Fogg Behavior Model" (trigger, ability, motivation framework, widely used in product design)
- Nielsen Norman Group articles on notification and interstitial fatigue in UX research

## Key Takeaways
- Separate trigger detection (is this relevant?) from eligibility (should we show it now, given frequency and cooldown rules?).
- Frequency caps and dismissal cooldowns are essential to prevent nudge fatigue and its downstream cost (opt-outs, uninstalls).
- Content selection should rank among eligible candidates, not just fire the first trigger that matches.
- Track dismissed vs. ignored outcomes separately to tune cooldowns based on real user signal.
