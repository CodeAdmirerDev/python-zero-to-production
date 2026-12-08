# Day 30: Final Mock Interview — Coding, Internals & System Design

> **Week 4 — Graduation** | **Level:** FAANG / MAANG & Enterprise Architect  
> **Format:** Simulate a full 90-minute final loop across 3 rounds. Set a timer, solve without looking at notes first, and grade yourself against the rubric below.

---

## Round 1: Live Python Coding & Refactoring (30 Minutes)

### Prompt
You are handed the following buggy, slow, untyped legacy function from a production billing service:
```python
def process_events(events, seen=[]):
    out = []
    for e in events:
        if e["id"] not in out:
            seen.append(e["id"])
            out.append({"id": e["id"], "total": e["price"] * 1.18})
    return out
```

**Tasks:**
1. Identify **all 5 bugs / production flaws** in this snippet.
2. Rewrite it using modern 2026 Python (`Decimal`, `set` for `O(1)` dedup, `TypedDict` or `@dataclass`/`BaseModel`, safe defaults, `try/except`).
3. Write 3 `pytest` test cases covering: valid deduplication, `Decimal` precision, and invalid input handling.

### Self-Grading Rubric
- [ ] Caught **mutable default `seen=[]`**.
- [ ] Caught **`O(N²)` membership check** (`e["id"] not in out` on a list of dicts—which also never matches dicts against IDs!).
- [ ] Caught **`float` currency math (`* 1.18`)** instead of `Decimal`.
- [ ] Caught **missing type hints** and **missing `KeyError`/validation handling**.
- [ ] Provided clean `pytest` tests with `@pytest.mark.parametrize`.

---

## Round 2: Python Internals & Concurrency Deep Dive (25 Minutes)

Answer each question in under 2 minutes without notes:

1. **Scenario:** Your FastAPI service's P99 latency spiked from 20ms to 4,000ms after a developer added a PDF-generation endpoint. Memory is fine, CPU is at 100% on 1 core. **What happened, and how do you prove & fix it?**
   - *Expected Senior Answer:* Someone ran CPU-bound or blocking sync code inside an `async def` route, blocking the single-threaded Event Loop. Prove it with `py-spy` flamegraph or `asyncio` debug mode (`slow callback`). Fix by offloading CPU work to `ProcessPoolExecutor` (or a background worker queue like Celery/ARQ), or `asyncio.to_thread` if it was blocking I/O.

2. **Scenario:** Your Kubernetes pod's RAM climbs steadily by 50 MB/hour until `OOMKilled`, even though traffic is constant. **How do you diagnose and fix it?**
   - *Expected Senior Answer:* Take periodic `tracemalloc` snapshots to identify the growing allocation site. Common culprits: unbounded global dict/cache, `@lru_cache` on instance methods holding `self`, or observer registries holding strong references instead of `WeakValueDictionary`.

3. **Scenario:** Explain why `zip(a, b)` without `strict=True`, `dict.copy()` on nested configs, and `except Exception: pass` are banned in your team's code reviews.
   - *Expected Senior Answer:* Silent truncation (`zip`), shared nested mutation (`dict.copy()`), and swallowed bugs/hidden failures (`except: pass`).

---

## Round 3: System Design — "Design a High-Throughput Notification Service in Python" (35 Minutes)

### Prompt
Design a multi-tenant notification platform (Email, SMS, Push, Webhooks) handling **5,000 notifications/second** with strict tenant rate limits, zero lost messages, and full observability.

### Architecture Checklist (Hit Every Point!)
- [ ] **API Gateway / Ingress:** FastAPI (async) behind load balancer; validates payload with Pydantic v2; returns `202 Accepted` in `<50ms` (never sends email synchronously in HTTP request!).
- [ ] **Reliability / No Dual-Write:** Transactional **Outbox Pattern** in Postgres (or atomic enqueue) + idempotency key (`tenant_id + idempotency_key` `UNIQUE` constraint).
- [ ] **Queue & Workers:** Partitioned queue (Kafka / SQS / Redis Streams) consumed by async Python workers using `asyncio.TaskGroup` + `Semaphore` per provider.
- [ ] **Provider Abstraction:** `NotificationChannel(Protocol)` with Strategy registry (`email`, `sms`, `webhook`) + shared `httpx.AsyncClient` connection pools.
- [ ] **Resilience:** Exponential backoff + full jitter for `429`/`5xx`, circuit breaker per downstream vendor, Dead Letter Queue (DLQ) for poison pills.
- [ ] **Observability & Security:** `structlog` JSON logs with `trace_id`/`tenant_id` (PII masked), Prometheus latency/error histograms, non-root `uv` Docker containers.

---

## Congratulations!
If you completed Days 1–30, all 4 weeks of Practice Labs, and this Final Mock Interview, you have the full mental model and hands-on toolkit of a **2026 Senior Python Engineer**.
