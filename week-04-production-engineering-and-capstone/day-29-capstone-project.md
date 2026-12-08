# Day 29: Real-World Capstone Project — Production Async Webhook & Job Relay Service

> **Week 4 — Capstone** | **Level:** Production Architect  
> **Goal:** Combine everything from Days 1–28 into one portfolio-ready, containerized, observable, tested 2026 Python microservice.

---

## Project Brief: `pulse-relay` (Reliable Webhook Ingestion & Async Delivery Engine)

### The Business Problem
SaaS platforms (payments, CI/CD, e-commerce) receive incoming webhook events from partners, validate them, persist them idempotently, and fan them out to downstream subscriber URLs with retries, rate limiting, and dead-letter tracking—all without dropping events or blocking the API.

### Architecture Overview

```text
  Partner Webhook
        │  (POST /v1/webhooks + X-Signature)
        ▼
┌───────────────────────────────────────┐
│  FastAPI Ingress Layer                │
│  - HMAC-SHA256 constant-time verify   │
│  - Pydantic v2 schema validation      │
│  - structlog request_id correlation   │
└──────────────────┬────────────────────┘
                   │
                   ▼
┌───────────────────────────────────────┐
│  Domain & Idempotency Layer           │
│  - Protocol: EventRepository          │
│  - Dedup by event_id (idempotent!)    │
└──────────────────┬────────────────────┘
                   │ (asyncio.Queue / DB Outbox)
                   ▼
┌───────────────────────────────────────┐
│  Async Background Dispatcher          │
│  - asyncio.TaskGroup + Semaphore(10)  │
│  - Shared httpx.AsyncClient pool      │
│  - Exponential backoff + jitter       │
│  - Dead-Letter Quarantine on failure  │
└───────────────────────────────────────┘
```

---

## Required Project Structure

```text
pulse-relay/
├── pyproject.toml              # uv, ruff, mypy --strict, pytest-cov
├── uv.lock
├── Dockerfile                  # Multi-stage uv, non-root appuser
├── .github/workflows/ci.yml    # ruff + mypy + pytest gate
├── src/pulse_relay/
│   ├── __init__.py
│   ├── config.py               # pydantic-settings (SecretStr webhook secret)
│   ├── domain/
│   │   ├── models.py           # @dataclass(frozen=True, slots=True) + StrEnum
│   │   └── ports.py            # Protocol interfaces (EventRepo, Notifier)
│   ├── infra/
│   │   ├── memory_repo.py      # Or SQLAlchemy 2.0 async SQLite/Postgres repo
│   │   └── http_dispatcher.py  # httpx.AsyncClient + retry + Semaphore
│   └── api/
│       ├── main.py             # FastAPI lifespan, /healthz, /readyz, /v1/webhooks
│       └── security.py         # hmac.compare_digest signature verifier
└── tests/
    ├── test_security.py        # Constant-time HMAC tests
    ├── test_api.py             # FastAPI TestClient + lifespan + idempotency
    └── test_dispatcher.py      # httpx.MockTransport backoff + DLQ tests
```

---

## Step-by-Step Build Plan

1. **Bootstrap with `uv`:**
   ```bash
   uv init pulse-relay && cd pulse-relay
   uv add fastapi uvicorn httpx pydantic pydantic-settings structlog sqlalchemy aiosqlite
   uv add --dev pytest pytest-asyncio pytest-cov ruff mypy
   ```
2. **Configuration & Security (`config.py`, `security.py`):**
   - Load `WEBHOOK_SECRET: SecretStr` and `MAX_CONCURRENCY: int = 10` via `BaseSettings`.
   - Implement `verify_signature()` using `hmac.compare_digest`. Reject invalid signatures with `401 Unauthorized`.
3. **Domain & Repository (`domain/`, `infra/`):**
   - Model `WebhookEvent` with `Status(StrEnum)` (`PENDING`, `DELIVERED`, `DEAD_LETTERED`).
   - Enforce idempotency: if `event_id` was already ingested, return `202 Accepted` (`{"status": "duplicate_ignored"}`) without re-queueing!
4. **Async Dispatcher (`http_dispatcher.py`):**
   - Share **one** `httpx.AsyncClient` initialized in FastAPI `lifespan`.
   - Bound concurrent outbound deliveries with `asyncio.Semaphore`.
   - Retry `429`/`5xx`/timeouts up to 3 times with exponential backoff + jitter; fail fast on `400`/`404` and mark `DEAD_LETTERED`.
5. **Observability (`main.py`):**
   - Add FastAPI middleware generating a `request_id` bound to `structlog.contextvars`.
   - Expose `/healthz` (liveness) and `/readyz` (readiness).
6. **Containerize & CI (`Dockerfile`, `ci.yml`):**
   - Build a multi-stage non-root Docker image using `uv sync --frozen --no-dev`.

---

## Capstone Definition of Done Checklist

- [ ] `POST /v1/webhooks` verifies HMAC-SHA256 signature in constant time (`401` on invalid).
- [ ] Duplicate `event_id` submissions are idempotent (never dispatched twice).
- [ ] Outbound delivery uses shared `httpx.AsyncClient`, `asyncio.Semaphore`, and exponential backoff + jitter.
- [ ] Structured JSON logs include `request_id` and `event_id` (zero `print()`, zero leaked secrets).
- [ ] `uv run ruff check .` and `uv run ruff format --check .` pass with 0 warnings.
- [ ] `uv run mypy --strict src/` passes with 0 errors.
- [ ] `uv run pytest --cov=src --cov-report=term-missing` achieves **≥ 85% coverage** with zero real network calls.
- [ ] `Dockerfile` builds and runs as non-root `appuser`.
