---
title: "When to Split One Agent into Sub-Agents"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 12
---

# When to Split One Agent into Sub-Agents

## Learning Objectives
- Learn the signals that indicate a single agent should be decomposed into cooperating sub-agents
- Understand the tradeoffs: coordination overhead vs. focused reliability
- See a minimal orchestrator pattern coordinating two sub-agents

## Why This Matters
A travel-booking assistant starts as one agent that can search flights, search hotels, and answer policy questions ("can I get a refund?"). As it grows to handle multi-city itineraries, loyalty program rules, and group bookings, its single system prompt balloons to thousands of words trying to cover every case, and its tool list grows to dozens of overlapping functions. Response quality degrades: the agent occasionally uses the wrong tool for the task, or forgets constraints mentioned earlier in a long prompt. This is the classic signal that it's time to consider decomposing into sub-agents — but decomposition has real costs, and doing it too early creates unnecessary coordination overhead for a problem that a single, well-scoped agent would have handled fine.

## The Concept
Signals that favor **decomposition into sub-agents**:
- The single agent's tool list has grown large enough that tool selection itself becomes unreliable (the model has too many similar options).
- Distinct sub-tasks have genuinely different context needs — a flight-search sub-agent needs fare rules and schedules; a policy sub-agent needs legal/refund documentation; keeping both in one context window dilutes both.
- Different sub-tasks warrant different models or configurations (e.g., a fast, cheap model for simple lookups; a more capable model for multi-step itinerary reasoning).
- Failure isolation matters: a bug in hotel-search logic shouldn't be able to corrupt flight-booking behavior.

Signals that favor **keeping a single agent** and just extending its scope:
- The new capability shares most of its context and tools with the existing agent — splitting would mean passing the same information back and forth anyway.
- The team lacks the operational maturity yet to run and monitor multiple coordinated agents (each sub-agent needs its own eval harness, per the companion taxonomy tutorial).
- The task genuinely benefits from one continuous reasoning chain (e.g., an itinerary that must jointly optimize flights and hotels together) — splitting this awkwardly can produce worse results than one agent solving the joint problem, because sub-agents must now communicate a summary, losing information.

The common pattern once decomposition is justified is an **orchestrator (router) agent** that classifies the task and delegates to the right specialist sub-agent, then optionally synthesizes their outputs into one final answer.

## Diagram
```mermaid
flowchart TD
    U[User Request] --> O[Orchestrator Agent]
    O -->|flight-related| F[Flight Search Sub-Agent]
    O -->|hotel-related| H[Hotel Search Sub-Agent]
    O -->|policy question| P[Policy / Refund Sub-Agent]
    F --> S[Synthesize Final Response]
    H --> S
    P --> S
    S --> U2[Response to User]
```

## Code Example
```python
from dataclasses import dataclass
from typing import Callable

@dataclass
class SubAgentResult:
    sub_agent: str
    content: str

def flight_search_sub_agent(request: str) -> SubAgentResult:
    # In production: its own scoped prompt, its own tools (fare APIs, schedules)
    return SubAgentResult("flight_search", "Found a nonstop flight, JFK->LHR, departing 8am, $612.")

def hotel_search_sub_agent(request: str) -> SubAgentResult:
    return SubAgentResult("hotel_search", "3-star hotel near city center available, $140/night.")

def policy_sub_agent(request: str) -> SubAgentResult:
    return SubAgentResult("policy", "This fare is refundable up to 24 hours before departure.")

ROUTES: dict[str, Callable[[str], SubAgentResult]] = {
    "flight": flight_search_sub_agent,
    "hotel": hotel_search_sub_agent,
    "policy": policy_sub_agent,
}

def classify_request(request: str) -> list[str]:
    """Toy router classifier; production systems use a trained or prompted classifier."""
    labels = []
    r = request.lower()
    if any(w in r for w in ["flight", "fly", "airline"]):
        labels.append("flight")
    if any(w in r for w in ["hotel", "stay", "room"]):
        labels.append("hotel")
    if any(w in r for w in ["refund", "cancel", "policy"]):
        labels.append("policy")
    return labels or ["flight"]  # default fallback

def orchestrate(request: str) -> str:
    labels = classify_request(request)
    results = [ROUTES[label](request) for label in labels]
    synthesis = " ".join(r.content for r in results)
    return synthesis

request = "I need a flight to London and want to know the refund policy in case plans change"
print(orchestrate(request))
```

## Common Pitfalls
- Decomposing prematurely, before a single agent's prompt or tool list has actually become a measured problem, adding coordination latency and failure surface for no real gain.
- Building an orchestrator with no fallback: if the classifier mislabels a request, it silently drops it instead of routing to a default or asking for clarification.
- Letting sub-agents drift out of sync on shared facts (e.g., the user's travel dates) because each sub-agent call re-derives context independently instead of receiving it from the orchestrator once.
- Skipping per-sub-agent evaluation harnesses, then debugging failures at the orchestrator level where the actual faulty component is hidden three layers down.

## Try It Yourself
Add a `synthesis` step that asks a "synthesizer" function to reconcile results from `flight_search_sub_agent` and `hotel_search_sub_agent` when both fire for the same request, checking that hotel check-in dates make sense relative to the flight's arrival date — a check that requires information from two sub-agents at once.

## Further Reading
- Anthropic's engineering blog on multi-agent orchestration patterns
- "Multi-Agent Systems: Algorithmic, Game-Theoretic, and Logical Foundations" by Shoham & Leyton-Brown (coordination overhead foundations)
- LangChain / LangGraph documentation on agent supervisor and router patterns

## Key Takeaways
- Decompose when tool-selection reliability degrades, sub-tasks need genuinely different context, or failure isolation matters.
- Keep a single agent when sub-tasks share context heavily or the task needs one continuous reasoning chain.
- An orchestrator/router pattern is the standard shape once decomposition is justified.
- Each sub-agent needs its own scoped evaluation, or failures become hard to localize.
