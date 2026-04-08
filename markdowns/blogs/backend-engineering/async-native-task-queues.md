---
title: "Async-Native Task Queues for Background Work"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 11
---

# Async-Native Task Queues for Background Work

## Learning Objectives
- Explain how an `asyncio`-native task queue differs from a classic thread/process-based task queue
- Dispatch fire-and-forget background work from an async web handler without blocking the response
- Decide when async-native queueing is the right fit versus a heavier, process-isolated worker system

## Why This Matters
An async web application already runs its request handling on an event loop, cooperatively switching between many in-flight requests on a small number of OS threads. Bolting a classic, thread/process-based task queue onto that stack works, but it means running a second execution model side by side — worker processes with their own concurrency, their own serialization boundary for every task's arguments, and their own separate deployment. For workloads that are I/O-bound and don't need strong process isolation (sending a notification, resizing an image via a library call, calling a third-party API), an async-native task queue keeps everything on the same event-loop-based execution model as the rest of the application, with lower overhead per task and a smaller mental model.

## The Concept
A classic task queue (the Celery-style model) hands off a task by serializing its arguments onto a message broker; separate worker processes — often with their own threads or process pool — pick tasks up, execute them, and report results back. This buys strong isolation (a worker crash doesn't take down the web process) at the cost of serialization overhead, deployment complexity, and a genuinely different runtime for task code.

An async-native task queue instead schedules a coroutine to run on the *same* event loop, either immediately in the background (fire-and-forget) or via a lightweight in-process or Redis-backed queue that async worker coroutines pull from. This is a better fit when: tasks are short, I/O-bound, and written in the same async style as request handlers; you don't need per-task process isolation; and you want to avoid running and monitoring a separate worker fleet for something like "send a confirmation email." It's a worse fit when tasks are CPU-heavy (they'd block the shared event loop) or need strong isolation from the web process's memory and crashes.

## Code Example
Consider a recipe-sharing site where uploading a recipe photo should immediately return success to the user, while a thumbnail is generated and stored in the background.

```python
import asyncio
from contextlib import asynccontextmanager

from fastapi import FastAPI, BackgroundTasks, UploadFile


# --- Simplest form: framework-provided fire-and-forget, no queue at all ---

async def generate_thumbnail(recipe_id: str, image_path: str) -> None:
    # Illustrative — a real version would use an async image library
    # or run CPU-heavy work in a thread/process executor.
    await asyncio.sleep(0.5)
    print(f"thumbnail generated for recipe {recipe_id} from {image_path}")


app = FastAPI()


@app.post("/recipes/{recipe_id}/photo")
async def upload_photo(recipe_id: str, file: UploadFile, background_tasks: BackgroundTasks):
    path = f"/uploads/{recipe_id}/{file.filename}"
    # Save the file (details omitted) ...
    background_tasks.add_task(generate_thumbnail, recipe_id, path)
    return {"status": "accepted", "recipe_id": recipe_id}
```

For work that needs to survive a process restart or run with bounded concurrency across many producers, an in-process queue backed by a real broker is a better fit than pure fire-and-forget:

```python
import asyncio
import json

import redis.asyncio as redis

QUEUE_KEY = "thumbnail_jobs"
redis_client = redis.Redis(host="localhost", decode_responses=True)


async def enqueue_thumbnail_job(recipe_id: str, image_path: str) -> None:
    await redis_client.rpush(QUEUE_KEY, json.dumps({"recipe_id": recipe_id, "path": image_path}))


async def thumbnail_worker() -> None:
    """Run this as a background coroutine inside the same process (or a
    dedicated async worker process) — it stays on the same execution model
    as the rest of the app, just pulling from a durable queue."""
    while True:
        _, raw_job = await redis_client.blpop(QUEUE_KEY)
        job = json.loads(raw_job)
        try:
            await generate_thumbnail(job["recipe_id"], job["path"])
        except Exception as exc:
            print(f"thumbnail job failed for {job['recipe_id']}: {exc}")
            # A production version would push to a retry/dead-letter list here.


@asynccontextmanager
async def lifespan(app: FastAPI):
    worker_task = asyncio.create_task(thumbnail_worker())
    yield
    worker_task.cancel()


app = FastAPI(lifespan=lifespan)


@app.post("/recipes/{recipe_id}/photo")
async def upload_photo(recipe_id: str, file: UploadFile):
    path = f"/uploads/{recipe_id}/{file.filename}"
    await enqueue_thumbnail_job(recipe_id, path)
    return {"status": "queued", "recipe_id": recipe_id}
```

## Common Pitfalls
- Running CPU-heavy work (real image resizing, video transcoding) directly inside an async task, which blocks the shared event loop and stalls every other request being served by that process.
- Using pure fire-and-forget (`BackgroundTasks` or `asyncio.create_task`) for work that must not be lost if the process crashes or restarts mid-task — nothing durable backs it.
- Not bounding queue depth or worker concurrency, so a burst of uploads can exhaust memory or overwhelm a downstream dependency the tasks call into.
- Assuming async-native queueing gives you the same process isolation as a separate worker fleet — a bug in a background task still runs in the same process as your web handlers.
- Swallowing exceptions in the worker loop without logging or retry handling, silently dropping failed jobs.

## Try It Yourself
Add a retry mechanism to `thumbnail_worker`: on failure, push the job back onto a `thumbnail_jobs:retry` list with an attempt counter, and give up (moving it to a `thumbnail_jobs:dead` list) after three attempts.

## Further Reading
- `asyncio` official documentation, "Tasks and Coroutines"
- arq documentation (a Redis-backed, asyncio-native task queue for Python)
- Celery documentation, "Introduction to Celery" — useful as the contrasting classic model

## Key Takeaways
- Async-native task queues keep background work on the same event-loop execution model as request handling, avoiding a second runtime and serialization boundary.
- They fit short, I/O-bound tasks well; CPU-heavy work still needs a thread/process executor or a separate worker fleet to avoid blocking the event loop.
- Fire-and-forget dispatch is simplest but not durable — use a real broker-backed queue when a task must survive a restart.
- Bound concurrency and handle failures explicitly; a background task queue with no retry or dead-letter path silently loses work.
