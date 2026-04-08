---
title: "Splitting RAG Memory into Real-Time Read and Background Write Paths"
parent: "AI & LLM Engineering"
grand_parent: "Blog"
nav_order: 6
---

# Splitting RAG Memory into Real-Time Read and Background Write Paths

## Learning Objectives
- Understand the latency cost of doing full memory read-and-write synchronously.
- Learn to split a retrieval-augmented memory system into a fast synchronous read path and an eventually-consistent background write path.
- Recognize the staleness trade-off this introduces and how to bound it.

## Why This Matters
A customer-support chatbot that remembers facts about each user (past issues, preferences, subscription tier) needs two things: it must retrieve relevant memory fast enough to answer the current message without an awkward pause, and it must update that memory with anything new learned during the conversation. If both happen synchronously on the critical path — retrieve, answer, then write updates, then finally respond — every turn pays the full cost of both a read and a write, even though the write's result isn't needed until some future turn.

## The Concept
The fix is to treat memory read and memory write as two paths with different latency budgets. The **real-time path** runs synchronously before generating a response: it retrieves the small set of memory items relevant to the current turn (e.g. via a vector search plus a fast lookup by user ID) and must be fast, because the user is waiting. The **background path** runs after the response is already on its way to the user: it extracts new facts from the just-completed turn, decides what's worth remembering, and writes them to the memory store, tolerating a delay of seconds or longer. Because the background write eventually lands, this is a form of eventual consistency — the next turn's retrieval might not yet see the latest write if it happens right away, and the design accepts that small staleness window as an explicit trade-off for a snappier real-time path. Applications can bound the risk by keeping any absolutely must-have-this-turn facts (like "user just said their account is locked") in the synchronous path itself, in the conversation context, rather than relying on the background write to catch up in time.

## Diagram
```mermaid
sequenceDiagram
    participant User
    participant App
    participant VectorStore as Memory Store (read)
    participant Queue as Background Queue
    participant Writer as Memory Writer (async)

    User->>App: New message
    App->>VectorStore: Synchronous retrieval (fast)
    VectorStore-->>App: Relevant memory items
    App->>App: Generate response using memory + message
    App-->>User: Response (latency ends here)
    App->>Queue: Enqueue "extract & store new facts" job
    Queue->>Writer: Process asynchronously
    Writer->>VectorStore: Write updated/new memory items
    Note over Writer,VectorStore: May complete seconds later;<br/>next turn may not see it yet
```

## Code Example
```python
import queue
import threading


class MemoryStore:
    def __init__(self):
        self._items: dict[str, list[str]] = {}

    def retrieve(self, user_id: str, query: str, k: int = 3) -> list[str]:
        # In production this would be a vector similarity search;
        # simplified here to keep the example runnable.
        items = self._items.get(user_id, [])
        return items[-k:]

    def write(self, user_id: str, fact: str) -> None:
        self._items.setdefault(user_id, []).append(fact)


memory_store = MemoryStore()
_write_queue: "queue.Queue[tuple[str, str]]" = queue.Queue()


def _background_writer():
    while True:
        user_id, fact = _write_queue.get()
        # Eventual consistency: this may run well after the response was sent.
        memory_store.write(user_id, fact)
        _write_queue.task_done()


threading.Thread(target=_background_writer, daemon=True).start()


def extract_new_fact(llm_client, turn_text: str) -> str | None:
    prompt = [{
        "role": "user",
        "content": f"If this support message reveals a durable fact worth "
                    f"remembering about the user, state it in one sentence. "
                    f"Otherwise reply NONE.\n\nMESSAGE: {turn_text}",
    }]
    result = llm_client.generate(prompt).text.strip()
    return None if result.upper() == "NONE" else result


def handle_turn(llm_client, user_id: str, message: str) -> str:
    # Real-time path: fast retrieval, blocks the response.
    memory = memory_store.retrieve(user_id, message)
    context = "\n".join(memory)
    response = llm_client.generate([
        {"role": "system", "content": f"Known user context:\n{context}"},
        {"role": "user", "content": message},
    ]).text

    # Background path: enqueued after the response is ready, doesn't block it.
    fact = extract_new_fact(llm_client, message)
    if fact:
        _write_queue.put((user_id, fact))

    return response
```

## Common Pitfalls
- Running fact extraction synchronously "just to be safe," reintroducing the latency the split was meant to remove.
- Forgetting that background writes can arrive out of order under concurrency — design the store to handle last-write-wins or append-only semantics deliberately.
- Not bounding queue growth: a burst of traffic with a slow writer can build an unbounded backlog.
- Assuming the background write always completes — add monitoring and dead-letter handling for failed writes.
- Putting truly urgent facts (like "escalate immediately") in the slow path when they belong in the synchronous context instead.

## Try It Yourself
Modify `handle_turn` so that a fact tagged as urgent (e.g. containing the word "urgent") is written synchronously before responding, while all other facts still go through the background queue. Write a small test simulating two rapid turns from the same user to check whether the second turn sees the first turn's background-written fact.

## Further Reading
- Martin Kleppmann, "Designing Data-Intensive Applications" — chapters on eventual consistency and asynchronous processing
- Pinecone / vector database vendor docs on retrieval latency tuning
- General reading on read-through vs. write-behind caching patterns (a close analogy to this split)

## Key Takeaways
- Separate memory retrieval (must be fast, on the critical path) from memory writes (can tolerate delay).
- Background writes introduce eventual consistency — plan for the staleness window explicitly.
- Keep genuinely urgent facts in the synchronous path rather than trusting the background writer to catch up in time.
- Monitor and bound the background queue so it fails loudly rather than growing silently.
