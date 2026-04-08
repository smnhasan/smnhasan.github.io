---
title: "Token-Efficient Formats for Tabular Context"
parent: "AI & LLM Engineering"
grand_parent: "Blog"
nav_order: 5
---

# Token-Efficient Formats for Tabular Context

## Learning Objectives
- Understand why verbose JSON wastes tokens when feeding tabular data to an LLM.
- Learn a compact, self-describing notation for tabular context, and teach it inline.
- Measure the token savings on a realistic example.

## Why This Matters
Suppose a recipe-recommendation assistant needs to give an LLM a catalog of 200 ingredients with fields like name, category, calories, and substitution notes, so it can answer "what's a low-calorie substitute for butter." Sending that as an array of JSON objects repeats every field name 200 times: `{"name": ..., "category": ..., "calories": ..., "substitutes": ...}` over and over. That repetition is pure overhead — it costs tokens (money and latency) and eats into the context window with no benefit to the model's understanding. A more compact notation can carry the same information in a fraction of the tokens.

## The Concept
The trick is to declare the schema (field names, in order) exactly once, then stream the data as flat rows — much like a CSV, but explicitly explained to the model in the prompt so it knows how to read it back and, if needed, produce it. A simple, LLM-friendly version looks like this: a header line listing column names separated by a delimiter, followed by one line per record with values in that same order, using a clearly documented delimiter and escaping rule. This resembles CSV/TSV, which LLMs already parse well from their training data, but you make the exact rules explicit in the prompt (delimiter, how missing values are represented, how commas inside values are escaped) rather than assuming the model infers them. For deeply nested data, a lightweight indented block format works too — the point is not the specific syntax, but eliminating repeated keys and being explicit about the rules you're using.

Empirically, this style commonly cuts token counts by half or more compared to an array of JSON objects with the same information, because field names are no longer repeated per record — the savings scale with the number of records.

## Code Example
```python
from dataclasses import dataclass


@dataclass
class Ingredient:
    name: str
    category: str
    calories_per_100g: int
    substitutes: str  # comma-free summary to keep the row format simple


def to_compact_rows(records: list[Ingredient], delimiter: str = "|") -> str:
    """Render records as a header row + data rows, avoiding repeated keys.

    Format rules (explained to the model in the prompt, not just implied):
      - First line: column names, joined by `delimiter`.
      - Each following line: one record's values, same order, same delimiter.
      - A missing value is represented by an empty field, e.g. `a||c`.
    """
    fields = ["name", "category", "calories_per_100g", "substitutes"]
    lines = [delimiter.join(fields)]
    for r in records:
        lines.append(delimiter.join([
            r.name, r.category, str(r.calories_per_100g), r.substitutes,
        ]))
    return "\n".join(lines)


def build_prompt(records: list[Ingredient], question: str) -> list[dict]:
    table = to_compact_rows(records)
    system_prompt = (
        "You will receive an ingredient catalog in a compact row format:\n"
        "- The first line lists column names separated by '|'.\n"
        "- Each following line is one ingredient's values in that same order.\n"
        "- An empty field between two '|' characters means that value is unknown.\n"
        "Use this catalog to answer the user's question."
    )
    return [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": f"CATALOG:\n{table}\n\nQUESTION: {question}"},
    ]


catalog = [
    Ingredient("butter", "dairy", 717, "margarine, coconut oil"),
    Ingredient("olive oil", "fat", 884, "avocado oil"),
    Ingredient("greek yogurt", "dairy", 59, "sour cream, buttermilk"),
]

messages = build_prompt(catalog, "What's a low-calorie substitute for butter?")

# Rough comparison: a JSON array of dicts for the same 3 records repeats
# 4 field names per record (12 repeats); the row format states them once.
```

## Common Pitfalls
- Inventing a compact format but never explaining its exact rules in the prompt — the model will guess and sometimes guess wrong.
- Choosing a delimiter that can appear inside real data values without an escaping rule (e.g. commas in free-text fields).
- Using a compact format for small or deeply nested data where the token savings don't outweigh the added parsing risk.
- Not validating the model's own compact-format output before using it programmatically — treat it like any other structured output that needs parsing and validation.
- Assuming savings without measuring — always compare actual token counts for your real data shape before committing to a format.

## Try It Yourself
Take the `catalog` list above, render it as a JSON array of objects and as the compact row format, and count tokens for both using your model provider's tokenizer utility. Scale the list to 100 records and compare the percentage savings.

## Further Reading
- OpenAI Cookbook, "Tips for reducing token usage" style guidance (platform.openai.com/docs)
- RFC 4180, the CSV format specification, for a model of explicit, unambiguous row-based rules
- Provider tokenizer tools (e.g. tiktoken) for measuring real token counts on your own data

## Key Takeaways
- Repeating field names per record in JSON wastes tokens at scale; a header-once row format avoids this.
- Any compact notation must be explicitly documented in the prompt — don't rely on the model inferring undocumented rules.
- The savings come from eliminating repeated keys, not from any special LLM ability to compress information.
- Always measure token savings on your actual data shape rather than assuming a fixed percentage.
