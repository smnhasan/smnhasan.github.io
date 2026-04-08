---
title: "Hybrid Retrieval: Combining Dense and Sparse Search in RAG"
parent: "AI & LLM Engineering"
grand_parent: "Blog"
nav_order: 7
---

# Hybrid Retrieval: Combining Dense and Sparse Search in RAG

## Learning Objectives
- Understand why pure embedding search misses exact-match queries.
- Learn how sparse/keyword scoring complements dense retrieval.
- Implement a simple hybrid scoring function that merges both signals.

## Why This Matters
Consider a coding assistant with retrieval-augmented access to a codebase's documentation and issue tracker. A user asks "what does error code E-4021 mean?" Dense embedding search represents both the query and documents as vectors and ranks by semantic similarity — it's excellent at "find me something about rate limiting" even if the wording differs. But an alphanumeric code like `E-4021` often carries little semantic signal in embedding space; two documents mentioning different error codes can look nearly identical to a dense retriever if the surrounding language is similar. Sparse retrieval methods, which score based on exact term overlap, catch this kind of query reliably because they directly reward the literal token match.

## The Concept
Hybrid retrieval runs both a dense (embedding-based) search and a sparse (keyword/term-frequency-based, e.g. BM25) search over the same document set, then merges the two ranked lists into one combined ranking. Dense search is strong on paraphrase and conceptual similarity; sparse search is strong on exact identifiers, rare terms, acronyms, and product/error codes. Combining them catches cases either one would miss alone. The merge step matters: a common approach is to normalize each method's scores and combine them with a weighted sum, or to use **reciprocal rank fusion**, which combines ranks (not raw scores) and is robust to the two methods having very different score scales. The right weighting is usually tuned empirically against a set of representative queries, since the ideal mix depends on how identifier-heavy your domain is.

## Diagram
```mermaid
flowchart TD
    Q[User query] --> D[Dense retriever: embedding similarity]
    Q --> S[Sparse retriever: BM25 / keyword match]
    D --> RD[Ranked list A]
    S --> RS[Ranked list B]
    RD --> M[Fusion: reciprocal rank fusion or weighted score merge]
    RS --> M
    M --> F[Final ranked document list]
    F --> L[LLM context for generation]
```

## Code Example
```python
from dataclasses import dataclass
from collections import defaultdict


@dataclass
class Document:
    doc_id: str
    text: str


def dense_search(query: str, docs: list[Document], embed_fn) -> list[str]:
    """Return doc_ids ranked by embedding cosine similarity (best first)."""
    query_vec = embed_fn(query)
    scored = []
    for doc in docs:
        doc_vec = embed_fn(doc.text)
        score = cosine_similarity(query_vec, doc_vec)
        scored.append((doc.doc_id, score))
    scored.sort(key=lambda pair: pair[1], reverse=True)
    return [doc_id for doc_id, _ in scored]


def sparse_search(query: str, docs: list[Document]) -> list[str]:
    """Simplified keyword overlap ranking; swap in a real BM25 implementation
    (e.g. rank_bm25) in production."""
    query_terms = set(query.lower().split())
    scored = []
    for doc in docs:
        doc_terms = doc.text.lower().split()
        overlap = sum(1 for term in doc_terms if term in query_terms)
        scored.append((doc.doc_id, overlap))
    scored.sort(key=lambda pair: pair[1], reverse=True)
    return [doc_id for doc_id, _ in scored]


def reciprocal_rank_fusion(
    ranked_lists: list[list[str]], k: int = 60
) -> list[str]:
    """Merge multiple ranked lists using reciprocal rank fusion.

    Each document's score is the sum of 1 / (k + rank) across all lists it
    appears in. This is robust to the lists having incomparable raw scores.
    """
    scores: dict[str, float] = defaultdict(float)
    for ranked in ranked_lists:
        for rank, doc_id in enumerate(ranked):
            scores[doc_id] += 1.0 / (k + rank + 1)
    return sorted(scores, key=lambda doc_id: scores[doc_id], reverse=True)


def hybrid_retrieve(query: str, docs: list[Document], embed_fn, top_n: int = 5):
    dense_ranked = dense_search(query, docs, embed_fn)
    sparse_ranked = sparse_search(query, docs)
    fused = reciprocal_rank_fusion([dense_ranked, sparse_ranked])
    return fused[:top_n]


def cosine_similarity(a: list[float], b: list[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b))
    norm_a = sum(x * x for x in a) ** 0.5
    norm_b = sum(y * y for y in b) ** 0.5
    return dot / (norm_a * norm_b + 1e-9)
```

## Common Pitfalls
- Relying on dense retrieval alone in domains full of IDs, codes, or rare technical terms.
- Merging raw scores from dense and sparse methods directly without normalizing — their scales are usually incomparable.
- Re-tuning fusion weights once and never revisiting them as the document set or query distribution shifts.
- Running both retrievers over mismatched or stale document sets, so fusion ranks results inconsistently.
- Ignoring the added latency and infrastructure cost of running two retrieval systems — hybrid retrieval isn't free.

## Try It Yourself
Build a tiny document set that includes one document containing a literal code like `"E-4021"` and several distractor documents with similar phrasing but different codes. Run `dense_search` and `sparse_search` separately, and confirm that sparse search ranks the correct document higher when the query is the exact code, then confirm the fused ranking still surfaces it correctly.

## Further Reading
- Robertson & Zaragoza, "The Probabilistic Relevance Framework: BM25 and Beyond"
- Cormack, Clarke, Büttcher, "Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods" (SIGIR 2009)
- Pinecone and Weaviate engineering blogs on hybrid search implementations

## Key Takeaways
- Dense embedding retrieval excels at semantic similarity but can miss exact-match identifiers.
- Sparse/keyword retrieval reliably catches exact terms, codes, and rare vocabulary that embeddings underweight.
- Reciprocal rank fusion is a simple, scale-robust way to merge dense and sparse rankings.
- Hybrid retrieval trades some added latency and complexity for meaningfully better recall on real-world queries.
