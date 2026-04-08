---
title: "Throttling Concurrent Calls with Semaphores"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 16
---

# Throttling Concurrent Calls with Semaphores

## Learning Objectives
- Explain why unbounded concurrent calls to a downstream dependency are dangerous even when your own service can handle the load
- Use `asyncio.Semaphore` to cap in-flight calls to a specific external dependency
- Design one semaphore per dependency rather than one global limit, and reason about sizing it

## Why This Matters
Async code makes it easy to fire off hundreds of concurrent calls to an external API with almost no extra code — just gather a list of coroutines and await them together. The trap is that "easy for your code to issue" does not mean "safe for the other side to receive." A downstream dependency — a partner airline's search API, a third-party rate-limited service, a legacy system with a small connection limit — can be overwhelmed or start rejecting requests long before your own service breaks a sweat. A semaphore caps how many calls to a given dependency are in flight at once, protecting that dependency (and your own error budget) without limiting how many requests your service can otherwise process concurrently.

## The Concept
`asyncio.Semaphore(n)` is a counter initialized to `n`; each `async with semaphore:` block decrements the counter on entry and increments it on exit, blocking (without consuming a thread — just suspending the coroutine) whenever the counter would go below zero. The effect is a hard ceiling of `n` concurrent holders at any moment, with everyone else queued in arrival order, released automatically as slots free up.

The important design choice is scope: a **single global semaphore** shared across every external call in the service conflates unrelated dependencies, so a burst of calls to a fast, robust dependency can starve slots needed for calls to a fragile one. **One semaphore per external dependency** — sized to what that specific dependency can actually sustain — lets each downstream service be protected according to its own real capacity, independent of how busy other dependencies happen to be at the same moment.

```mermaid
flowchart LR
    subgraph App["Flight Search Aggregator"]
        R1[Search Request 1] --> SA["Semaphore: Airline A (max 5)"]
        R2[Search Request 2] --> SA
        R3[Search Request 3] --> SA
        R1b[Search Request 1] --> SB["Semaphore: Airline B (max 20)"]
        R2b[Search Request 2] --> SB
    end
    SA --> AA[Airline A API]
    SB --> AB[Airline B API]
```

## Code Example
Consider a flight-booking metasearch engine that queries several airline partner APIs concurrently for every user search. One partner's API is known to throttle aggressively above five concurrent connections; another comfortably handles twenty.

```python
import asyncio

import httpx

# One semaphore per external dependency, sized to what *that* dependency
# can actually sustain — not a single shared limit across all of them.
_AIRLINE_SEMAPHORES = {
    "airline_a": asyncio.Semaphore(5),
    "airline_b": asyncio.Semaphore(20),
}

_client = httpx.AsyncClient(timeout=8.0)


async def search_airline(airline: str, origin: str, destination: str, date: str) -> list[dict]:
    semaphore = _AIRLINE_SEMAPHORES[airline]
    async with semaphore:
        # Only up to the configured limit of these calls run concurrently
        # for this specific airline, regardless of how many searches are
        # in flight for other airlines at the same moment.
        resp = await _client.get(
            f"https://{airline}.partner-api.example/search",
            params={"from": origin, "to": destination, "date": date},
        )
        resp.raise_for_status()
        return resp.json()["flights"]


async def search_all_airlines(origin: str, destination: str, date: str) -> list[dict]:
    tasks = [
        search_airline(airline, origin, destination, date)
        for airline in _AIRLINE_SEMAPHORES
    ]
    # Even though many user searches might call this concurrently, each
    # airline's own semaphore keeps that airline's total load bounded.
    results = await asyncio.gather(*tasks, return_exceptions=True)

    flights = []
    for airline, result in zip(_AIRLINE_SEMAPHORES, results):
        if isinstance(result, Exception):
            print(f"search failed for {airline}: {result}")
            continue
        flights.extend(result)
    return flights
```

Sizing each semaphore is a judgment call informed by the dependency's documented rate limits, its own infrastructure capacity, and empirical testing — starting conservatively and raising the limit only after confirming the dependency handles it cleanly:

```python
# A dependency with a documented "10 requests/second sustained" limit and
# typical response times around 400ms supports roughly 10 * 0.4 = 4
# concurrent in-flight requests to stay within that rate on average —
# rounding down for safety margin rather than up.
_AIRLINE_SEMAPHORES["airline_a"] = asyncio.Semaphore(4)
```

## Common Pitfalls
- Using one global semaphore for every external call, so a slow or bursty dependency starves capacity meant for an unrelated, healthy one.
- Sizing the semaphore based on what your own service can handle rather than what the downstream dependency can handle — the whole point is protecting the other side.
- Forgetting that `asyncio.Semaphore` only limits concurrency within a single process; a service running many replicas needs either a per-replica limit divided accordingly, or a shared, distributed limiter (e.g. Redis-based) for a true global cap.
- Wrapping the semaphore around too little of the critical section — if the semaphore is released before the actual network call starts (e.g. only around request construction), it provides no real protection.
- Not combining throttling with timeouts and retries — a semaphore prevents overload but doesn't help a caller that's stuck waiting on a dependency that's already unhealthy.

## Try It Yourself
Add a per-dependency timeout to `search_airline` using `asyncio.wait_for`, so a single slow airline API can't hold its semaphore slot (and therefore block queued callers) indefinitely, and confirm that a timeout on one airline doesn't affect the others' searches.

## Further Reading
- `asyncio` official documentation, "Synchronization Primitives" (`Semaphore`, `BoundedSemaphore`)
- Michael Nygard, *Release It!* — the chapters on bulkheads and the broader pattern of isolating failure domains between dependencies
- Your chosen HTTP client library's documentation on connection pool limits, which interact with semaphore-based throttling

## Key Takeaways
- A semaphore caps concurrent in-flight calls to a specific resource without limiting your service's overall concurrency.
- Use one semaphore per external dependency, sized to what that dependency can sustain — not one shared limit across everything.
- `asyncio.Semaphore` only bounds concurrency within a single process; multi-replica deployments need a distributed limiter for a true global cap.
- Throttling protects downstream dependencies from overload; pair it with timeouts so an unhealthy dependency can't stall queued callers indefinitely.
