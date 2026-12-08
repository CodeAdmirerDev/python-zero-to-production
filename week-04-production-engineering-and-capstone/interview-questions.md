# Week 4 Top 10 Interview Questions (FAANG/MAANG & Top Indian MNCs)

> **Target Companies:** Google, Amazon, Meta, Microsoft, Netflix, TCS, Infosys, Wipro, Accenture, Deloitte.  
> **Focus:** FastAPI, Async DBs, System Design, Security, Observability, Containers & Architecture.

---

### 1. In FastAPI, what is the difference between `async def` and `def` route handlers? When does `def` outperform `async def`?
*(Asked at: Netflix, Amazon, Senior FastAPI rounds)*

- **Beginner Answer:** `async def` runs on the Event Loop (`await`), while `def` runs in a background threadpool.
- **Senior / Architect Depth:** If you have a blocking sync library (`pymongo`, `boto3`, `psycopg2`) and put it inside `async def`, it freezes the entire Event Loop! Putting it inside a plain `def` route lets FastAPI automatically dispatch it to AnyIO's worker threadpool (default 40 threads), keeping the Event Loop responsive. Conversely, pure async I/O (`httpx`, `asyncpg`) in `async def` scales to thousands of concurrent connections without thread overhead.

---

### 2. Why did FastAPI deprecate `@app.on_event("startup")` in favor of `lifespan`?
*(Asked at: Modern Python Backend rounds, Deloitte)*

- **Beginner Answer:** `lifespan` uses one `@asynccontextmanager` for both startup and shutdown, making resource cleanup cleaner.
- **Senior / Architect Depth:** With `@on_event("startup")` and `@on_event("shutdown")`, shared state had to be stuffed into globals or `app.state` across two disconnected functions, making error handling and `TestClient` lifecycle brittle. `lifespan` scopes resources (DB pools, `httpx.AsyncClient`) inside a single `try ... yield ... finally:` block, guaranteeing teardown even if startup fails midway.

---

### 3. What is the N+1 query problem in ORMs (SQLAlchemy), and how do you fix it in async Python?
*(Asked at: Amazon, Meta, TCS, Infosys, Accenture)*

- **Beginner Answer:** Fetching N parent rows in 1 query, then lazily fetching each parent's children in N separate queries (N+1 total). Fix it with eager loading (`selectinload` or `joinedload`).
- **Senior / Architect Depth:** In async SQLAlchemy 2.0, lazy loading doesn't just hurt latency—it **crashes** with `MissingGreenlet` because implicit sync I/O inside `await` is disallowed. Use `selectinload()` for one-to-many collections (emits 2 queries using `WHERE id IN (...)`, avoiding Cartesian row explosion) and `joinedload()` for many-to-one single parents.

---

### 4. Why is `hmac.compare_digest()` required instead of `==` when verifying API keys or webhook signatures?
*(Asked at: Google, Stripe, Security-focused backend rounds)*

- **Beginner Answer:** `==` stops comparing at the first mismatched character, leaking timing clues. `hmac.compare_digest` always takes the same time.
- **Senior / Architect Depth:** Standard string `==` short-circuits, allowing attackers to perform **timing side-channel attacks** over the network to recover HMAC signatures or static tokens byte-by-byte. `hmac.compare_digest` performs constant-time comparison across the full buffer. Also note: always compute HMAC over the **raw request bytes**, never re-serialized JSON (key ordering/whitespace changes the hash!).

---

### 5. Why is `pickle.loads()` on untrusted input a Critical RCE vulnerability?
*(Asked at: Microsoft, Deloitte, AppSec rounds)*

- **Beginner Answer:** `pickle` can execute arbitrary Python code during deserialization, allowing attackers to run OS commands on your server.
- **Senior / Architect Depth:** Python's pickle VM supports the `__reduce__` protocol, which instructs the unpickler to call arbitrary callables (like `os.system` or `subprocess.Popen`) while reconstructing objects. **Never** unpickle data from HTTP requests, cookies, Redis keys writable by clients, or external queues—use JSON + Pydantic v2 or Protobuf/MessagePack.

