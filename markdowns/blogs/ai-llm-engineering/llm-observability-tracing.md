---
title: "Why LLM Applications Need Dedicated Observability, Not Just APM"
parent: "AI & LLM Engineering"
grand_parent: "Blog"
nav_order: 8
---

# Why LLM Applications Need Dedicated Observability, Not Just APM

## Learning Objectives
- Understand the gap between general-purpose APM tools and LLM-specific debugging needs.
- Learn what a dedicated LLM observability layer captures beyond latency and error rate.
- Instrument a small example with prompt/response/cost tracing.

## Why This Matters
A general-purpose application performance monitoring (APM) tool tells you a request to `/summarize` took 800ms and returned a 200 status. For a research-paper summarization assistant, that's necessary but not remotely sufficient: the request "succeeded" in the HTTP sense even if the model hallucinated a citation, ignored half the paper, or returned a summary in the wrong language. The failure modes that matter for LLM features live inside the prompt and the model's response — content APM tools weren't designed to capture at all.

## The Concept
Dedicated LLM observability adds a layer of tracing specific to model calls: the exact prompt sent (including system instructions and any retrieved context), the exact raw response, token counts and computed cost per call, latency broken down by call (not just the outer request), and — critically — the ability to link a chain of calls together as one logical trace when an agent makes multiple LLM and tool calls to answer one user request. This lets an engineer reconstruct *why* a bad output happened: was the retrieved context wrong, was the prompt template rendering incorrectly, did the model choose a bad tool, or did a fallback route to a weaker model? None of this is visible in a generic "span" that just says `POST /v1/chat/completions — 800ms — 200 OK`. Good LLM observability also tracks cost per trace and per feature, since token usage (and therefore spend) can vary wildly between requests in a way that traditional APM's fixed-cost-per-request model doesn't anticipate.

## Diagram
```mermaid
flowchart TD
    A[User request: 'Summarize this paper'] --> B[Trace started]
    B --> C[Span: retrieve paper sections]
    B --> D[Span: LLM call 1 - outline generation]
    D --> E[Span: LLM call 2 - section summaries]
    E --> F[Span: LLM call 3 - final synthesis]
    F --> G[Trace completed]
    G --> H[(Observability store: prompts, responses, tokens, cost, latency per span)]
    H --> I[Engineer inspects trace to debug a bad summary]
```

## Code Example
```python
import time
import uuid
from dataclasses import dataclass, field


@dataclass
class LLMCallRecord:
    trace_id: str
    call_name: str
    prompt: list[dict]
    response_text: str
    input_tokens: int
    output_tokens: int
    latency_ms: float
    estimated_cost_usd: float


# In production this would ship to a dedicated LLM observability backend;
# here it's an in-memory list to keep the example self-contained.
_TRACE_LOG: list[LLMCallRecord] = []

COST_PER_1K_INPUT = 0.003
COST_PER_1K_OUTPUT = 0.015


def traced_generate(llm_client, trace_id: str, call_name: str, messages: list[dict]):
    start = time.monotonic()
    response = llm_client.generate(messages)
    latency_ms = (time.monotonic() - start) * 1000

    cost = (
        response.input_tokens / 1000 * COST_PER_1K_INPUT
        + response.output_tokens / 1000 * COST_PER_1K_OUTPUT
    )

    _TRACE_LOG.append(LLMCallRecord(
        trace_id=trace_id,
        call_name=call_name,
        prompt=messages,
        response_text=response.text,
        input_tokens=response.input_tokens,
        output_tokens=response.output_tokens,
        latency_ms=latency_ms,
        estimated_cost_usd=cost,
    ))
    return response


def summarize_paper(llm_client, paper_sections: list[str]) -> str:
    trace_id = str(uuid.uuid4())

    outline = traced_generate(
        llm_client, trace_id, "outline_generation",
        [{"role": "user", "content": f"Outline this paper:\n{paper_sections[0]}"}],
    ).text

    section_summary = traced_generate(
        llm_client, trace_id, "section_summary",
        [{"role": "user", "content": f"Summarize section:\n{paper_sections[1]}"}],
    ).text

    final = traced_generate(
        llm_client, trace_id, "final_synthesis",
        [{"role": "user", "content": f"Combine into a final summary:\n{outline}\n{section_summary}"}],
    ).text

    return final


def trace_report(trace_id: str) -> dict:
    calls = [c for c in _TRACE_LOG if c.trace_id == trace_id]
    return {
        "call_count": len(calls),
        "total_cost_usd": round(sum(c.estimated_cost_usd for c in calls), 5),
        "total_latency_ms": sum(c.latency_ms for c in calls),
        "calls": calls,
    }
```

## Common Pitfalls
- Relying solely on generic APM spans and only discovering content-quality issues from user complaints.
- Logging only the final response and discarding intermediate prompts/responses in a multi-step agent chain, making root-causing a bad output nearly impossible.
- Not capturing token counts and cost per call, so budget overruns are discovered only at the monthly bill.
- Storing raw prompts/responses without any redaction policy, creating a privacy or compliance liability.
- Treating "trace exists" as "trace is actionable" — a trace without clear step names and linkage between calls is as hard to debug as no trace at all.

## Try It Yourself
Extend `trace_report` to flag any call whose `latency_ms` exceeds a threshold (e.g. 2000ms) or whose `estimated_cost_usd` exceeds a per-call budget, and print a warning listing the offending `call_name`s for a given `trace_id`.

## Further Reading
- LangSmith, Langfuse, and Weights & Biases Weave documentation on LLM tracing concepts (each maintains public docs on prompt/trace logging)
- OpenTelemetry's emerging semantic conventions for generative AI observability
- Anthropic and OpenAI usage/cost-tracking API documentation

## Key Takeaways
- General APM captures request-level latency and errors but not prompt content, token usage, or reasoning chains.
- Dedicated LLM observability traces every model call in a chain, with the exact prompt, response, tokens, and cost attached.
- Multi-step agent chains need linked traces, not isolated logs per call, to be debuggable.
- Cost and latency should be tracked per call and per trace, since both vary far more than in traditional fixed-cost requests.
