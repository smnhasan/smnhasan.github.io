---
title: "Capping Tool-Call Budgets to Prevent Runaway Agent Loops"
parent: "AI & LLM Engineering"
grand_parent: "Blog"
nav_order: 9
---

# Capping Tool-Call Budgets to Prevent Runaway Agent Loops

## Learning Objectives
- Understand why autonomous agents need an explicit limit on tool-calling round-trips.
- Learn to implement a tool-call budget that forces a final, tools-disabled answer.
- See how this control protects cost, latency, and reliability simultaneously.

## Why This Matters
An autonomous coding assistant that can call tools — read a file, run tests, search documentation, edit code — decides for itself when it has enough information to stop. In practice, models sometimes loop: re-reading the same file, re-running the same failing test, or oscillating between two tool calls without making progress. Left unchecked, a single user request can trigger dozens of tool round-trips, each with its own latency and token cost, and in the worst case never terminate. A tool-call budget is a simple, effective circuit breaker: after a fixed number of tool-calling turns, the agent is forced into "answer now, no more tools" mode.

## The Concept
The pattern has two parts. First, track a counter of tool-calling round-trips within a single agent run. Second, once that counter reaches a configured maximum, change how the *next* LLM call is made: strip out the tool definitions (or otherwise disable tool use) and instruct the model explicitly that it must produce a final answer using only what it has already gathered. This is different from simply cutting the agent off mid-loop — the model gets one last turn to synthesize an answer from its accumulated context, which is usually far better than an abrupt timeout or error. The budget should be tuned per use case: a simple lookup agent might need a budget of 3-5, while a multi-step coding agent might reasonably need 15-20 before forcing a wrap-up.

## Diagram
```mermaid
flowchart TD
    A[User request] --> B[Agent loop: call count = 0]
    B --> C[LLM call with tools enabled]
    C --> D{Model requests a tool call?}
    D -->|Yes| E[Execute tool, increment call count]
    E --> F{call count >= budget?}
    F -->|No| C
    F -->|Yes| G[Final LLM call: tools disabled, 'answer now' instruction]
    D -->|No, model gives final answer| H[Return answer]
    G --> H
```

## Code Example
```python
from dataclasses import dataclass


@dataclass
class ToolCallBudgetExceeded(Exception):
    calls_made: int


def run_agent(
    llm_client,
    tools: list[dict],
    tool_executor,
    user_request: str,
    max_tool_calls: int = 8,
) -> str:
    """Run a tool-using agent loop with a hard cap on tool round-trips."""
    messages = [{"role": "user", "content": user_request}]
    calls_made = 0

    while True:
        tools_enabled = calls_made < max_tool_calls
        response = llm_client.generate(
            messages,
            tools=tools if tools_enabled else [],
        )

        if not response.tool_calls:
            # Model chose to answer directly (or was forced to, above).
            return response.text

        if not tools_enabled:
            # Safety net: tools were off but the model still tried to call
            # one. Force a plain-text answer on the next turn instead.
            messages.append({
                "role": "user",
                "content": (
                    "You have reached the tool-call limit for this request. "
                    "Do not call any more tools. Provide your best final "
                    "answer now using only the information already gathered."
                ),
            })
            continue

        for call in response.tool_calls:
            result = tool_executor(call.name, call.arguments)
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": str(result),
            })
            calls_made += 1

        messages.append({"role": "assistant", "content": response.text or ""})

        if calls_made >= max_tool_calls:
            messages.append({
                "role": "user",
                "content": (
                    f"You have used {calls_made} tool calls, the maximum "
                    "allowed for this request. Summarize your findings and "
                    "give a final answer without calling any more tools."
                ),
            })


def example_tool_executor(name: str, arguments: dict) -> str:
    if name == "run_tests":
        return "3 tests passed, 1 failed: test_edge_case"
    if name == "read_file":
        return "def add(a, b): return a - b  # bug: should be a + b"
    return "unknown tool"
```

## Common Pitfalls
- Setting no budget at all and discovering the runaway-loop problem only in production, via a cost spike.
- Cutting the agent off with a hard error at the budget limit instead of giving it one final synthesis turn — this produces worse answers and confused users.
- Setting the budget too low for genuinely multi-step tasks, causing premature, low-quality answers.
- Counting "LLM calls" instead of "tool calls" — a model can call multiple tools in one turn, so the two numbers diverge.
- Not logging when the budget is hit, so nobody notices a specific task type is routinely maxing it out (a sign the budget or the task decomposition needs revisiting).

## Try It Yourself
Modify `run_agent` to also track wall-clock time spent in the loop and force the same "final answer now" behavior if a time budget (e.g. 30 seconds) is exceeded, independent of the tool-call count. Test it with a mock `tool_executor` that sleeps briefly on each call.

## Further Reading
- Anthropic's documentation and blog posts on building agents ("Building effective agents")
- OpenAI's function calling / tool use guide, including guidance on agent loops
- ReAct: "Synergizing Reasoning and Acting in Language Models" (Yao et al., 2022) for the underlying loop pattern this budget constrains

## Key Takeaways
- Autonomous tool-using agents need an explicit cap on tool round-trips to prevent runaway cost and latency.
- When the budget is hit, disable tools and give the model one final turn to synthesize an answer, rather than erroring out abruptly.
- Track tool-call count separately from LLM-call count, since one LLM turn can trigger multiple tool calls.
- Log and monitor how often the budget is hit — frequent hits signal a task or budget that needs redesigning.
