---
title: "Factory Method with a Provider Registry"
parent: "Design Patterns"
grand_parent: "Blog"
nav_order: 1
---

# Factory Method with a Provider Registry

## Learning Objectives
- Understand the intent of the Factory Method pattern: deferring object creation to subclasses.
- Combine Factory Method with a lookup registry to eliminate `if/elif` provider-selection logic.
- Recognize when this combination makes adding new providers a one-line change.

## Why This Matters
Almost every non-trivial system eventually needs to support multiple interchangeable implementations of the same concept: several payment gateways, several shipping carriers, several export formats. The naive approach is a long chain of `if provider == "x": ... elif provider == "y": ...` scattered wherever an object of that family gets created. Every new provider means hunting down every one of those chains and editing them, which is slow and error-prone. Factory Method paired with a registry solves this by giving each provider its own class and its own creation logic, and centralizing the mapping from a key to a class in exactly one place.

## The Pattern
Define an abstract base class with one method — conventionally `create()` or `build()` — that each concrete subclass implements to produce a fully configured instance of the family. Then maintain a registry (usually a dictionary) that maps an identifier, often an enum or string, to the subclass responsible for it. Calling code never instantiates a concrete class directly and never branches on the identifier; it asks the registry for the right factory and calls the shared method. Adding a new provider means writing one new subclass and adding one registry entry — no existing code is touched.

## Diagram
```mermaid
classDiagram
    class ShippingLabelFactory {
        <<abstract>>
        +create(order) ShippingLabel
    }
    class GroundLabelFactory {
        +create(order) ShippingLabel
    }
    class AirLabelFactory {
        +create(order) ShippingLabel
    }
    class FreightLabelFactory {
        +create(order) ShippingLabel
    }
    class LabelFactoryRegistry {
        -_factories: dict
        +get(carrier) ShippingLabelFactory
    }
    ShippingLabelFactory <|-- GroundLabelFactory
    ShippingLabelFactory <|-- AirLabelFactory
    ShippingLabelFactory <|-- FreightLabelFactory
    LabelFactoryRegistry --> ShippingLabelFactory : looks up
```

## Code Example
```python
from abc import ABC, abstractmethod
from enum import Enum
from dataclasses import dataclass


class Carrier(Enum):
    GROUND = "ground"
    AIR = "air"
    FREIGHT = "freight"


@dataclass
class ShippingLabel:
    carrier: str
    tracking_id: str
    estimated_days: int


class ShippingLabelFactory(ABC):
    @abstractmethod
    def create(self, order_id: str) -> ShippingLabel:
        """Build a shipping label for the given order."""


class GroundLabelFactory(ShippingLabelFactory):
    def create(self, order_id: str) -> ShippingLabel:
        return ShippingLabel("ground", f"GRD-{order_id}", estimated_days=5)


class AirLabelFactory(ShippingLabelFactory):
    def create(self, order_id: str) -> ShippingLabel:
        return ShippingLabel("air", f"AIR-{order_id}", estimated_days=2)


class FreightLabelFactory(ShippingLabelFactory):
    def create(self, order_id: str) -> ShippingLabel:
        return ShippingLabel("freight", f"FRT-{order_id}", estimated_days=10)


class LabelFactoryRegistry:
    _factories: dict[Carrier, ShippingLabelFactory] = {
        Carrier.GROUND: GroundLabelFactory(),
        Carrier.AIR: AirLabelFactory(),
        Carrier.FREIGHT: FreightLabelFactory(),
    }

    @classmethod
    def get(cls, carrier: Carrier) -> ShippingLabelFactory:
        try:
            return cls._factories[carrier]
        except KeyError:
            raise ValueError(f"No factory registered for carrier: {carrier}")


def print_label(carrier: Carrier, order_id: str) -> None:
    factory = LabelFactoryRegistry.get(carrier)
    label = factory.create(order_id)
    print(f"[{label.carrier}] {label.tracking_id} — ETA {label.estimated_days}d")


if __name__ == "__main__":
    print_label(Carrier.GROUND, "1001")
    print_label(Carrier.AIR, "1002")
    print_label(Carrier.FREIGHT, "1003")
```

## Common Pitfalls
- Over-engineering a single-provider system: if there is exactly one implementation and no roadmap for a second, a plain function is simpler than a factory hierarchy.
- Letting the registry leak construction details (like network clients) into module import time — prefer lazy instantiation inside `get()` if factories are expensive to build.
- Forgetting to raise a clear error for unknown keys, which turns a typo into a confusing `KeyError` deep in the call stack.
- Duplicating the registry's mapping logic elsewhere (e.g., a second `if/elif` for validation) instead of reusing the registry as the single source of truth.

## Try It Yourself
Add a `Carrier.INTERNATIONAL` option with its own `InternationalLabelFactory`. Confirm the only files you touched were the new class definition and the registry dictionary — `print_label` and everything else should be untouched.

## Further Reading
- Gamma, Helm, Johnson, Vlissides — *Design Patterns: Elements of Reusable Object-Oriented Software* (the "Gang of Four" book), Factory Method chapter.
- Refactoring.Guru — "Factory Method" pattern guide.
- Martin Fowler — "Registry" pattern entry in *Patterns of Enterprise Application Architecture*.

## Key Takeaways
- Factory Method delegates the "how to build it" decision to a subclass per variant.
- A registry dictionary replaces branching logic with a single lookup.
- Adding a new provider becomes additive: one class, one registry line, zero edits elsewhere.
- This combination scales well as the number of provider variants grows over a project's lifetime.
