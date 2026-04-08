---
title: "Application Startup and Shutdown Hooks in ASGI Web Frameworks"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 1
---

# Application Startup and Shutdown Hooks in ASGI Web Frameworks

## Learning Objectives
- Explain why one-time initialization and teardown work needs a dedicated hook instead of running it inline in request handlers
- Implement a lifespan context manager in an ASGI framework to manage resources like caches, background clients, and database pools
- Distinguish startup-time work (safe to block on) from per-request work (must stay fast)

## Why This Matters
Most web services need to do a small amount of expensive work exactly once — warming a cache, opening a connection pool, loading a machine-learning model into memory, or verifying that a downstream dependency is reachable — and then undo that work cleanly when the process exits. Doing this inside the first incoming request is fragile: the first user pays a latency penalty, and if two requests race in before initialization finishes, you can end up initializing twice or serving traffic against half-built state. Every mature ASGI framework solves this with an explicit lifespan hook tied to the life of the process, not the life of a request.

## The Concept
An ASGI server (the process that actually accepts connections) sends two special events to your application: `startup`, once, before it begins routing any HTTP requests, and `shutdown`, once, when the process is asked to exit gracefully. A lifespan handler is code that runs in response to those two events. Modern frameworks expose this as a single context manager: the code before `yield` runs on startup, the code after `yield` runs on shutdown, and anything you build in between (a connection, a client, a cache) can be stashed on the application state so request handlers can reach it later via dependency injection rather than global variables.

The key design rule is symmetry: whatever you open on startup, you close on shutdown, in reverse order if there are dependencies between them. This keeps resource lifetimes bound to the process instead of leaking file descriptors or sockets across redeploys.

```mermaid
sequenceDiagram
    participant Server as ASGI Server
    participant App as Application
    participant Cache as Genre Cache
    participant DB as Database Pool

    Server->>App: lifespan.startup
    App->>DB: open connection pool
    App->>Cache: warm popular-genre cache
    App-->>Server: startup complete
    Note over Server,App: requests are now routed
    Server->>App: lifespan.shutdown
    App->>Cache: flush pending writes
    App->>DB: close connection pool
    App-->>Server: shutdown complete
```

## Code Example
Consider a video-streaming platform whose API needs a warm in-memory cache of trending genres and a shared HTTP client for calling a recommendation service, both of which are expensive or unsafe to create per-request.

```python
from contextlib import asynccontextmanager
from dataclasses import dataclass

import httpx
from fastapi import FastAPI, Request

@dataclass
class AppState:
    recommendation_client: httpx.AsyncClient
    trending_genres: list[str]


async def load_trending_genres() -> list[str]:
    # Pretend this is a moderately expensive aggregation query.
    return ["documentary", "sci-fi", "stand-up-comedy"]


@asynccontextmanager
async def lifespan(app: FastAPI):
    # --- startup ---
    client = httpx.AsyncClient(
        base_url="https://recs.internal.example",
        timeout=2.0,
    )
    genres = await load_trending_genres()
    app.state.app_state = AppState(
        recommendation_client=client,
        trending_genres=genres,
    )
    print("startup complete: cache warmed, client ready")

    yield  # the application serves requests while suspended here

    # --- shutdown ---
    await client.aclose()
    print("shutdown complete: client closed")


app = FastAPI(lifespan=lifespan)


@app.get("/trending")
async def trending(request: Request):
    state: AppState = request.app.state.app_state
    return {"genres": state.trending_genres}


@app.get("/recommendations/{title_id}")
async def recommendations(title_id: str, request: Request):
    state: AppState = request.app.state.app_state
    resp = await state.recommendation_client.get(f"/for-title/{title_id}")
    return resp.json()
```

Notice that `recommendation_client` is created exactly once and reused across every request — creating a new `httpx.AsyncClient` per request would exhaust sockets under load and lose connection pooling entirely.

## Common Pitfalls
- Doing slow blocking I/O in startup without an `await`, which can stall the whole event loop before the server even starts accepting traffic.
- Forgetting the shutdown half entirely, leaking open connections when the process is redeployed or scaled down.
- Storing resources in plain module-level globals instead of `app.state`, which breaks in test suites that spin up multiple app instances in one process.
- Assuming startup only runs once in production: with multiple worker processes (e.g. several Gunicorn/Uvicorn workers), lifespan runs once *per worker process*, not once per deployment.
- Letting an exception in startup fail silently — most frameworks will refuse to start serving traffic if lifespan raises, which is the correct behavior, but only if you don't swallow the error yourself.

## Try It Yourself
Extend the example above with a second resource — a Redis client — that is opened on startup and closed on shutdown, and add a `/health` endpoint that pings both the recommendation client and Redis, returning 503 if either is unreachable.

## Further Reading
- Starlette documentation, "Lifespan" (the ASGI spec-level primitive FastAPI builds on)
- FastAPI documentation, "Lifespan Events"
- The ASGI specification, section on the Lifespan Protocol

## Key Takeaways
- Lifespan hooks bind resource lifetime to the process, not to any single request.
- Startup work runs once per worker process before traffic is routed; shutdown runs once as the process exits.
- Shared clients, pools, and caches belong on application state, initialized in lifespan and injected into handlers — never recreated per request.
- Symmetric open/close pairs prevent resource leaks across restarts and redeploys.
