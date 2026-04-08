---
title: "Reliable Structured Output Extraction from LLMs"
parent: "AI & LLM Engineering"
grand_parent: "Blog"
nav_order: 3
---

# Reliable Structured Output Extraction from LLMs

## Learning Objectives
- Learn strategies for getting valid JSON/typed output from an LLM consistently.
- Handle models that emit extra "thinking" or reasoning text around the answer.
- Build a robust parse-and-validate pipeline with retry-on-failure.

## Why This Matters
A recipe-recommendation assistant that needs to return `{"title": str, "ingredients": list[str], "minutes": int}` is useless if the model sometimes wraps that JSON in a friendly sentence, or a reasoning model emits a paragraph of "let me think through this" before the answer. Production systems need a deterministic path from raw model text to a validated Python object, with graceful handling of the messy cases.

## The Concept
There are three complementary layers to reliable structured output. First, **prompt design**: tell the model exactly what schema to produce and, when the provider supports it, use a native structured-output or JSON-mode feature so the model is constrained at generation time rather than merely asked nicely. Second, **extraction**: some models — especially ones that expose a reasoning/thinking phase — will emit narrative text before or after the JSON payload; your code must locate and isolate the actual structured block rather than assuming the whole response is parseable. Third, **validation and retry**: parse the extracted text with a schema validator (e.g. Pydantic), and if it fails, send a short corrective follow-up ("your last response was not valid JSON matching the schema, here is the error, please resend") rather than crashing.

## Diagram
```mermaid
sequenceDiagram
    participant App
    participant LLM
    App->>LLM: Prompt with schema + "respond with JSON only"
    LLM-->>App: Raw text (may include reasoning preamble)
    App->>App: Strip reasoning tags / extract JSON block
    App->>App: Validate against schema
    alt Valid
        App->>App: Return typed object
    else Invalid
        App->>LLM: Retry with error message appended
        LLM-->>App: Corrected response
        App->>App: Validate again
    end
```

## Code Example
```python
import json
import re
from pydantic import BaseModel, ValidationError


class Recipe(BaseModel):
    title: str
    ingredients: list[str]
    minutes: int


def strip_reasoning(raw_text: str) -> str:
    """Remove a model's visible reasoning/thinking block before parsing.

    Many reasoning-capable models wrap deliberation in tags like
    <thinking>...</thinking> or emit it before a final answer marker.
    """
    # Remove explicit thinking tags if present.
    cleaned = re.sub(r"<thinking>.*?</thinking>", "", raw_text, flags=re.DOTALL)
    # Isolate the first {...} or [...] block, which is almost always
    # the actual structured payload once narrative text is stripped.
    match = re.search(r"(\{.*\}|\[.*\])", cleaned, flags=re.DOTALL)
    return match.group(1) if match else cleaned.strip()


def extract_recipe(llm_client, dish_request: str, max_retries: int = 2) -> Recipe:
    schema_hint = (
        "Respond with ONLY a JSON object matching this shape, no prose: "
        '{"title": string, "ingredients": [string], "minutes": integer}'
    )
    messages = [
        {"role": "system", "content": schema_hint},
        {"role": "user", "content": f"Suggest a recipe for: {dish_request}"},
    ]

    last_error = None
    for attempt in range(max_retries + 1):
        response = llm_client.generate(messages)
        candidate = strip_reasoning(response.text)
        try:
            data = json.loads(candidate)
            return Recipe(**data)
        except (json.JSONDecodeError, ValidationError) as exc:
            last_error = exc
            messages.append({"role": "assistant", "content": response.text})
            messages.append({
                "role": "user",
                "content": (
                    f"That response could not be parsed: {exc}. "
                    "Resend ONLY the corrected JSON object, no other text."
                ),
            })

    raise ValueError(f"Failed to extract valid Recipe after retries: {last_error}")
```

## Common Pitfalls
- Assuming `json.loads(response.text)` will always succeed just because the prompt asked for JSON.
- Not stripping reasoning/thinking preambles before parsing, causing silent failures on reasoning models.
- Retrying with the exact same prompt instead of including the validation error, so the model repeats the same mistake.
- Skipping schema validation entirely and trusting that "it looked like JSON" means the fields and types are correct.
- Infinite retry loops with no cap, burning cost and latency on a model that fundamentally cannot produce the schema.

## Try It Yourself
Extend `Recipe` with a required `difficulty: Literal["easy", "medium", "hard"]` field, and test `extract_recipe` against a mocked LLM client that first returns invalid output (missing the field) and then a corrected response on retry.

## Further Reading
- OpenAI "Structured Outputs" guide (platform.openai.com/docs/guides/structured-outputs)
- Anthropic documentation on tool use / JSON output patterns (docs.anthropic.com)
- Pydantic documentation on validation and error handling (docs.pydantic.dev)

## Key Takeaways
- Constrain generation with native structured-output features when a provider offers them.
- Always separate "extraction" (finding the payload) from "validation" (checking its shape).
- Strip reasoning/thinking text before attempting to parse JSON.
- Retry with the specific validation error included, and cap retries to avoid runaway cost.
