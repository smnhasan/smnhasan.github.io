---
title: "Hybrid Search: Dense + Sparse Retrieval"
parent: "System Design"
grand_parent: "Blog"
nav_order: 9
---

# Hybrid Search: Dense + Sparse Retrieval

## Learning Objectives
- Understand what dense vector search and sparse keyword search each do well
- Recognize why embeddings alone miss exact-match and rare-term queries
- Combine both signals into a single hybrid retrieval system

## Why This Matters
A support knowledge-base search tool needs to handle two very different kinds of
queries well: "why does my payment keep failing" (a fuzzy, conceptual question, where
semantically similar articles help even with different wording) and "error code E4021"
(an exact token, where you want the one article that literally contains that string).
Dense embedding search is strong at the first and often weak at the second — a rare
error code or SKU can get "smoothed over" by a vector model that never saw it during
training. Sparse keyword scoring is strong at exactly the case dense search struggles
with. Production retrieval systems typically use both.

## The Concept
**Dense retrieval** encodes queries and documents into vector embeddings and ranks
results by vector similarity (commonly cosine similarity). It captures semantic and
conceptual closeness — synonyms, paraphrases, related concepts — even when the exact
words don't match.

**Sparse retrieval** (classically TF-IDF, and its modern standard, **BM25**) scores
documents by term overlap with the query, weighted by how rare/informative each term is
across the corpus. It excels at exact matches: identifiers, error codes, product names,
acronyms — terms where the *literal string* is what matters, and where a rare term
appearing in a document is a strong signal regardless of surrounding context.

**Hybrid search** runs both retrieval methods over the same query, then combines their
result sets — typically by normalizing and summing scores, or via a fusion method like
Reciprocal Rank Fusion (RRF), which combines ranked lists without needing the two score
scales to be comparable. The result is a system that returns semantically relevant
results *and* doesn't silently drop the one document that's an exact keyword match.

## Diagram
```mermaid
flowchart LR
    Q[User query] --> D[Dense: embed query,\ncosine similarity search]
    Q --> S[Sparse: BM25 keyword search]
    D --> F[Fusion: combine ranked lists\ne.g. Reciprocal Rank Fusion]
    S --> F
    F --> R[Final ranked results]
```

## Code Example
```python
# hybrid_search.py
from rank_bm25 import BM25Okapi
import numpy as np


class HybridSearchIndex:
    def __init__(self, documents: list[str], embedder):
        self.documents = documents
        self.embedder = embedder

        # Sparse index: BM25 over tokenized documents.
        tokenized = [doc.lower().split() for doc in documents]
        self.bm25 = BM25Okapi(tokenized)

        # Dense index: precomputed embeddings for each document.
        self.doc_embeddings = np.array([embedder.embed(doc) for doc in documents])

    def _dense_search(self, query: str, top_k: int) -> list[tuple[int, float]]:
        query_vec = np.array(self.embedder.embed(query))
        sims = self.doc_embeddings @ query_vec / (
            np.linalg.norm(self.doc_embeddings, axis=1) * np.linalg.norm(query_vec)
        )
        ranked = np.argsort(-sims)[:top_k]
        return [(int(i), float(sims[i])) for i in ranked]

    def _sparse_search(self, query: str, top_k: int) -> list[tuple[int, float]]:
        scores = self.bm25.get_scores(query.lower().split())
        ranked = np.argsort(-scores)[:top_k]
        return [(int(i), float(scores[i])) for i in ranked]

    def search(self, query: str, top_k: int = 5, rrf_k: int = 60) -> list[str]:
        """Reciprocal Rank Fusion: combines two ranked lists without needing
        their raw scores to be on the same scale."""
        dense_ranked = self._dense_search(query, top_k=20)
        sparse_ranked = self._sparse_search(query, top_k=20)

        fused_scores: dict[int, float] = {}
        for rank, (doc_id, _) in enumerate(dense_ranked):
            fused_scores[doc_id] = fused_scores.get(doc_id, 0.0) + 1.0 / (rrf_k + rank + 1)
        for rank, (doc_id, _) in enumerate(sparse_ranked):
            fused_scores[doc_id] = fused_scores.get(doc_id, 0.0) + 1.0 / (rrf_k + rank + 1)

        top_ids = sorted(fused_scores, key=fused_scores.get, reverse=True)[:top_k]
        return [self.documents[i] for i in top_ids]


# Example usage
docs = [
    "Payments can fail if the card issuer declines the transaction.",
    "Error code E4021 indicates a mismatched billing address.",
    "To resolve a declined payment, verify the card details and retry.",
]
index = HybridSearchIndex(docs, embedder=SomeEmbeddingClient())

# Exact-match query: sparse search carries this one.
index.search("E4021")

# Conceptual query: dense search carries this one.
index.search("my card keeps getting rejected")
```

## Common Pitfalls
- **Relying on embeddings alone**: rare identifiers, codes, and out-of-vocabulary terms
  are exactly where dense-only search silently underperforms, often without any obvious
  error — it just returns "close enough" results that miss the exact match.
- **Naively summing raw scores**: cosine similarity (bounded roughly 0-1) and BM25 scores
  (unbounded, corpus-dependent) are not on comparable scales — combine via rank-based
  fusion (like RRF) or well-calibrated normalization, not raw addition.
- **Skipping tokenization quality for sparse search**: BM25 quality depends heavily on
  stemming, stopword handling, and tokenization matching the domain's vocabulary.
- **Fixed weighting for every query type**: some systems benefit from dynamically
  weighting dense vs. sparse by query characteristics rather than one fusion formula.

## Try It Yourself
Build a tiny hybrid index over 5-10 short text snippets you write yourself, including at
least one containing a made-up code (like "SKU-9931"). Run one exact-match query and one
paraphrased/conceptual query, and compare what dense-only, sparse-only, and hybrid
search each return.

## Further Reading
- Robertson & Zaragoza, "The Probabilistic Relevance Framework: BM25 and Beyond" —
  the canonical BM25 reference
- Cormack, Clarke, Büttcher, "Reciprocal Rank Fusion Outperforms Condorcet and
  Individual Rank Learning Methods" — the original RRF paper
- Elasticsearch/OpenSearch documentation on hybrid search (BM25 + kNN vector search)

## Key Takeaways
- Dense (embedding) search captures semantic similarity; sparse (BM25) search captures
  exact keyword and identifier matches.
- Embeddings alone routinely miss exact-match queries like codes, SKUs, and rare terms.
- Hybrid search combines both, typically via rank-based fusion methods like RRF.
- Don't naively sum raw scores from the two methods — their scales aren't comparable.
