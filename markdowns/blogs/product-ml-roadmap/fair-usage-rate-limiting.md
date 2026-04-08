---
title: "Fair-Usage Rate Limiting and Anti-Abuse Design"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 17
---

# Fair-Usage Rate Limiting and Anti-Abuse Design

## Learning Objectives
- Learn how to design per-user/per-key quotas that balance fairness against legitimate burst usage
- Understand basic anomaly detection approaches for abusive traffic patterns
- Decide where to enforce limits: gateway layer vs. application layer

## Why This Matters
A recipe-sharing platform offers a public API so third-party apps can pull recipe data. Most partners make a handful of requests per minute. One partner's buggy integration starts polling every endpoint in a tight loop, degrading response times for everyone else sharing the same database connection pool. Without a deliberate rate-limiting and anti-abuse design, a single misbehaving client (malicious or just buggy) can silently take down service quality for every well-behaved one. Fair-usage policy is not an afterthought bolted onto a working API — it needs to be designed alongside the API itself.

## The Concept
Rate limiting has three interacting design decisions:

1. **Quota scope and shape**: per-API-key, per-user, or per-IP; a fixed quota (e.g., 1000 requests/hour) versus a token-bucket that allows bursts while capping sustained rate. Token buckets are generally preferred because real usage is bursty (a user loading a page fires several requests at once, then goes idle) — a naive fixed-window counter unfairly penalizes bursty-but-low-total usage and has edge effects at window boundaries.

2. **Enforcement layer**: 
   - **Gateway/edge layer** (API gateway, reverse proxy, CDN): cheap, catches abuse before it reaches application servers or the database, ideal for coarse-grained limits (per-IP, per-API-key). 
   - **Application layer**: needed for limits that depend on business logic the gateway doesn't know (e.g., "no more than 5 recipe uploads per day for unverified accounts," which requires checking account state). 
   
   Best practice is layering both: cheap coarse limits at the gateway to absorb the worst abuse cheaply, finer business-aware limits in the application.

3. **Anomaly detection**: beyond static quotas, flagging patterns that look abusive even within quota — e.g., a sudden 50x spike relative to a client's own historical baseline, or a pattern of requests hitting only expensive endpoints (search, image processing) while skipping cheap ones, suggesting scraping rather than organic use.

## Diagram
```mermaid
flowchart TD
    R[Incoming Request] --> G{Gateway: Coarse\nPer-Key/Per-IP Limit}
    G -->|Over limit| Block1[429 Too Many Requests]
    G -->|OK| A{Application: Business-Aware\nLimit e.g. daily upload cap}
    A -->|Over limit| Block2[429 with Retry-After]
    A -->|OK| P[Process Request]
    P --> M[Log Usage Metrics]
    M --> D{Anomaly Detector:\nspike vs. baseline?}
    D -->|Flagged| Alert[Flag for Review /\nTighten Limits Automatically]
    D -->|Normal| Done[Continue Serving Normally]
```

## Code Example
```python
import time
from dataclasses import dataclass, field
from collections import deque

@dataclass
class TokenBucket:
    capacity: float          # max burst size
    refill_rate: float       # tokens added per second
    tokens: float = field(default=0.0)
    last_refill: float = field(default_factory=time.time)

    def __post_init__(self):
        self.tokens = self.capacity

    def allow(self, cost: float = 1.0) -> bool:
        now = time.time()
        elapsed = now - self.last_refill
        self.tokens = min(self.capacity, self.tokens + elapsed * self.refill_rate)
        self.last_refill = now
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        return False

class RateLimiter:
    def __init__(self, capacity: float, refill_rate: float):
        self.capacity = capacity
        self.refill_rate = refill_rate
        self.buckets: dict[str, TokenBucket] = {}

    def check(self, key: str, cost: float = 1.0) -> bool:
        bucket = self.buckets.setdefault(key, TokenBucket(self.capacity, self.refill_rate))
        return bucket.allow(cost)

# Gateway-layer limiter: 20-request burst, sustained 5 requests/sec per API key
gateway_limiter = RateLimiter(capacity=20, refill_rate=5.0)

# Application-layer limiter: business rule, 5 recipe uploads/day for unverified accounts
class DailyUploadLimiter:
    def __init__(self, max_per_day: int):
        self.max_per_day = max_per_day
        self.counts: dict[str, list[float]] = {}

    def allow_upload(self, user_id: str, is_verified: bool) -> bool:
        if is_verified:
            return True
        now = time.time()
        history = self.counts.setdefault(user_id, [])
        cutoff = now - 86400
        history[:] = [t for t in history if t > cutoff]
        if len(history) >= self.max_per_day:
            return False
        history.append(now)
        return True

upload_limiter = DailyUploadLimiter(max_per_day=5)

# Simple anomaly detector: flag if request rate exceeds N times the client's own baseline
def is_anomalous(recent_rate: float, historical_baseline: float, multiplier: float = 10.0) -> bool:
    return historical_baseline > 0 and recent_rate > historical_baseline * multiplier

# --- Simulated usage ---
api_key = "partner_key_42"
for i in range(25):
    allowed = gateway_limiter.check(api_key)
    if not allowed:
        print(f"Request {i}: 429 rate limited at gateway")
        break
else:
    print("All 25 requests allowed within burst + refill capacity")

print("Upload allowed (unverified, 1st today)?", upload_limiter.allow_upload("u1", is_verified=False))
print("Anomalous traffic? (recent=120/min, baseline=5/min):", is_anomalous(120, 5))
```

## Common Pitfalls
- Using fixed time-window counters (e.g., "reset every hour on the hour") which allow a client to burst 2x quota by spending it at the very end of one window and the start of the next.
- Enforcing only at the application layer, letting abusive traffic consume database and compute resources before ever being rejected.
- Setting one global limit for all clients regardless of tier or historical behavior, which either under-serves legitimate high-volume partners or over-permits new/unverified accounts.
- Treating rate limiting as purely punitive (hard block) instead of also returning a clear `Retry-After` header and documentation, which turns a fixable integration bug into a support burden.

## Try It Yourself
Add a `tier` field to API keys (e.g., "free," "partner") that maps to different `TokenBucket` capacity/refill_rate pairs, and confirm a "partner" tier key can sustain a higher request rate than a "free" tier key using the same `RateLimiter` class.

## Further Reading
- Cloudflare's engineering blog on rate limiting algorithms (token bucket vs. sliding window comparisons)
- Stripe's API documentation on rate limits and idempotency (a widely cited real-world implementation reference)
- "Site Reliability Engineering" (Google, O'Reilly), chapters on handling overload and graceful degradation

## Key Takeaways
- Token-bucket algorithms handle legitimate burstiness better than fixed-window counters.
- Layer enforcement: coarse limits at the gateway to protect infrastructure cheaply, business-aware limits in the application.
- Anomaly detection relative to a client's own baseline catches abuse that stays technically within quota.
- Rejections should be actionable (clear status code, `Retry-After` header) rather than purely punitive.
