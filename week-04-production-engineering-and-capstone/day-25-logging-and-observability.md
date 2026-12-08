# Day 25: Structured Logging (`structlog`) & OpenTelemetry Observability

> **Week 4 — Production Engineering & System Design** | **Level:** Beginner to Senior Architect  
> **Goal:** Replace useless `print()` statements with machine-parseable JSON structured logs, correlation/request IDs, and OpenTelemetry tracing concepts.

---

## Concept 1: Structured JSON Logging (`structlog`) & Correlation IDs

### 1. What It Is (Plain English + Analogy)
- **Unstructured logging:** `print("User failed")` — impossible to filter by `user_id` or `tenant_id` across 20 containers in Datadog/ELK/Grafana Loki.
- **Structured logging (`structlog`):** Emits **JSON objects** (`{"event": "payment_failed", "order_id": "ord-9", "request_id": "req-abc"}`) and uses Python's `contextvars` to automatically attach `request_id` to every log line in an async request!

**Analogy:** Unstructured logs are like **loose handwritten sticky notes** thrown in a box. Structured JSON logs are **indexed spreadsheet rows**—you can filter `status >= 500 AND tenant == "acme"` across 10 million logs in 0.2 seconds.

### 2. Why It Is Required (What Breaks Without It)
During a 2:00 AM production outage with 1,000 requests/second, interleaved `print()` lines from concurrent coroutines make it impossible to trace which log line belongs to which failing request!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (`print()` debugging + leaking PII/secrets):**
```python
def charge_card_bad(user_id: str, card_number: str) -> None:
    print(f"Charging {user_id} card={card_number}")  # Unstructured AND leaks PCI card data!
```

**✅ GOOD (`structlog` JSON logging + `contextvars` request correlation):**
```python
import logging
import structlog

structlog.configure(
    processors=[
        structlog.contextvars.merge_contextvars,
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso", utc=True),
        structlog.processors.JSONRenderer(),
    ],
    wrapper_class=structlog.make_filtering_bound_logger(logging.INFO),
)

logger = structlog.get_logger()


def handle_payment(order_id: str, amount_cents: int) -> None:
    # Bind request-scoped context once (e.g., in FastAPI middleware)
    structlog.contextvars.clear_contextvars()
    structlog.contextvars.bind_contextvars(request_id="req-9942", order_id=order_id)

    logger.info("payment_started", amount_cents=amount_cents)
    logger.info("payment_succeeded", gateway="stripe")


handle_payment("ord-501", 2499)
```

**Sample JSON Output:**
```json
{"request_id": "req-9942", "order_id": "ord-501", "amount_cents": 2499, "event": "payment_started", "level": "info", "timestamp": "2026-12-08T09:45:00.123456Z"}
```

### 4. Production Best Practices
- **Never** log passwords, JWTs, API keys, or full credit card numbers.
- Bind `request_id` / `trace_id` in FastAPI middleware using `structlog.contextvars` (which is `asyncio`-safe!).
- Pair structured logs with the **Three Pillars of Observability**:
  1. **Logs** (`structlog` JSON) — *what happened*.
  2. **Metrics** (Prometheus / OpenTelemetry counters & histograms: P50/P95/P99 latency, error rate).
  3. **Traces** (OpenTelemetry `traceparent` across microservices) — *where time was spent*.

---

## Daily Practice Exercise (15 Minutes)

1. Install `structlog` (`uv add structlog`) and configure JSON output with ISO UTC timestamps.
2. Simulate two concurrent `asyncio` tasks that each bind a different `request_id` via `structlog.contextvars.bind_contextvars` and verify their logs never bleed `request_id` into each other!
