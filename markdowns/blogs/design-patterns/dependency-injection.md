---
title: "Dependency Injection"
parent: "Design Patterns"
grand_parent: "Blog"
nav_order: 4
---

# Dependency Injection

## Learning Objectives
- Explain the difference between a class constructing its own dependencies and having them supplied from outside.
- Implement manual constructor injection in Python without any framework.
- Understand why dependency injection is a primary tool for making code testable.

## Why This Matters
When a class builds its own dependencies internally — instantiating a database client, an HTTP client, or a file reader directly inside its methods or `__init__` — it becomes tightly coupled to one specific implementation of that dependency. That makes the class hard to test (you cannot easily test order-total logic without a real database), hard to reuse in a different context (what if you need the same logic against a different data store in another deployment), and hard to change later (swapping libraries means editing every place the old one was constructed). Dependency Injection inverts this: a component declares what it needs, and something outside the component — a caller, a factory, or a DI framework — decides which concrete implementation to hand it.

## The Pattern
Instead of a class calling `SomeConcreteThing()` inside itself, the class accepts an already-constructed collaborator as a constructor (or method) parameter, typically typed against an abstract interface rather than a concrete class. The caller is responsible for building the concrete implementation and "injecting" it. This is often called "constructor injection" when done through `__init__`, as opposed to "setter injection" (via a method) or full framework-managed injection (where a container wires everything together based on configuration). The core idea is always the same: construction and use are separated, so use can be tested against any conforming implementation, including a fake one.

## Diagram
```mermaid
classDiagram
    class InventoryChecker {
        <<interface>>
        +is_in_stock(sku) bool
    }
    class WarehouseInventoryChecker {
        +is_in_stock(sku) bool
    }
    class FakeInventoryChecker {
        +is_in_stock(sku) bool
    }
    class OrderService {
        -inventory: InventoryChecker
        +place_order(sku, qty)
    }
    InventoryChecker <|.. WarehouseInventoryChecker
    InventoryChecker <|.. FakeInventoryChecker
    OrderService --> InventoryChecker : depends on (injected)
```

## Code Example
```python
from abc import ABC, abstractmethod


class InventoryChecker(ABC):
    @abstractmethod
    def is_in_stock(self, sku: str, quantity: int) -> bool:
        """Return whether the requested quantity is available."""


class WarehouseInventoryChecker(InventoryChecker):
    """Talks to a real warehouse system in production."""

    def __init__(self, warehouse_client):
        self._client = warehouse_client

    def is_in_stock(self, sku: str, quantity: int) -> bool:
        available = self._client.get_stock_level(sku)
        return available >= quantity


class OrderService:
    """Depends only on the InventoryChecker interface, not on how
    stock is actually determined."""

    def __init__(self, inventory: InventoryChecker):
        self._inventory = inventory  # injected, not constructed here

    def place_order(self, sku: str, quantity: int) -> str:
        if not self._inventory.is_in_stock(sku, quantity):
            return f"REJECTED: {sku} insufficient stock"
        return f"CONFIRMED: {quantity}x {sku}"


# --- Production wiring: the caller decides the concrete implementation ---

class RealWarehouseClient:
    def get_stock_level(self, sku: str) -> int:
        # In real life this would call an API, a database, etc.
        stock = {"WIDGET-1": 50, "GADGET-9": 0}
        return stock.get(sku, 0)


def build_production_order_service() -> OrderService:
    checker = WarehouseInventoryChecker(RealWarehouseClient())
    return OrderService(checker)


# --- Test wiring: a fake implementation, no real warehouse needed ---

class FakeInventoryChecker(InventoryChecker):
    def __init__(self, always_in_stock: bool):
        self._always_in_stock = always_in_stock

    def is_in_stock(self, sku: str, quantity: int) -> bool:
        return self._always_in_stock


def test_order_is_confirmed_when_stock_available():
    service = OrderService(FakeInventoryChecker(always_in_stock=True))
    result = service.place_order("WIDGET-1", 5)
    assert result == "CONFIRMED: 5x WIDGET-1"


def test_order_is_rejected_when_stock_unavailable():
    service = OrderService(FakeInventoryChecker(always_in_stock=False))
    result = service.place_order("GADGET-9", 1)
    assert result.startswith("REJECTED")


if __name__ == "__main__":
    service = build_production_order_service()
    print(service.place_order("WIDGET-1", 5))
    print(service.place_order("GADGET-9", 1))

    test_order_is_confirmed_when_stock_available()
    test_order_is_rejected_when_stock_unavailable()
    print("All tests passed.")
```

## Common Pitfalls
- Injecting so many dependencies into one constructor that it becomes a warning sign of a class doing too much — consider splitting the class instead of just accepting the long parameter list.
- Depending on concrete classes instead of interfaces/abstractions in the injected parameter's type, which quietly defeats the purpose (you can no longer substitute a fake).
- Reaching for a full DI framework/container for a small script — manual constructor injection is often all that's needed, and a container adds real complexity.
- Injecting a dependency but still having the class reach around it to construct something else internally, leaving a hidden untestable seam.

## Try It Yourself
Add a `NotifyingOrderService` that wraps `OrderService` and also takes an injected `notifier` dependency (e.g., something with a `notify(message: str)` method), calling it after every confirmed order. Write a fake notifier and a test proving it was called exactly once per confirmed order.

## Further Reading
- Martin Fowler — "Inversion of Control Containers and the Dependency Injection pattern" (the essay that popularized the term).
- Refactoring.Guru — the SOLID principles overview, particularly the Dependency Inversion Principle, which underlies this pattern.
- Mark Seemann — *Dependency Injection Principles, Practices, and Patterns*.

## Key Takeaways
- Dependency Injection separates *deciding which implementation to use* from *using it*.
- Constructor injection is the simplest form: pass collaborators in via `__init__`, typed against an interface.
- The biggest payoff is testability — fakes and stubs can be substituted with zero changes to the class under test.
- A framework isn't required; manual injection is often the right amount of machinery.
