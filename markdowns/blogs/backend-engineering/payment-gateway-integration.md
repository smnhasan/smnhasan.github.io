---
title: "Integrating a Payment Gateway Safely"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 14
---

# Integrating a Payment Gateway Safely

## Learning Objectives
- Explain why the amount charged must always be computed server-side, never trusted from the client
- Implement webhook handling for asynchronous payment confirmation, including signature verification
- Use idempotency keys to make payment operations safe to retry

## Why This Matters
Payment integration is one of the few areas of backend engineering where a subtle bug has an immediate, quantifiable cost — a double charge, a free order, a lost sale from a webhook silently dropped. Payment gateways are built with this in mind and expose specific mechanisms — server-computed amounts, signed webhooks, idempotency keys — to make integrations safe by construction rather than by careful discipline alone. Understanding why each mechanism exists, not just how to call it, is what prevents a plausible-looking integration from having a very expensive gap in it.

## The Concept
Three mechanisms do most of the safety work in a payment integration:

**Never trust a client-supplied amount.** A checkout page might display "$42.00," but the actual charge must be computed and looked up server-side from the order's stored line items and current prices at charge time — never accepted as a number the client's request body happens to contain. Anyone can modify a client request; nobody should be able to modify what your server charges them.

**Webhooks for asynchronous confirmation.** Many payment methods don't confirm success synchronously within the original API call — bank transfers, certain card flows, and disputes/refunds all resolve later. The gateway calls your server back (a webhook) when the final state is known. Because that webhook endpoint is a public URL, it must verify the request actually came from the gateway using a cryptographic signature the gateway includes in the request headers, computed from a shared secret — otherwise anyone could POST a fake "payment succeeded" event.

**Idempotency keys for safe retries.** Network calls fail and get retried — by your own code, or by the client resubmitting a form. Without protection, retrying a charge request can charge the customer twice. An idempotency key is a client-generated unique identifier attached to a request; the gateway (or your own API, for operations you control) recognizes a repeated key and returns the original result instead of performing the operation again.

```mermaid
sequenceDiagram
    participant App as Music Platform API
    participant GW as Payment Gateway
    participant DB as Order Store

    App->>DB: look up subscription price server-side
    App->>GW: create charge (amount from DB, idempotency_key=order_id)
    GW-->>App: 202 pending
    Note over App,GW: charge resolves asynchronously
    GW->>App: POST /webhooks/payment (signed)
    App->>App: verify signature with shared secret
    App->>DB: mark subscription active
    App-->>GW: 200 OK
```

## Code Example
Consider a music-streaming platform charging for a monthly subscription upgrade.

```python
import hmac
import hashlib
import uuid

from fastapi import FastAPI, Request, HTTPException
from pydantic import BaseModel

app = FastAPI()
WEBHOOK_SECRET = b"replace-with-real-shared-secret-from-gateway-dashboard"


class UpgradeRequest(BaseModel):
    user_id: str
    plan: str  # e.g. "premium_monthly" — never a raw amount from the client


PLAN_PRICES_CENTS = {
    "premium_monthly": 999,
    "family_monthly": 1499,
}


def create_charge_with_gateway(amount_cents: int, currency: str, idempotency_key: str) -> dict:
    # Illustrative — a real integration calls the gateway's SDK/HTTP API here,
    # passing idempotency_key as a request header so a retried call is safe.
    return {"charge_id": "ch_example123", "status": "pending"}


@app.post("/subscriptions/upgrade")
def upgrade_subscription(payload: UpgradeRequest):
    if payload.plan not in PLAN_PRICES_CENTS:
        raise HTTPException(status_code=400, detail="unknown plan")

    # The amount is looked up server-side from a trusted price table —
    # the client only ever names *which* plan, never *how much*.
    amount_cents = PLAN_PRICES_CENTS[payload.plan]

    # Deterministic idempotency key: retrying this exact upgrade attempt
    # (same user, same plan, same request) must not double-charge.
    idempotency_key = f"upgrade:{payload.user_id}:{payload.plan}"

    charge = create_charge_with_gateway(amount_cents, "usd", idempotency_key)
    # ... persist a pending order row keyed by charge["charge_id"]
    return {"status": "pending", "charge_id": charge["charge_id"]}


def verify_webhook_signature(raw_body: bytes, signature_header: str) -> bool:
    expected = hmac.new(WEBHOOK_SECRET, raw_body, hashlib.sha256).hexdigest()
    # Constant-time comparison prevents timing attacks on the signature check.
    return hmac.compare_digest(expected, signature_header)


@app.post("/webhooks/payment")
async def payment_webhook(request: Request):
    raw_body = await request.body()
    signature = request.headers.get("X-Gateway-Signature", "")

    if not verify_webhook_signature(raw_body, signature):
        raise HTTPException(status_code=401, detail="invalid signature")

    event = await request.json()
    event_id = event["id"]

    # Webhooks can be delivered more than once for the same event — dedupe
    # by event_id before applying any state change (idempotent handling).
    if already_processed(event_id):
        return {"status": "already processed"}

    if event["type"] == "charge.succeeded":
        activate_subscription(event["data"]["charge_id"])
    elif event["type"] == "charge.failed":
        mark_upgrade_failed(event["data"]["charge_id"])

    mark_processed(event_id)
    return {"status": "ok"}


def already_processed(event_id: str) -> bool: ...
def mark_processed(event_id: str) -> None: ...
def activate_subscription(charge_id: str) -> None: ...
def mark_upgrade_failed(charge_id: str) -> None: ...
```

## Common Pitfalls
- Accepting an `amount` field from the client request and passing it straight to the gateway — always derive the amount from server-side, trusted data.
- Skipping webhook signature verification, or verifying it against the parsed JSON body instead of the exact raw bytes the signature was computed over (re-serializing JSON can change byte-for-byte formatting and break verification).
- Treating a webhook as guaranteed to arrive exactly once — gateways document at-least-once delivery, so handlers must dedupe by event ID.
- Forgetting idempotency keys on retried requests, allowing a network timeout followed by an automatic retry to create two separate charges.
- Marking an order complete synchronously at API-call time for payment methods that actually confirm asynchronously via webhook, creating a window where the UI claims success before the charge is truly settled.

## Try It Yourself
Add a `charge.refunded` webhook event handler that reverses `activate_subscription`, and make sure it's protected by the same signature verification and event-ID deduplication as the existing handlers — no special-casing a "trusted" event type.

## Further Reading
- Stripe documentation, "Webhooks" and "Idempotent Requests" (widely used as the reference design for this pattern, even outside Stripe specifically)
- OWASP, "REST Security Cheat Sheet" (relevant sections on webhook and signature verification)
- PCI Security Standards Council, "PCI DSS Quick Reference Guide" (why raw card data and amounts need careful handling)

## Key Takeaways
- Always compute the charge amount server-side from trusted data; never trust a client-supplied amount.
- Verify webhook signatures against the raw request body using a constant-time comparison, and treat webhook delivery as at-least-once, requiring deduplication.
- Attach idempotency keys to payment operations so retries — automatic or accidental — cannot cause duplicate charges.
- Treat asynchronous confirmation as the source of truth for payment state; don't mark something paid until the gateway has actually confirmed it.
