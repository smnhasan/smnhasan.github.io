---
title: "Building a Multi-Provider LLM Abstraction Layer"
parent: "AI & LLM Engineering"
grand_parent: "Blog"
nav_order: 1
---

# Building a Multi-Provider LLM Abstraction Layer

## Learning Objectives
- Understand why application code should never call a vendor SDK directly.
- Learn the factory/builder pattern for selecting an LLM backend at runtime.
- See how a shared interface simplifies swapping or A/B testing models.

## Why This Matters
Most products that use LLMs eventually want to use more than one model provider — for cost, latency, quality, or redundancy reasons. If every feature calls a specific vendor's SDK directly, switching providers means touching dozens of call sites, and running two providers side by side becomes a maze of `if provider == "x"` branches. A thin abstraction layer solves this once, centrally, so the rest of the codebase only ever talks to your own interface.

## The Concept
The core idea is a **façade**: define one internal client interface (e.g. `generate(messages, model, **kwargs) -> Response`) that every part of your application depends on. Behind that interface, a **factory function** takes a provider name or model identifier and returns a concrete adapter that translates your generic request into that provider's SDK calls and translates the response back into your generic `Response` type. Application code never imports `provider_a_sdk` or `provider_b_sdk` — it imports your abstraction package and asks for "a client for this model."

This buys you three things: (1) new providers are added by writing one adapter, not editing call sites; (2) you can enforce cross-cutting policy (retries, timeouts, logging, cost tracking) in one place; (3) tests can inject a fake adapter without mocking a third-party library.

## Diagram
```mermaid
flowchart TD
    A[Application code] --> B[LLMClient interface]
    B --> C{Factory: get_client(model)}
    C -->|model starts with 'gpt'| D[OpenAIAdapter]
    C -->|model starts with 'claude'| E[AnthropicAdapter]
    C -->|model starts with 'gemini'| F[GoogleAdapter]
    D --> G[(Provider A API)]
    E --> H[(Provider B API)]
    F --> I[(Provider C API)]
```

## Code Example
```python
from dataclasses import dataclass
from typing import Protocol


@dataclass
class ChatResponse:
    text: str
    input_tokens: int
    output_tokens: int
    raw: dict


class LLMAdapter(Protocol):
    def generate(self, messages: list[dict], **kwargs) -> ChatResponse: ...


class OpenAIAdapter:
    def __init__(self, client):
        self._client = client  # vendor SDK instance, injected

    def generate(self, messages, **kwargs) -> ChatResponse:
        result = self._client.chat.completions.create(
            model=kwargs.get("model", "gpt-4.1"),
            messages=messages,
        )
        choice = result.choices[0].message
        return ChatResponse(
            text=choice.content,
            input_tokens=result.usage.prompt_tokens,
            output_tokens=result.usage.completion_tokens,
            raw=result.model_dump(),
        )


class AnthropicAdapter:
    def __init__(self, client):
        self._client = client

    def generate(self, messages, **kwargs) -> ChatResponse:
        result = self._client.messages.create(
            model=kwargs.get("model", "claude-sonnet"),
            messages=messages,
            max_tokens=kwargs.get("max_tokens", 1024),
        )
        return ChatResponse(
            text=result.content[0].text,
            input_tokens=result.usage.input_tokens,
            output_tokens=result.usage.output_tokens,
            raw=result.model_dump(),
        )


_REGISTRY = {
    "openai": OpenAIAdapter,
    "anthropic": AnthropicAdapter,
}


def get_client(provider: str, raw_sdk_client) -> LLMAdapter:
    """Factory: returns a generic adapter for the requested provider."""
    if provider not in _REGISTRY:
        raise ValueError(f"Unsupported provider: {provider}")
    return _REGISTRY[provider](raw_sdk_client)


# Application code only ever sees the generic interface:
def summarize_ticket(client: LLMAdapter, ticket_text: str) -> str:
    messages = [
        {"role": "system", "content": "Summarize the support ticket in one sentence."},
        {"role": "user", "content": ticket_text},
    ]
    return client.generate(messages).text
```

## Common Pitfalls
- Leaking provider-specific parameters (e.g. `top_p` quirks) through the generic interface instead of normalizing them.
- Forgetting to normalize error types — a `RateLimitError` from one SDK should map to the same internal exception as another provider's equivalent.
- Building the abstraction too early for a single-provider product, adding complexity with no payoff.
- Not versioning the adapter interface, so adding a new field (like tool-call support) breaks every existing adapter at once.

## Try It Yourself
Add a third adapter (e.g. `LocalModelAdapter` for a self-hosted inference server) to the registry above, and write a small script that runs the same `summarize_ticket` call against two different providers and prints both outputs side by side.

## Further Reading
- OpenAI API reference documentation (platform.openai.com/docs)
- Anthropic API reference documentation (docs.anthropic.com)
- "Design Patterns: Elements of Reusable Object-Oriented Software" (Gamma, Helm, Johnson, Vlissides) — the Factory Method and Adapter patterns

## Key Takeaways
- A single internal interface decouples application logic from any one vendor's SDK.
- A factory function keyed by provider/model name centralizes routing decisions.
- Cross-cutting concerns (retries, logging, cost tracking) belong in the adapter layer, not scattered in callers.
- This pattern pays off once you have two or more providers, or plan to.
