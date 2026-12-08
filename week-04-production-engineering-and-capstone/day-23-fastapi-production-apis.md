# Day 23: Building Production APIs with FastAPI & Pydantic v2

> **Week 4 — Production Engineering & System Design** | **Level:** Beginner to Senior Architect  
> **Goal:** Build high-throughput, well-structured FastAPI services using `lifespan` resource management, `Depends()` injection, RFC 9457 error schemas, and health/readiness probes.

---

## Concept 1: `lifespan`, Dependency Injection (`Depends`) & Async/Sync Rules

### 1. What It Is (Plain English + Analogy)
- **`lifespan`** (an `@asynccontextmanager` passed to `FastAPI(lifespan=lifespan)`) initializes shared resources (DB pools, `httpx.AsyncClient`, ML models) **once at startup** and closes them **gracefully at shutdown**.
- **`Depends()`** injects per-request dependencies (auth user, DB session, settings) cleanly into route handlers.
- **Sync vs Async routes:** FastAPI runs `async def` routes directly on the Event Loop, and automatically runs `def` (sync) routes in a bounded threadpool!

**Analogy:** `lifespan` is opening the restaurant kitchen in the morning (turn on ovens, stock fridge) and shutting it down at night. `Depends()` is the waiter handing each chef only the ingredients needed for that specific table's order.

### 2. Why It Is Required (What Breaks Without It)
- **Connection exhaustion:** Creating a new `httpx.AsyncClient` or DB engine inside every route leaks sockets under load.
- **Event loop freeze:** Declaring `async def endpoint():` and calling a blocking sync DB driver inside it stalls all concurrent requests!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Deprecated `@app.on_event`, blocking `time.sleep` in `async def`, raw `dict` I/O):**
```python
import time
from fastapi import FastAPI

app_bad = FastAPI()


@app_bad.get("/users/{user_id}")
async def get_user_bad(user_id: str) -> dict:
    time.sleep(0.5)  # BLOCKS ENTIRE EVENT LOOP!
    return {"id": user_id}  # Untyped dict; no OpenAPI schema!
```

**✅ GOOD (`lifespan` + typed Pydantic schemas + `Depends()` + `/health`):**
```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from typing import Annotated

import httpx
from fastapi import Depends, FastAPI, Request, status
from pydantic import BaseModel, Field


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    # Startup: create shared connection pool once
    app.state.http = httpx.AsyncClient(timeout=httpx.Timeout(5.0))
    yield
    # Shutdown: drain & close cleanly
    await app.state.http.aclose()


app = FastAPI(title="Orders API", version="1.0.0", lifespan=lifespan)


def get_http_client(request: Request) -> httpx.AsyncClient:
    return request.app.state.http  # type: ignore[no-any-return]


class CreateOrderIn(BaseModel):
    sku: str = Field(min_length=3, max_length=32)
    qty: int = Field(gt=0, le=100)


class OrderOut(BaseModel):
    order_id: str
    sku: str
    qty: int


@app.get("/healthz", status_code=status.HTTP_200_OK)
async def healthz() -> dict[str, str]:
    return {"status": "ok"}


@app.post("/v1/orders", response_model=OrderOut, status_code=status.HTTP_201_CREATED)
async def create_order(
    payload: CreateOrderIn,
    http: Annotated[httpx.AsyncClient, Depends(get_http_client)],
) -> OrderOut:
    # `http` is ready for downstream calls without creating new pools!
    _ = http
    return OrderOut(order_id="ord-1001", sku=payload.sku, qty=payload.qty)
```

### 4. Production Best Practices
- Always separate **`/healthz` (liveness)**—fast, no DB calls—from **`/readyz` (readiness)**—verifies DB/Redis connectivity before Kubernetes routes traffic.
- Always define explicit `response_model` schemas so internal DB fields (like `password_hash`) can never leak accidentally!
- Use global exception handlers (`@app.exception_handler(DomainError)`) to return consistent **RFC 9457 Problem Details** JSON (`type`, `title`, `status`, `detail`) instead of raw 500 tracebacks.

---

## Daily Practice Exercise (15 Minutes)

1. Add `fastapi` and `httpx` (`uv add fastapi`), and write a minimal FastAPI app with `lifespan`, `/healthz`, and `POST /v1/items`.
2. Test it in `pytest` using `fastapi.testclient.TestClient(app)` (with `with TestClient(app) as client:` so `lifespan` runs!).
