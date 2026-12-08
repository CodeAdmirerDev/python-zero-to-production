# Week 3 Practice Labs: Concurrency, Typing & Performance (Easy → Medium → Difficult)

> **Instructions:** Create a `uv` project (`uv init week3-labs && cd week3-labs && uv add httpx && uv add --dev pytest pytest-asyncio ruff mypy`). Complete all three labs and verify every **Definition of Done** checklist item.

---

## Lab 1 (Easy): Memory-Optimized Slotted Event Store + `WeakValueDictionary` Cache

### Real-World Scenario
Your telemetry pipeline ingests millions of `TelemetryPoint` objects per minute and caches active device sessions in RAM. Build:
1. A `@dataclass(frozen=True, slots=True)` `TelemetryPoint(device_id: str, ts: int, value: float)`.
2. A `SessionCache` backed by `weakref.WeakValueDictionary[str, DeviceSession]` so expired sessions are automatically garbage-collected without manual eviction.
3. A `tracemalloc` benchmark script comparing 100,000 slotted vs non-slotted `TelemetryPoint` objects.

### Step-by-Step Tips to Solve
1. Create two dataclasses (`PointNormal` without slots, `PointSlotted` with `slots=True`).
2. Wrap creation of 100,000 instances in `tracemalloc.start()` / `get_traced_memory()` / `stop()`.
3. Create `class DeviceSession:` (without `slots`, or with `"__weakref__"` in `__slots__`!).
4. Store a session in `WeakValueDictionary`, delete the strong reference, call `gc.collect()`, and assert `len(cache) == 0`.

### Definition of Done
- [ ] Slotted class uses measurably less peak RAM than non-slotted class.
- [ ] `WeakValueDictionary` auto-evicts `DeviceSession` when strong references are deleted.
- [ ] `mypy --strict` passes with zero errors.

---

## Lab 2 (Medium): Rate-Limited Async Scraper with `TaskGroup`, `Semaphore` & `httpx`

### Real-World Scenario
You need to fetch metadata from 25 API endpoints concurrently without overwhelming the target server or leaking connections. Build an async fetcher using:
1. A single shared `httpx.AsyncClient` with `Timeout(connect=2.0, read=5.0)` and `Limits(max_connections=10)`.
2. `asyncio.TaskGroup()` + `asyncio.Semaphore(5)` so at most 5 requests are in flight at once.
3. Selective exponential backoff with jitter for `429`/`503` responses (fail fast on `404`/`400`).
4. A `pytest` + `pytest-asyncio` suite using `httpx.MockTransport` (zero real network calls!).

### Step-by-Step Tips to Solve
1. Write `async def fetch_one(client: httpx.AsyncClient, sem: asyncio.Semaphore, url: str) -> dict:` using `async with sem:`.
2. Reuse the exponential backoff + jitter pattern from Day 20.
3. In `tests/test_fetcher.py`, create a `httpx.MockTransport` handler that counts max concurrent in-flight requests (using an `in_flight` counter) and verifies it never exceeds `5`.

### Definition of Done
- [ ] Single `AsyncClient` is shared across all 25 requests.
- [ ] `MockTransport` test proves concurrency never exceeds `Semaphore(5)`.
- [ ] `503` is retried with backoff; `404` fails immediately without retry.
- [ ] `uv run pytest` and `uv run ruff check .` pass cleanly.

---

## Lab 3 (Difficult): Hybrid CPU + I/O Pipeline & Profiler Optimization

### Real-World Scenario
A document-indexing service downloads 20 text payloads asynchronously (`I/O-bound`), then runs an expensive pure-Python word-frequency + checksum computation (`CPU-bound`) on each payload.
1. Write an initial naive version that blocks the event loop or uses `O(N²)` duplicate/word scanning, and profile it with `cProfile` + `time.perf_counter()`.
2. Refactor to a **hybrid architecture**:
   - Async `TaskGroup` + `Semaphore` for the I/O phase.
   - `ProcessPoolExecutor` (or `loop.run_in_executor(process_pool, ...)`) for the CPU-bound phase.
   - `O(N)` `collections.Counter` / `set` logic instead of `O(N²)`.
3. Verify the optimized pipeline is measurably faster and passes strict `mypy` and `pytest`.

### Step-by-Step Tips to Solve
1. Keep the CPU worker function at module top-level (required for `ProcessPoolExecutor` pickling on Windows/macOS).
2. Guard the entry point with `if __name__ == "__main__":`.
3. Use `loop = asyncio.get_running_loop()` and `await loop.run_in_executor(pool, cpu_worker, payload)`.
4. Print before/after wall-clock time and `cProfile` top-5 cumulative functions.

### Definition of Done
- [ ] Event loop is never blocked during CPU work (`run_in_executor` with `ProcessPoolExecutor`).
- [ ] `O(N²)` hotspot is replaced with `O(N)` `Counter`/`set` logic.
- [ ] `if __name__ == "__main__":` guard is present so Windows/macOS `spawn` works cleanly.
- [ ] `uv run mypy --strict .` and `uv run ruff check .` pass with 0 errors.
