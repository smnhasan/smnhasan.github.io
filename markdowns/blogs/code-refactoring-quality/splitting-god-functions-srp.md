---
title: "Splitting God Functions: The Single Responsibility Principle in Practice"
parent: "Code Refactoring & Quality"
grand_parent: "Blog"
nav_order: 1
---

# Splitting God Functions: The Single Responsibility Principle in Practice

## Learning Objectives
- Recognize a "god function" that has quietly accumulated multiple responsibilities
- Apply the Single Responsibility Principle (SRP) to decompose it into focused units
- Understand how separating concerns improves testability and reduces regression risk
- Practice rewriting a bloated function into a small pipeline of single-purpose functions

## Why This Matters
Functions tend to grow by accretion: someone adds validation "just this once," then a log line, then a small formatting tweak, and a few months later a single function is doing five unrelated jobs. Each new feature request forces a change to the same sprawling block of code, which means every change carries the risk of breaking something unrelated to what you're actually working on. The Single Responsibility Principle — a function or class should have one reason to change — is one of the most reliable levers for making a codebase easier to reason about and safer to modify.

## The Concept
SRP does not mean "functions must be short." It means each unit of code should own exactly one concern, so that a change to *that* concern is the only thing that forces the unit to change. In practice, five concerns commonly get tangled together in one function:

1. **Business logic** — the actual computation or decision-making
2. **Validation** — checking that inputs are well-formed
3. **Formatting** — shaping data for presentation or output
4. **Logging/observability** — recording what happened
5. **Output-shape enforcement** — guaranteeing the return value matches a contract

When these live in one function, testing the business logic requires also satisfying the validation rules, tolerating log side effects, and matching the exact output shape — even though you only wanted to test the math. Splitting them lets each concern be tested, changed, and reasoned about independently.

## Diagram

```mermaid
flowchart TD
    subgraph Before["Before: one function, five jobs"]
        A[compile_shipment_report] --> A
    end
    subgraph After["After: focused pipeline"]
        B[validate_shipment_input] --> C[compute_shipment_totals]
        C --> D[format_shipment_report]
        D --> E[enforce_report_schema]
    end
```

## Code Example

**Before** — one function doing validation, business logic, formatting, logging, and shape enforcement:

```python
import logging

logger = logging.getLogger(__name__)

def compile_shipment_report(shipment: dict) -> dict:
    # 1. validation
    if "items" not in shipment or not shipment["items"]:
        raise ValueError("shipment must contain at least one item")
    for item in shipment["items"]:
        if item.get("quantity", 0) <= 0:
            raise ValueError(f"invalid quantity for item {item.get('sku')}")

    # 2. business logic
    subtotal = sum(i["quantity"] * i["unit_price"] for i in shipment["items"])
    tax = round(subtotal * 0.07, 2)
    total = round(subtotal + tax, 2)

    # 3. formatting
    lines = [f"{i['sku']}: {i['quantity']} x ${i['unit_price']:.2f}" for i in shipment["items"]]
    report_text = "\n".join(lines) + f"\nSubtotal: ${subtotal:.2f}\nTax: ${tax:.2f}\nTotal: ${total:.2f}"

    # 4. logging
    logger.info("compiled shipment report for %s items, total=%.2f", len(shipment["items"]), total)

    # 5. output-shape enforcement
    result = {"text": report_text, "total": total, "currency": "USD"}
    if not isinstance(result["total"], float):
        raise TypeError("total must be a float")
    return result
```

**After** — split into single-purpose functions, each independently testable:

```python
import logging

logger = logging.getLogger(__name__)

def validate_shipment_input(shipment: dict) -> None:
    if "items" not in shipment or not shipment["items"]:
        raise ValueError("shipment must contain at least one item")
    for item in shipment["items"]:
        if item.get("quantity", 0) <= 0:
            raise ValueError(f"invalid quantity for item {item.get('sku')}")

def compute_shipment_totals(shipment: dict) -> dict:
    subtotal = sum(i["quantity"] * i["unit_price"] for i in shipment["items"])
    tax = round(subtotal * 0.07, 2)
    return {"subtotal": subtotal, "tax": tax, "total": round(subtotal + tax, 2)}

def format_shipment_report(shipment: dict, totals: dict) -> str:
    lines = [f"{i['sku']}: {i['quantity']} x ${i['unit_price']:.2f}" for i in shipment["items"]]
    lines.append(f"Subtotal: ${totals['subtotal']:.2f}")
    lines.append(f"Tax: ${totals['tax']:.2f}")
    lines.append(f"Total: ${totals['total']:.2f}")
    return "\n".join(lines)

def enforce_report_schema(result: dict) -> dict:
    if not isinstance(result["total"], float):
        raise TypeError("total must be a float")
    return result

def compile_shipment_report(shipment: dict) -> dict:
    validate_shipment_input(shipment)
    totals = compute_shipment_totals(shipment)
    text = format_shipment_report(shipment, totals)
    logger.info("compiled shipment report for %s items, total=%.2f", len(shipment["items"]), totals["total"])
    return enforce_report_schema({"text": text, "total": totals["total"], "currency": "USD"})
```

Now `compute_shipment_totals` can be unit tested with plain dictionaries and no logging or schema concerns in the way, and a formatting change no longer risks touching the tax calculation.

## Common Pitfalls
- Splitting purely by line count rather than by concern, producing several functions that are still tangled
- Leaving shared mutable state between the split functions, which reintroduces coupling through the back door
- Over-fragmenting trivial one-line operations into their own functions, adding indirection without clarity
- Forgetting to update or add tests for each new unit — splitting without testing wastes the opportunity
- Renaming the top-level function's signature in the process, breaking callers unnecessarily

## Try It Yourself
Take a function you own that mixes at least three of validation, computation, formatting, and logging. List each responsibility on paper, then extract each into its own function with a name that describes only that responsibility. Write one focused unit test per extracted function before wiring them back together.

## Further Reading
- Martin Fowler, *Refactoring: Improving the Design of Existing Code*
- Robert C. Martin, *Clean Code* (chapter on functions)
- Sandi Metz, *Practical Object-Oriented Design in Ruby* (SRP applies equally outside Ruby)

## Key Takeaways
- A god function usually hides several independent responsibilities that each deserve their own unit
- Validation, business logic, formatting, logging, and output-shape checks are common concerns to separate
- Splitting by concern — not by arbitrary line count — makes each piece independently testable
- The refactor should preserve the original function's public behavior and signature for callers