---

### 6. How do `structlog` + `contextvars` solve async log correlation?
*(Asked at: Amazon, Observability/SRE rounds, Wipro)*

- **Beginner Answer:** `contextvars` stores per-task context (like `request_id`) safely across `await` boundaries, and `structlog` automatically merges it into every JSON log line.
- **Senior / Architect Depth:** Unlike `threading.local()` (which breaks when multiple `asyncio` coroutines share one thread!), Python's `contextvars.ContextVar` is natively tracked per coroutine task by the Event Loop. Binding `request_id` / `tenant_id` in middleware lets engineers filter distributed JSON logs cleanly in ELK/Datadog without passing `request_id` as a parameter to 50 functions.

---

### 7. What is the Dual-Write problem in microservices, and how does the Transactional Outbox Pattern solve it?
*(Asked at: Google, Amazon, Principal/Architect rounds)*

- **Beginner Answer:** Writing to a database and then publishing to a message queue (Kafka/SQS) can fail in between, leaving them out of sync. The Outbox Pattern writes the event to a DB table in the same transaction.
- **Senior / Architect Depth:** Two-phase commits (2PC) across Postgres and Kafka/SQS don't scale. With the **Transactional Outbox Pattern**, the business entity and an `outbox_events` row are committed **atomically in one ACID transaction**. A separate relay worker (or Debezium CDC) polls/streams `outbox_events` and publishes to the broker with at-least-once delivery—paired with **idempotent consumers**.

---

### 8. How do you make a background worker or webhook consumer Idempotent?
*(Asked at: Stripe, Razorpay, Amazon, Deloitte)*

- **Beginner Answer:** Track a unique `idempotency_key` (or `event_id`) so if the same job is delivered twice, the second run is safely ignored.
- **Senior / Architect Depth:** In-memory `set`s fail across multiple pods or restarts. In production, enforce idempotency atomically at the database layer using a **`UNIQUE` constraint** on `(tenant_id, idempotency_key)` with `INSERT ... ON CONFLICT DO NOTHING RETURNING id` (Postgres), or Redis `SET key value NX EX ttl` for short-lived deduplication, before executing external side effects.

---

### 9. Explain Multi-Stage Docker builds with `uv`—why do they matter in production?
*(Asked at: DevOps / Platform / Backend rounds, TCS, Infosys)*

- **Beginner Answer:** Stage 1 installs build tools and dependencies; Stage 2 copies only the final `.venv` and app code into a slim image running as a non-root user.
- **Senior / Architect Depth:** Multi-stage builds shrink image size (faster Kubernetes pod autoscaling pulls), exclude compilers/git/secrets from the runtime image (smaller CVE surface), enforce deterministic builds via `uv sync --frozen --no-dev`, pre-compile bytecode (`UV_COMPILE_BYTECODE=1`), and adhere to least-privilege security via non-root `USER appuser`.

---

### 10. How do you distinguish `/healthz` (Liveness) from `/readyz` (Readiness) in Kubernetes?
*(Asked at: Google, Netflix, Accenture, Cloud-Native Python rounds)*

- **Beginner Answer:** `/healthz` checks if the process is alive; `/readyz` checks if the app is ready to serve traffic (e.g., DB/Redis reachable).
- **Senior / Architect Depth:** **Never** put a database check inside `/healthz`! If Postgres has a 5-second hiccup and `/healthz` fails, Kubernetes will **restart all your app pods** simultaneously, creating a thundering herd that takes down the DB permanently when pods reboot! Keep `/healthz` purely local (returns `200 OK` if event loop responds), and use `/readyz` to check critical dependencies so Kubernetes simply stops routing new traffic until dependencies recover.
