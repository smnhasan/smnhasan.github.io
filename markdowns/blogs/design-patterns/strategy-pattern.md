---
title: "The Strategy Pattern"
parent: "Design Patterns"
grand_parent: "Blog"
nav_order: 2
---

# The Strategy Pattern

## Learning Objectives
- Define the Strategy pattern and how it differs from simple conditional branching.
- Implement interchangeable algorithms behind a shared interface.
- Swap behavior at runtime without modifying the code that uses it.

## Why This Matters
Software frequently needs to pick between several ways of doing the same conceptual task: compressing a file with different algorithms, pricing an order with different discount rules, or routing a delivery with different optimization goals. Without a plan, these choices tend to pile up as `if/elif` blocks buried inside business logic, making the logic hard to test in isolation and hard to extend — every new option means editing a function that already works, risking regressions in the paths you didn't intend to touch. The Strategy pattern solves this by extracting each algorithm into its own object that implements a common interface, so the calling code depends only on that interface and never on which concrete algorithm is in play.

## The Pattern
Define an interface (in Python, typically an abstract base class or a `Protocol`) that declares the single operation every algorithm variant must support. Each concrete strategy implements that operation in its own class. A "context" object holds a reference to whichever strategy it was given — usually passed in through its constructor — and delegates the actual work to it rather than implementing the logic itself. Because the context only ever calls the shared interface method, strategies can be swapped freely, even at runtime, and new strategies can be added without changing the context at all.

## Diagram
```mermaid
classDiagram
    class DiscountStrategy {
        <<interface>>
        +apply(subtotal) float
    }
    class NoDiscount {
        +apply(subtotal) float
    }
    class PercentageOffDiscount {
        -percent: float
        +apply(subtotal) float
    }
    class BulkOrderDiscount {
        -threshold: float
        -flat_amount: float
        +apply(subtotal) float
    }
    class Checkout {
        -strategy: DiscountStrategy
        +total(subtotal) float
    }
    DiscountStrategy <|.. NoDiscount
    DiscountStrategy <|.. PercentageOffDiscount
    DiscountStrategy <|.. BulkOrderDiscount
    Checkout --> DiscountStrategy : uses
```

## Code Example
```python
from abc import ABC, abstractmethod


class DiscountStrategy(ABC):
    @abstractmethod
    def apply(self, subtotal: float) -> float:
        """Return the discount amount to subtract from the subtotal."""


class NoDiscount(DiscountStrategy):
    def apply(self, subtotal: float) -> float:
        return 0.0


class PercentageOffDiscount(DiscountStrategy):
    def __init__(self, percent: float):
        self.percent = percent

    def apply(self, subtotal: float) -> float:
        return subtotal * (self.percent / 100)


class BulkOrderDiscount(DiscountStrategy):
    def __init__(self, threshold: float, flat_amount: float):
        self.threshold = threshold
        self.flat_amount = flat_amount

    def apply(self, subtotal: float) -> float:
        return self.flat_amount if subtotal >= self.threshold else 0.0


class Checkout:
    def __init__(self, strategy: DiscountStrategy):
        self.strategy = strategy

    def total(self, subtotal: float) -> float:
        discount = self.strategy.apply(subtotal)
        return round(subtotal - discount, 2)

    def set_strategy(self, strategy: DiscountStrategy) -> None:
        # Strategies can be swapped at runtime.
        self.strategy = strategy


if __name__ == "__main__":
    order_subtotal = 250.0

    checkout = Checkout(NoDiscount())
    print("No discount:", checkout.total(order_subtotal))

    checkout.set_strategy(PercentageOffDiscount(percent=10))
    print("10% off:", checkout.total(order_subtotal))

    checkout.set_strategy(BulkOrderDiscount(threshold=200, flat_amount=30))
    print("Bulk discount:", checkout.total(order_subtotal))
```

## Common Pitfalls
- Introducing Strategy for algorithms that will never actually vary — a single `if` statement is fine when there are only ever two stable cases.
- Letting strategies reach back into the context's internal state instead of receiving everything they need as parameters, which recreates hidden coupling.
- Forgetting that Python's first-class functions often make a full class hierarchy unnecessary — a plain function or `functools.partial` can serve as a "strategy" for simple cases.
- Choosing the strategy inconsistently (e.g., different selection logic in different call sites), which reintroduces the branching the pattern was meant to remove.

## Try It Yourself
Add a `LoyaltyPointsDiscount` strategy that converts a `points` argument into a dollar discount, and swap it in without changing `Checkout` at all. Confirm `Checkout.total` required no edits.

## Further Reading
- Gamma, Helm, Johnson, Vlissides — *Design Patterns: Elements of Reusable Object-Oriented Software*, Strategy chapter.
- Refactoring.Guru — "Strategy" pattern guide.
- Python `typing.Protocol` documentation, for structural (duck-typed) strategy interfaces.

## Key Takeaways
- Strategy extracts an algorithm into its own object behind a shared interface.
- The context class depends only on the interface, never on concrete strategy classes.
- Strategies can be swapped at construction time or at runtime with no change to the caller.
- In Python, simple strategies can sometimes be plain functions instead of classes.
