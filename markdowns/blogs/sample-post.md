---
title: "The Stages of LLM Training: From Raw Text to Aligned AI"
parent: "Blog"
nav_order: 1
---

# The Stages of LLM Training: From Raw Text to Aligned AI

Large language models don't emerge from a single training run. They are built in distinct, carefully engineered stages — each one layering new capabilities onto the last. Understanding these stages gives you a genuine intuition for why modern LLMs behave the way they do.

---

## Overview: The Three-Stage Pipeline

At the highest level, LLM training follows a three-stage arc:

![LLM Training Pipeline Overview](/markdowns/blogs/assets/three-staged-pipeline.svg)

Each stage builds on the previous one: a pre-trained base model is fine-tuned on instructions, then aligned with human feedback. Let's walk through each stage in depth.

---

## Stage 1: Pre-training — Learning Language from Scratch

Pre-training is the foundation of everything. The model is trained on an enormous corpus — often **trillions of tokens** scraped from the web, books, code, and academic papers — with a single objective: predict the next token.

### The data pipeline

![Pre-training Data Pipeline](/markdowns/blogs/assets/data-pipeline.svg)

### The training objective: causal language modeling

The model sees a sequence of tokens and must predict the next one at each position. Over billions of gradient steps and trillions of examples, it learns grammar, facts, reasoning patterns, and code — all from predicting what comes next.

![Causal Language Modeling Objective](/markdowns/blogs/assets/casual-language-modeling.svg)

### What the model learns

During pre-training, the model internalises a vast compressed representation of human knowledge. It learns syntax, semantics, factual associations, common-sense reasoning, and stylistic patterns — purely from predicting tokens. This stage is **compute-intensive**: training a frontier model requires thousands of GPUs running for weeks to months.

### Scaling laws

A key insight from pre-training research is that model capability scales predictably with compute:

![Scaling Laws: Loss vs Compute](/markdowns/blogs/assets/scaling-law.svg)

The Chinchilla scaling laws (Hoffmann et al., 2022) established that **both model size and token count must scale together** for efficient training — a finding that fundamentally changed how frontier labs allocate compute.

---

## Stage 2: Supervised Fine-Tuning (SFT) — Teaching It to Be Helpful

A pre-trained base model is a powerful text predictor, but it doesn't know how to be a useful assistant. It will happily complete "Write me a poem" by generating more writing prompts. Stage 2 fixes this.

### What SFT does

In supervised fine-tuning, the model is trained on a **curated dataset of (prompt, ideal response) pairs**. Human annotators write high-quality demonstrations of desired behaviour: following instructions, answering questions, formatting output correctly, declining harmful requests.

![Supervised Fine-Tuning Data Format](/markdowns/blogs/assets/SFT.svg)

### What changes during SFT

SFT updates the model weights using standard cross-entropy loss — the same loss function as pre-training — but the labels are now curated ideal responses rather than raw internet text. The model learns:

- **Format**: how to structure answers (bullet points, code blocks, caveats)
- **Tone**: helpful, clear, and appropriately cautious
- **Instruction following**: interpreting diverse user intents correctly
- **Refusal**: declining harmful or out-of-scope requests

SFT typically uses far fewer tokens than pre-training (thousands to hundreds of thousands of examples vs. trillions), but data quality matters enormously. A small, excellent SFT dataset outperforms a large noisy one.

---

## Stage 3: Alignment — Making It Safe and Honest

Fine-tuning on demonstrations improves helpfulness, but it doesn't fully align the model with nuanced human preferences. What makes a response "better" is often subtle and difficult to capture in explicit demonstrations. Stage 3 addresses this using **reinforcement learning from human feedback (RLHF)**.

### The RLHF loop

![RLHF Training Loop](/markdowns/blogs/assets/RLHF.svg)

### Step-by-step breakdown

**Step 1 — Comparison data collection.** The SFT model generates multiple responses to the same prompt. Human raters evaluate these side-by-side and indicate which is preferable — and crucially, *why*.

**Step 2 — Reward model training.** A separate neural network (the reward model) is trained on the human preference data. It learns to predict which response a human would prefer, effectively encoding human judgment as a differentiable scalar reward.

**Step 3 — Reinforcement learning.** The main model (the "policy") is updated using Proximal Policy Optimization (PPO) to maximise the reward model's score. A **KL divergence penalty** against the original SFT model prevents the policy from drifting too far — a phenomenon called "reward hacking."

![PPO with KL Penalty](/markdowns/blogs/assets/reinforcement-learning.svg)

### Constitutional AI and direct preference optimization

RLHF is not the only alignment approach. Anthropic's **Constitutional AI (CAI)** trains the model to critique and revise its own outputs against a set of principles, reducing dependence on human labelers for safety-related judgments. **Direct Preference Optimization (DPO)**, proposed in 2023, sidesteps the reward model entirely by reformulating the RLHF objective into a supervised loss — simpler and often equally effective.

---

## Putting It All Together

The three stages are **complementary**, not interchangeable. Pre-training provides the knowledge and reasoning substrate; SFT teaches format and basic instruction-following; RLHF/alignment refines preferences, safety, and nuanced helpfulness.

![Relative Scale of Each Training Stage](/markdowns/blogs/assets/relative-scale-training.svg)

### A note on inference

After training completes, the model weights are frozen. At inference time, techniques like **temperature sampling**, **top-k / top-p filtering**, **beam search**, and **system prompts** shape model behaviour — but these are not training stages; they are runtime controls layered on top of the trained weights.

---

## Emerging Trends

The three-stage pipeline described here is the dominant paradigm as of 2024–2025, but the field is evolving rapidly. Key directions include:

- **Synthetic data** — using models to generate their own training data, reducing reliance on human annotation at scale
- **Test-time compute scaling** — shifting inference toward chain-of-thought reasoning and search rather than purely compressing knowledge into weights
- **Multimodal pre-training** — training on text, images, audio, and video jointly from the start
- **Online RLHF** — continuously updating the policy from live user interactions rather than a fixed preference dataset

---

## Summary

| Stage | Objective | Data | Compute |
|---|---|---|---|
| Pre-training | Next-token prediction | Trillions of tokens | ~99% of total |
| Supervised fine-tuning | Imitate ideal responses | Thousands–millions of demonstrations | ~0.5% |
| RLHF / alignment | Maximise human preference score | Millions of pairwise comparisons | ~0.5% |

The elegance of this pipeline lies in its division of labour: pre-training provides cheap, scalable knowledge acquisition; SFT injects behaviour format; and RLHF encodes the subtle human judgment that is impossible to capture with scale alone. Together they produce models that are not just knowledgeable, but genuinely useful.
