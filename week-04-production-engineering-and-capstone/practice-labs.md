# Week 4 Practice Labs: Production Engineering & System Design (Easy → Medium → Difficult)

> **Instructions:** Create a `uv` project (`uv init week4-labs && cd week4-labs && uv add fastapi httpx pydantic pydantic-settings structlog sqlalchemy aiosqlite && uv add --dev pytest pytest-asyncio ruff mypy`). Complete all three labs and verify every **Definition of Done** item.

---

## Lab 1 (Easy): FastAPI Health, Settings & Request-ID Middleware

### Real-World Scenario
Before deploying a microservice to Kubernetes, platform engineering requires:
1. Fail-fast `Settings(BaseSettings)` loading `APP_ENV`, `APP_PORT`, and `APP_API_KEY: SecretStr`.
2. A FastAPI app with `lifespan`, `/healthz` (liveness), and `/readyz` (readiness).
3. HTTP middleware that reads or generates `X-Request-ID`, binds it to `structlog.contextvars`, logs `request_completed` as JSON, and returns `X-Request-ID` in the response header.

### Step-by-Step Tips to Solve
1. Generate a UUID with `str(uuid.uuid4())` if `request.headers.get("X-Request-ID")` is absent.
2. Call `structlog.contextvars.clear_contextvars()` and `bind_contextvars(request_id=req_id)` at the start of middleware.
3. Wrap `response = await call_next(request)` in `try/finally` (or time it with `time.perf_counter()`), set `response.headers["X-Request-ID"] = req_id`, and log duration.
4. Test with `with TestClient(app) as client:` and verify `X-Request-ID` round-trips cleanly.

### Definition of Done
- [ ] Missing `APP_API_KEY` fails fast on startup (`ValidationError`).
- [ ] `SecretStr` never prints the raw key in logs.
- [ ] Every HTTP response includes `X-Request-ID` and emits a structured JSON log line.
- [ ] `uv run pytest` and `uv run ruff check .` pass cleanly.

---

## Lab 2 (Medium): Async SQLAlchemy 2.0 Repository without N+1 Queries

### Real-World Scenario
Build an async `OrderRepository` backed by SQLAlchemy 2.0 (`sqlite+aiosqlite:///:memory:` for tests) with `Order` and `OrderItem` models:
1. Implement `create_order(customer: str, skus: list[str]) -> Order`.
2. Implement `list_orders_with_items(limit: int = 20) -> list[Order]` using `selectinload(Order.items)`.
3. Prove via SQLAlchemy query-counter event listener (`before_cursor_execute`) in `pytest` that fetching 10 orders with 5 items each executes **at most 2 SQL SELECT queries** (not 11!).

### Step-by-Step Tips to Solve
1. Create `async_sessionmaker(engine, expire_on_commit=False)`.
2. Use `select(Order).options(selectinload(Order.items)).limit(limit)`.
3. In your test, attach `@event.listens_for(engine.sync_engine, "before_cursor_execute")` to count `SELECT` statements and assert `select_count <= 2`.

### Definition of Done
- [ ] `expire_on_commit=False` is configured; accessing `order.items` after commit never raises `MissingGreenlet`.
- [ ] Query count assertion proves **no N+1** (`<= 2` SELECTs for 10 orders).
- [ ] `mypy --strict` passes cleanly.

---

## Lab 3 (Difficult): Secure Webhook Receiver + Multi-Stage Docker + CI Gate

### Real-World Scenario
Build a mini production service combining:
1. `POST /v1/events` verifying `X-Signature-256` (`sha256=<hex>`) using `hmac.compare_digest`.
2. Idempotent in-memory `EventStore` (or SQLite `UNIQUE` constraint) returning `202` for new events and `200` (`duplicate_ignored`) for repeated `event_id`s.
3. A multi-stage `Dockerfile` using `uv sync --frozen --no-dev` and running as non-root `appuser`.
4. A `.github/workflows/ci.yml` enforcing `ruff check`, `ruff format --check`, `mypy`, and `pytest`.

### Step-by-Step Tips to Solve
1. Read raw body bytes in FastAPI via `raw_body = await request.body()` *before* Pydantic parsing so HMAC verification matches the exact bytes sent!
2. Validate JSON afterward with `WebhookPayload.model_validate_json(raw_body)`.
3. Test valid signature, tampered body (`401`), and duplicate `event_id` (`200` idempotent).

### Definition of Done
- [ ] HMAC verification uses raw request bytes + `hmac.compare_digest`.
- [ ] Duplicate `event_id` is idempotent.
- [ ] `Dockerfile` is multi-stage, frozen, and non-root (`USER appuser`).
- [ ] `ci.yml` runs `ruff`, `mypy`, and `pytest`.
