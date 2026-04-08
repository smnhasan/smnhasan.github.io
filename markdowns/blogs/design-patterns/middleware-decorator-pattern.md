---
title: "Middleware for Cross-Cutting Concerns"
parent: "Design Patterns"
grand_parent: "Blog"
nav_order: 6
---

# Middleware for Cross-Cutting Concerns

## Learning Objectives
- Understand the middleware/chain-of-responsibility style used to wrap request handling.
- Implement a composable middleware chain in Python from scratch.
- Separate cross-cutting concerns (logging, auth, timing) from route-specific business logic.

## Why This Matters
Nearly every request-handling system needs the same handful of things done around *every* request: logging what happened, checking authentication, timing performance, catching unexpected errors. Sprinkling that logic inside each individual route handler duplicates it everywhere and couples unrelated concerns together — a handler for "get user profile" shouldn't also contain code for verifying a token. Middleware solves this by wrapping the core handler in a chain of independent layers, each responsible for exactly one concern, each able to run code before and after calling the next layer, without any layer knowing about the others' internals.

## The Pattern
A middleware is a function or object that receives a "next" callable (the rest of the chain) along with the current request. It does some work, decides whether to call `next`, and can inspect or modify the response after `next` returns. Middlewares are composed by wrapping the innermost handler with each one in turn, so the request flows inward through each layer and the response flows back outward through the same layers in reverse. This is a specialization of the Chain of Responsibility and Decorator patterns applied specifically to request/response pipelines: each layer decorates the behavior of the layer inside it.

## Diagram
```mermaid
sequenceDiagram
    participant Client
    participant Logging as LoggingMiddleware
    participant Auth as AuthMiddleware
    participant Timing as TimingMiddleware
    participant Handler as RouteHandler

    Client->>Logging: request
    Logging->>Auth: next(request)
    Auth->>Timing: next(request)
    Timing->>Handler: next(request)
    Handler-->>Timing: response
    Timing-->>Auth: response (+ duration logged)
    Auth-->>Logging: response
    Logging-->>Client: response (+ access logged)
```

## Code Example
```python
from dataclasses import dataclass, field
from typing import Callable
import time


@dataclass
class Request:
    path: str
    headers: dict = field(default_factory=dict)


@dataclass
class Response:
    status: int
    body: str


Handler = Callable[[Request], Response]


def logging_middleware(next_handler: Handler) -> Handler:
    def handler(request: Request) -> Response:
        response = next_handler(request)
        print(f"[log] {request.path} -> {response.status}")
        return response
    return handler


def auth_middleware(next_handler: Handler) -> Handler:
    def handler(request: Request) -> Response:
        token = request.headers.get("Authorization")
        if token != "valid-token":
            return Response(status=401, body="Unauthorized")
        return next_handler(request)
    return handler


def timing_middleware(next_handler: Handler) -> Handler:
    def handler(request: Request) -> Response:
        start = time.perf_counter()
        response = next_handler(request)
        elapsed_ms = (time.perf_counter() - start) * 1000
        print(f"[timing] {request.path} took {elapsed_ms:.2f}ms")
        return response
    return handler


def build_chain(handler: Handler, *middlewares: Callable[[Handler], Handler]) -> Handler:
    """Wrap `handler` with each middleware, outermost first in the argument list."""
    chain = handler
    for middleware in reversed(middlewares):
        chain = middleware(chain)
    return chain


# --- Route-specific business logic, unaware of logging/auth/timing ---

def get_profile_handler(request: Request) -> Response:
    return Response(status=200, body="{'name': 'user profile data'}")


if __name__ == "__main__":
    pipeline = build_chain(
        get_profile_handler,
        logging_middleware,
        auth_middleware,
        timing_middleware,
    )

    good_request = Request(path="/profile", headers={"Authorization": "valid-token"})
    bad_request = Request(path="/profile", headers={"Authorization": "wrong-token"})

    print(pipeline(good_request))
    print(pipeline(bad_request))
```

Running this prints logging and timing output around a successful request, and short-circuits to a 401 for the bad request without ever reaching `get_profile_handler` or the timing layer inside auth.

## Common Pitfalls
- Ordering middlewares carelessly: putting `auth_middleware` after `timing_middleware` means you time unauthorized requests as if they succeeded, and putting expensive logging before auth wastes work on requests that will be rejected anyway.
- Letting a middleware silently swallow exceptions from `next_handler`, hiding real failures from the layers (and logs) above it.
- Cramming route-specific business rules into a middleware because "it runs on every request anyway" — middleware should stay generic and reusable across routes.
- Forgetting that a middleware which never calls `next_handler` short-circuits the entire rest of the chain — sometimes intentional (auth failures), sometimes an accidental bug.
- Building an elaborate middleware framework for an application with one route and no cross-cutting concerns yet — a plain function is enough until the duplication actually shows up.

## Try It Yourself
Add an `error_handling_middleware` that catches exceptions raised by inner layers and converts them into a `Response(status=500, body="Internal Error")`. Place it as the outermost layer and confirm that an exception thrown inside `get_profile_handler` never crashes the whole chain.

## Further Reading
- Gamma, Helm, Johnson, Vlissides — *Design Patterns: Elements of Reusable Object-Oriented Software*, Chain of Responsibility and Decorator chapters.
- Refactoring.Guru — "Chain of Responsibility" and "Decorator" pattern guides.
- Express.js and ASGI/WSGI documentation on middleware — widely used real-world implementations of this exact composition idea.

## Key Takeaways
- Middleware wraps a core handler in independent layers, each handling one cross-cutting concern.
- Each layer decides whether and when to call the next layer, enabling short-circuiting (e.g., failed auth).
- This is Chain of Responsibility and Decorator applied specifically to request/response pipelines.
- Order matters: middlewares run outer-to-inner on the way in and inner-to-outer on the way out.
- Business logic in the innermost handler stays free of logging, auth, and timing concerns.
