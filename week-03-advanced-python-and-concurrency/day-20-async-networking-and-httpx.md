# Day 20: Async Networking, `httpx`, Retries & Rate Limiting

> **Week 3 — Advanced Python & Internals** | **Level:** Beginner to Senior Architect  
> **Goal:** Build resilient HTTP clients using `httpx.AsyncClient` with connection pooling, explicit timeouts, exponential backoff + jitter, and circuit-breaker awareness.

---

## Concept 1: Connection Pooling & Timeouts with `httpx.AsyncClient`

### 1. What It Is (Plain English + Analogy)
`httpx` is the modern 2026 replacement for `requests`, supporting both sync and `async` APIs, HTTP/2, and strict timeouts.  
Reusing a single **`httpx.AsyncClient`** across requests enables **HTTP Keep-Alive connection pooling**—reusing open TCP/TLS connections instead of paying the handshake cost on every single request.

**Analogy:** Creating a new `AsyncClient()` per request is like **hanging up and redialing a phone call** (including TLS handshake) for every single sentence. Sharing one `AsyncClient` is keeping the line open.

### 2. Why It Is Required (What Breaks Without It)
- **Port exhaustion & latency:** Opening 1,000 new TCP/TLS sockets per second exhausts ephemeral OS ports (`TIME_WAIT`) and adds ~50–150ms per request.
- **Hanging forever:** Without explicit timeouts, a stalled upstream server holds your worker coroutine open indefinitely until your API returns 504 Gateway Timeout.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (New client per request + no timeout):**
```python
import httpx


async def fetch_bad(url: str) -> int:
    # Opens & closes a brand-new TCP/TLS connection every call!
    async with httpx.AsyncClient() as client:
        resp = await client.get(url)  # Dangerous default timeout in many libs!
        return resp.status_code
```

**✅ GOOD (Shared `AsyncClient` + explicit `Timeout` + `Limits` + `raise_for_status()`):**
```python
import asyncio
import httpx


async def fetch_all(urls: list[str]) -> list[int]:
    timeout = httpx.Timeout(connect=2.0, read=5.0, write=5.0, pool=2.0)
    limits = httpx.Limits(max_connections=20, max_keepalive_connections=10)

    async with httpx.AsyncClient(timeout=timeout, limits=limits) as client:
        async def get_one(url: str) -> int:
            resp = await client.get(url)
            resp.raise_for_status()  # Turns 4xx/5xx into httpx.HTTPStatusError!
            return resp.status_code

        async with asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(get_one(u)) for u in urls]
        return [t.result() for t in tasks]
```

### 4. Production Best Practices
- Create **one** `httpx.AsyncClient` at app startup (e.g., FastAPI `lifespan`) and close it cleanly at shutdown.
- Always configure explicit `connect` and `read` timeouts, and call `resp.raise_for_status()`.

---

## Concept 2: Exponential Backoff with Jitter (Preventing Thundering Herds)

### 1. What It Is (Plain English + Analogy)
When a downstream API returns `429 Too Many Requests` or `503 Service Unavailable`, retrying immediately hammers an already-struggling server.  
**Exponential backoff + jitter** waits `base * (2 ** attempt) + random_jitter`—and **only retries transient errors** (`5xx`, `429`, timeouts), never `400 Bad Request` or `401 Unauthorized`!

**Analogy:** If a store door is locked for 1 minute, 500 customers knocking every 0.1 seconds breaks the door. Waiting 1s, 2s, 4s plus a random few milliseconds spreads everyone out so the server can recover.

### 2. Why It Is Required (What Breaks Without It)
- **Retry storms:** Fixed-interval retries (`sleep(1)` for all 1,000 workers) create synchronized traffic spikes that keep a recovering microservice down permanently.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Retrying `400` client errors + fixed sleep without jitter):**
```python
async def call_with_retry_bad(fn):
    for _ in range(3):
        try:
            return await fn()
        except Exception:  # Retries 400 Bad Request & SyntaxError too!
            await asyncio.sleep(1)  # Fixed thundering herd!
```

**✅ GOOD (Selective transient retry + exponential backoff + full jitter):**
```python
import asyncio
import random
import httpx


RETRYABLE_STATUSES = {429, 500, 502, 503, 504}


async def get_with_retry(client: httpx.AsyncClient, url: str, *, max_attempts: int = 3) -> httpx.Response:
    for attempt in range(max_attempts):
        try:
            resp = await client.get(url)
            if resp.status_code in RETRYABLE_STATUSES and attempt < max_attempts - 1:
                raise httpx.HTTPStatusError("Transient", request=resp.request, response=resp)
            resp.raise_for_status()
            return resp
        except (httpx.TimeoutException, httpx.TransportError, httpx.HTTPStatusError) as exc:
            if isinstance(exc, httpx.HTTPStatusError) and exc.response.status_code not in RETRYABLE_STATUSES:
                raise  # Fail fast on 400/401/403/404!
            if attempt == max_attempts - 1:
                raise
            delay = (0.5 * (2**attempt)) + random.uniform(0, 0.25)
            await asyncio.sleep(delay)
    raise RuntimeError("Unreachable")
```

### 4. Production Best Practices
- Only retry **idempotent** operations (`GET`, `PUT`, `DELETE`, or `POST` with an `Idempotency-Key` header)—retrying a non-idempotent `POST /charge` can double-charge a customer!
- In production, consider `tenacity` for declarative async retry policies.

---

## Daily Practice Exercise (15 Minutes)

1. Add `httpx` to a `uv` lab (`uv add httpx`) and write an async client function that shares one `httpx.AsyncClient` with `Timeout(5.0)` across 5 concurrent requests using `TaskGroup`.
2. Implement `get_with_retry` and unit-test it with `httpx.MockTransport` returning `[503, 503, 200]` and `[400]` (verifying `400` fails immediately without retry!).
