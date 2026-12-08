# Day 19: AsyncIO Deep Dive — Event Loop, `TaskGroup` & Backpressure

> **Week 3 — Advanced Python & Internals** | **Level:** Beginner to Senior Architect  
> **Goal:** Understand cooperative multitasking, avoid blocking the event loop, and write leak-free structured concurrency with `asyncio.TaskGroup` and `asyncio.Semaphore`.

---

## Concept 1: Coroutines, Event Loop & Never Blocking the Loop

### 1. What It Is (Plain English + Analogy)
`asyncio` runs **thousands of concurrent tasks on a single thread** using an **Event Loop**.
- `async def` defines a **coroutine**.
- `await` voluntarily pauses the current task while waiting for I/O (network/DB), letting the Event Loop switch to another ready task.
- **Golden Rule:** Because there is only **one** thread running the loop, calling blocking sync code (`time.sleep()`, `requests.get()`, heavy CPU math) freezes **every single request** in your entire server!

**Analogy:** `asyncio` is a **chess grandmaster playing 20 opponents simultaneously**. She makes a move on Board 1 (`await`), walks to Board 2 while Opponent 1 thinks, makes a move there, etc. If she stops to read a 500-page book (`time.sleep(10)`), all 20 boards freeze!

### 2. Why It Is Required (What Breaks Without It)
Putting `requests.get()` or `time.sleep()` inside an `async def` FastAPI endpoint kills throughput: instead of handling 2,000 concurrent users, your server handles 1 user at a time!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Sequential `await` in a loop OR blocking `time.sleep` inside `async def`):**
```python
import asyncio
import time


async def fetch_user_bad(uid: int) -> str:
    time.sleep(0.2)  # BLOCKS THE ENTIRE EVENT LOOP!
    return f"user-{uid}"


async def main_bad() -> None:
    # Also BAD: awaiting one-by-one runs sequentially (0.6s instead of 0.2s)!
    r1 = await fetch_user_bad(1)
    r2 = await fetch_user_bad(2)
    r3 = await fetch_user_bad(3)
    print(r1, r2, r3)
```

**✅ GOOD (Non-blocking `asyncio.sleep` + `asyncio.to_thread` for legacy sync libs):**
```python
import asyncio
import time


def legacy_blocking_sdk(x: int) -> int:
    time.sleep(0.2)  # Sync I/O library you can't rewrite
    return x * 2


async def fetch_async(uid: int) -> str:
    await asyncio.sleep(0.2)  # Yields control back to Event Loop!
    return f"user-{uid}"


async def main() -> None:
    t0 = time.perf_counter()
    # Offload legacy sync I/O safely with asyncio.to_thread!
    results = await asyncio.gather(
        fetch_async(1),
        fetch_async(2),
        asyncio.to_thread(legacy_blocking_sdk, 21),
    )
    print(f"Results: {results} in {time.perf_counter() - t0:.2f}s")


asyncio.run(main())
```

### 4. Production Best Practices
- **Never** call `time.sleep()`, `requests`, or sync DB drivers directly inside `async def`. Wrap unavoidable sync I/O in `await asyncio.to_thread(...)`.
- In development/tests, enable `asyncio.run(main(), debug=True)` to get automatic warnings for slow callbacks blocking the event loop (`>100ms`).

---

## Concept 2: Structured Concurrency (`asyncio.TaskGroup`) & `Semaphore` Backpressure

### 1. What It Is (Plain English + Analogy)
- **`asyncio.TaskGroup()` (Python 3.11+)** is the modern replacement for `asyncio.gather()`. If any task inside a `TaskGroup` raises an exception, it **automatically cancels all sibling tasks** and raises an `ExceptionGroup`—preventing orphaned background tasks!
- **`asyncio.Semaphore(limit)`** caps how many tasks run concurrently (backpressure) so you don't DDoS your own database or downstream API.
- **`asyncio.timeout(seconds)` (Python 3.11+)** enforces hard deadlines cleanly.

**Analogy:** `TaskGroup` is a **mountain climbing rope team**: if one climber falls, the whole team halts together instead of leaving someone dangling. `Semaphore(10)` is a **bouncer** allowing at most 10 people into a room at once.

### 2. Why It Is Required (What Breaks Without It)
- **Fire-and-forget leaks:** Calling `asyncio.create_task()` without keeping a reference lets Python's GC destroy the task mid-flight or swallow exceptions silently!
- **Thundering herd:** Firing 5,000 concurrent coroutines at Postgres with `gather()` exhausts DB connection pools (`too many clients`).

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Unbounded concurrency + orphaned fire-and-forget task):**
```python
async def process_all_bad(urls: list[str]) -> None:
    for url in urls:
        asyncio.create_task(fetch_async(1))  # Orphaned! Can be GC'd! Exceptions lost!
```

**✅ GOOD (`TaskGroup` + `Semaphore` + `asyncio.timeout`):**
```python
import asyncio


async def call_api(sem: asyncio.Semaphore, item_id: int) -> str:
    async with sem:  # Max 3 concurrent calls!
        await asyncio.sleep(0.1)
        return f"ok-{item_id}"


async def main() -> None:
    sem = asyncio.Semaphore(3)
    try:
        async with asyncio.timeout(2.0):
            async with asyncio.TaskGroup() as tg:
                tasks = [tg.create_task(call_api(sem, i)) for i in range(10)]
        results = [t.result() for t in tasks]
        print("All completed:", len(results))
    except* ValueError as eg:
        print("Handled ValueError group:", eg.exceptions)


asyncio.run(main())
```

### 4. Production Best Practices
- Prefer **`asyncio.TaskGroup()`** over `asyncio.gather()` in Python 3.11+ for structured cancellation and zero task leaks.
- **Always** bound fan-out concurrency with `asyncio.Semaphore(max_concurrency)` and wrap external I/O in `asyncio.timeout(...)`.

---

## Daily Practice Exercise (15 Minutes)

1. Write an async script that simulates fetching 20 pages with `asyncio.TaskGroup()` and an `asyncio.Semaphore(5)` so at most 5 run concurrently.
2. Wrap the `TaskGroup` in `asyncio.timeout(0.5)` and observe clean `TimeoutError` cancellation when tasks sleep `1.0s`.
