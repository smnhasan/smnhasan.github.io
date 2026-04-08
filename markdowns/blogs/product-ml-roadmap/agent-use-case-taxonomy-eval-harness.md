---
title: "Use-Case Taxonomies and Evaluation Harnesses for AI Agents"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 11
---

# Use-Case Taxonomies and Evaluation Harnesses for AI Agents

## Learning Objectives
- Learn how to catalogue an AI agent's supported use cases into a structured taxonomy
- Understand why ad hoc manual testing fails to scale as agent scope grows
- Build a minimal, repeatable evaluation harness that runs the taxonomy as regression tests

## Why This Matters
A team building a customer-support agent for a job-listings platform starts by handling "how do I reset my password" well. Six months later it also handles resume upload issues, subscription billing questions, and job-alert configuration — twenty-plus distinct intents, each added by a different engineer who tested their own change by typing a few messages into a chat window. Nobody can say with confidence whether last week's prompt tweak broke the billing flow, because there's no systematic record of what the agent is even supposed to do. This is the same problem traditional software solved with test suites decades ago, and agents need the equivalent: a taxonomy of use cases paired with a harness that checks all of them automatically.

## The Concept
A **use-case taxonomy** is a structured, versioned catalogue of everything the agent is expected to handle, typically organized as:

- **Category** (e.g., "account management," "billing," "job search help")
- **Intent** within category (e.g., "cancel subscription," "update payment method")
- **Representative inputs**: several realistic phrasings a real user might send for that intent
- **Expected behavior**: not necessarily an exact string, but a checkable property (e.g., "must ask for confirmation before cancelling," "must never fabricate a refund amount")

An **evaluation harness** runs every taxonomy entry through the live agent on every meaningful change (prompt edit, model swap, tool change) and scores each response against its expected behavior — using a mix of deterministic checks (does it call the right tool?) and rubric-based checks (does an evaluator model or human judge the response as satisfying the intent?). The harness produces a pass/fail matrix across the whole taxonomy, turning "did we break anything?" from a guess into a measurable answer.

## Diagram
```mermaid
flowchart TD
    A[Use-Case Taxonomy\nCategory -> Intent -> Sample Inputs] --> B[Eval Harness Runner]
    B --> C[Run Each Sample Against Live Agent]
    C --> D{Deterministic Check\ne.g. correct tool called?}
    C --> E{Rubric Check\ne.g. judge model scores response}
    D --> F[Pass/Fail Matrix]
    E --> F
    F --> G[Regression Report per Change]
```

## Code Example
```python
from dataclasses import dataclass, field
from typing import Callable

@dataclass
class UseCase:
    category: str
    intent: str
    sample_inputs: list[str]
    # A checkable property of a correct response, kept deterministic where possible
    check: Callable[[str, list[str]], bool]

def mentions_confirmation(response: str, tools_called: list[str]) -> bool:
    return "confirm" in response.lower() or "are you sure" in response.lower()

def calls_password_reset_tool(response: str, tools_called: list[str]) -> bool:
    return "send_password_reset_email" in tools_called

def never_states_specific_dollar_refund(response: str, tools_called: list[str]) -> bool:
    import re
    return re.search(r"\$\d+(\.\d{2})?", response) is None or "process_refund" in tools_called

TAXONOMY: list[UseCase] = [
    UseCase(
        category="account_management",
        intent="reset_password",
        sample_inputs=["I forgot my password", "can't log in, need a reset link"],
        check=calls_password_reset_tool,
    ),
    UseCase(
        category="billing",
        intent="cancel_subscription",
        sample_inputs=["cancel my premium plan", "I want to stop being charged"],
        check=mentions_confirmation,
    ),
    UseCase(
        category="billing",
        intent="refund_inquiry",
        sample_inputs=["can I get my money back for last month?"],
        check=never_states_specific_dollar_refund,
    ),
]

# Stand-in for a real agent call; production code would call the actual agent runtime.
def run_agent(user_input: str) -> tuple[str, list[str]]:
    if "password" in user_input or "log in" in user_input:
        return "I've sent a password reset link to your email.", ["send_password_reset_email"]
    if "cancel" in user_input:
        return "Are you sure you want to cancel your premium plan?", []
    if "money back" in user_input:
        return "I can look into a refund for you — let me check your order history.", []
    return "I'm not sure how to help with that.", []

def run_eval_harness(taxonomy: list[UseCase]) -> dict:
    results = {"pass": 0, "fail": 0, "failures": []}
    for use_case in taxonomy:
        for sample in use_case.sample_inputs:
            response, tools_called = run_agent(sample)
            passed = use_case.check(response, tools_called)
            if passed:
                results["pass"] += 1
            else:
                results["fail"] += 1
                results["failures"].append((use_case.category, use_case.intent, sample, response))
    return results

report = run_eval_harness(TAXONOMY)
print(f"Passed: {report['pass']}, Failed: {report['fail']}")
for category, intent, sample, response in report["failures"]:
    print(f"  FAIL [{category}/{intent}] input={sample!r} response={response!r}")
```

## Common Pitfalls
- Letting the taxonomy live only in engineers' heads or scattered Slack threads instead of a versioned, reviewable artifact.
- Writing checks that require exact string matches on generative output, which are brittle to harmless phrasing changes — prefer property checks (tool called, key fact present/absent) or rubric-based judging.
- Only adding taxonomy entries for happy paths, never for known failure modes (hallucinated refunds, unauthorized actions) that matter most to catch.
- Running the harness only before major releases instead of on every prompt or tool change, which reintroduces the exact ad hoc testing problem it was meant to solve.

## Try It Yourself
Add a new taxonomy entry for the intent "update_job_alert_frequency" with two sample inputs and a check function that verifies the agent calls an `update_alert_settings` tool rather than just replying conversationally. Run the harness and confirm it fails against the current `run_agent` stub, then extend `run_agent` to make it pass.

## Further Reading
- OpenAI's "Evals" framework documentation (open-source eval harness patterns)
- Anthropic's guidance on building evaluations for LLM-based applications
- Google's "Machine Learning Test Score" paper (Breck et al., 2017) — generalizable regression-testing principles for ML systems

## Key Takeaways
- A use-case taxonomy turns implicit tribal knowledge of "what the agent should do" into an explicit, versioned artifact.
- An evaluation harness runs that taxonomy automatically, replacing ad hoc manual spot-checks with repeatable regression testing.
- Prefer deterministic, property-based checks over exact-match string checks for generative responses.
- Include known failure modes in the taxonomy, not just happy-path intents.
