---
title: "Multimodal Image Search: Adding Visual Queries Alongside Text"
parent: "Product & ML Roadmap"
grand_parent: "Blog"
nav_order: 14
---

# Multimodal Image Search: Adding Visual Queries Alongside Text

## Learning Objectives
- Understand how CLIP-style joint embedding models enable image-based search
- Learn indexing strategies for combining or separating image and text vector spaces
- Implement a minimal image-to-item similarity search using cosine similarity

## Why This Matters
On a used-car marketplace, a customer takes a photo of a friend's car and wants to find similar listings — they don't know the make and trim, just what it looks like. Text search can't handle this input at all. Multimodal image search closes this gap by embedding images (and often text) into a shared vector space, so "similar-looking" becomes a nearest-neighbor lookup rather than a keyword match. This is now a standard capability across marketplaces, visual product discovery, and reverse-image lookup features.

## The Concept
**CLIP-style models** (Contrastive Language-Image Pretraining) are trained on paired image-caption data so that an image and its matching text description end up close together in the same embedding space, while mismatched pairs end up far apart. This has two practical consequences for search systems:

1. You can embed a **query image** and search directly against a catalog of **image embeddings** — pure visual similarity search.
2. Because text and images share the same space, you can also search a catalog of image embeddings using a **text query** ("red convertible with white interior"), or vice versa, without needing separate text-only metadata for every visual attribute.

**Indexing strategy** is the key architectural decision:
- **Joint index**: store image and text embeddings in the same vector index, letting a query of either modality retrieve either kind of item. Simpler infrastructure, but requires the same embedding model (and dimensionality) for both.
- **Separate indexes with fusion at query time**: keep image and text embeddings in distinct indexes (they may even use different models optimized for each modality), then merge/re-rank results — similar in spirit to the multi-scope search pattern covered elsewhere in this series. This is more flexible when image and text relevance signals should be weighted differently.

In both cases, the embeddings are typically precomputed at ingestion time (when a listing photo is uploaded) and stored in a vector index (e.g., an ANN index like HNSW or IVF) for fast nearest-neighbor lookup at query time — never computed from scratch per search request.

## Diagram
```mermaid
flowchart TD
    subgraph Ingestion Time
        L[New Listing Photo] --> IE[Image Encoder]
        IE --> V1[Image Embedding]
        V1 --> IDX[(Vector Index)]
    end
    subgraph Query Time
        Q1[User Uploads a Photo] --> QE[Image Encoder]
        Q2[User Types a Description] --> TE[Text Encoder]
        QE --> QV[Query Vector]
        TE --> QV
        QV --> ANN[Nearest-Neighbor Search]
        IDX --> ANN
        ANN --> R[Ranked Similar Listings]
    end
```

## Code Example
```python
import math
from dataclasses import dataclass

@dataclass
class ImageEmbedding:
    listing_id: str
    make_model: str
    vector: list[float]   # in production, a real CLIP-style embedding (e.g. 512-dim)

def cosine_similarity(a: list[float], b: list[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b))
    norm_a = math.sqrt(sum(x * x for x in a))
    norm_b = math.sqrt(sum(y * y for y in b))
    if norm_a == 0 or norm_b == 0:
        return 0.0
    return dot / (norm_a * norm_b)

# Toy low-dimensional stand-ins for real embeddings, just to show the mechanics.
# Dimensions loosely represent: [red_hue, boxiness, convertible-ness, sportiness]
catalog = [
    ImageEmbedding("c1", "Sedan - Red", [0.9, 0.5, 0.0, 0.2]),
    ImageEmbedding("c2", "Convertible - Red", [0.85, 0.1, 0.9, 0.7]),
    ImageEmbedding("c3", "SUV - Blue", [0.1, 0.9, 0.0, 0.1]),
    ImageEmbedding("c4", "Convertible - White", [0.05, 0.1, 0.85, 0.65]),
]

def encode_query_image(image_bytes: bytes) -> list[float]:
    """Stand-in for a real image encoder (e.g. a CLIP vision tower).
    Here we just hardcode the 'embedding' the encoder would have produced."""
    return [0.8, 0.15, 0.88, 0.68]  # pretend this came from a photo of a red convertible

def encode_text_query(text: str) -> list[float]:
    """Stand-in for a real text encoder sharing CLIP's joint embedding space."""
    if "convertible" in text.lower():
        return [0.5, 0.1, 0.9, 0.6]
    return [0.5, 0.5, 0.5, 0.5]

def image_search(query_vector: list[float], catalog: list[ImageEmbedding], top_k: int = 3):
    scored = [(item, cosine_similarity(query_vector, item.vector)) for item in catalog]
    return sorted(scored, key=lambda pair: pair[1], reverse=True)[:top_k]

print("Search by uploaded photo (red convertible):")
query_vec = encode_query_image(b"<jpeg bytes>")
for item, score in image_search(query_vec, catalog):
    print(f"  {item.make_model:20s} similarity={score:.3f}")

print("\nSearch by text ('convertible'), same joint embedding space:")
text_vec = encode_text_query("convertible")
for item, score in image_search(text_vec, catalog):
    print(f"  {item.make_model:20s} similarity={score:.3f}")
```

## Common Pitfalls
- Recomputing image embeddings at query time from a large catalog instead of precomputing and indexing them at ingestion — this makes latency scale with catalog size.
- Mixing embeddings from incompatible model versions in the same index after a model upgrade, silently degrading similarity quality (re-embed the full catalog on model changes, or version indexes).
- Treating visual similarity as a full substitute for structured attributes — a "similar-looking" red sedan and red convertible may score close in embedding space despite being functionally very different purchases; blend with structured filters (body type, price) rather than relying on embeddings alone.
- Ignoring background/lighting bias in training or user-submitted photos, which can dominate the embedding and overweight superficial visual similarity (e.g., matching background scenery instead of the vehicle).

## Try It Yourself
Add a structured filter step after `image_search` that only keeps candidates whose `make_model` category (sedan/SUV/convertible, parsed from the string) matches a user-specified body-type filter, combining visual similarity ranking with a hard categorical constraint.

## Further Reading
- Radford et al., "Learning Transferable Visual Models From Natural Language Supervision" (2021) — the original CLIP paper
- Johnson, Douze & Jégou, "Billion-scale similarity search with GPUs" — FAISS and ANN indexing foundations
- Pinecone / Weaviate / Milvus documentation on vector index architectures (HNSW, IVF)

## Key Takeaways
- CLIP-style models embed images and text into a shared space, enabling cross-modal search in either direction.
- Precompute and index embeddings at ingestion time; never compute catalog embeddings per query.
- Choose joint vs. separate indexes based on whether image and text relevance should be weighted independently.
- Combine embedding similarity with structured filters rather than relying on visual similarity alone.
