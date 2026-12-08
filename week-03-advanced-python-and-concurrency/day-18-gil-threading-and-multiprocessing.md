# Day 18: The GIL, Threading, Multiprocessing & Free-Threading (PEP 703)

> **Week 3 — Advanced Python & Internals** | **Level:** Beginner to Senior Architect  
> **Goal:** Choose the right concurrency model (Threading vs Multiprocessing vs AsyncIO) based on I/O-bound vs CPU-bound workloads, and understand Python 3.13/3.14 Free-Threading.

---

## Concept 1: The GIL & I/O-Bound vs CPU-Bound Workloads

### 1. What It Is (Plain English + Analogy)
The **GIL (Global Interpreter Lock)** in standard CPython is a mutex ensuring only **one thread** executes Python bytecode at a time inside a single process (to protect reference counting from race conditions).
- **I/O-Bound** (network calls, DB queries, disk reads): Threads **release the GIL** while waiting on the OS! So `threading` / `ThreadPoolExecutor` gives huge speedups.
- **CPU-Bound** (image processing, crypto, ML math, parsing huge JSON): Threads fight over the GIL and run on 1 CPU core. Use **`ProcessPoolExecutor`** (`multiprocessing`) to use all CPU cores—or C-extensions (`numpy`, `polars`) that release the GIL!
- **2026 Note (PEP 703 Free-Threading):** Python 3.13 introduced an experimental `python3.13t` no-GIL build (maturing in 3.14+), enabling true multi-core threading for CPU-bound Python when using thread-safe C-extensions.

**Analogy:** The GIL is like **one kitchen stove** with 4 chefs (`threads`):
- If the chefs are baking cakes (**I/O-bound waiting on oven**), one chef puts a cake in and steps aside while another preps the next tray—4 chefs finish 4x faster!
- If all 4 chefs need to chop onions on **one single cutting board** (**CPU-bound**), they just take turns and finish no faster than 1 chef—you need **4 separate kitchens (`multiprocessing`)**.

### 2. Why It Is Required (What Breaks Without It)
Running CPU-heavy work in `threading` wastes context-switching overhead and runs *slower* than single-threaded code. Conversely, spawning 50 `multiprocessing` processes for simple HTTP requests wastes gigabytes of RAM!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Using `ThreadPoolExecutor` for heavy CPU-bound math in standard CPython):**
```python
from concurrent.futures import ThreadPoolExecutor


def cpu_heavy(n: int) -> int:
    return sum(i * i for i in range(n))


# In standard GIL Python, threads serialize on the GIL -> no multi-core speedup!
with ThreadPoolExecutor(max_workers=4) as pool:
    results = list(pool.map(cpu_heavy, [2_000_000] * 4))
```

**✅ GOOD (`ThreadPoolExecutor` for I/O-bound, `ProcessPoolExecutor` for CPU-bound):**
```python
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor
import time


def io_task(task_id: int) -> str:
    time.sleep(0.2)  # Simulates network/DB wait (releases the GIL!)
    return f"io-{task_id}-done"


def cpu_task(n: int) -> int:
    return sum(i * i for i in range(n))


def main() -> None:
    # 1. I/O-bound -> ThreadPoolExecutor (4 tasks of 0.2s finish in ~0.2s total!)
    t0 = time.perf_counter()
    with ThreadPoolExecutor(max_workers=4) as pool:
        io_res = list(pool.map(io_task, range(4)))
    print(f"I/O Threaded: {len(io_res)} tasks in {time.perf_counter() - t0:.2f}s")

    # 2. CPU-bound -> ProcessPoolExecutor (true multi-core parallelism)
    t1 = time.perf_counter()
    with ProcessPoolExecutor() as pool:
        cpu_res = list(pool.map(cpu_task, [2_000_000] * 4))
    print(f"CPU Multiprocess: {len(cpu_res)} tasks in {time.perf_counter() - t1:.2f}s")


if __name__ == "__main__":  # MANDATORY for ProcessPoolExecutor on Windows/macOS!
    main()
```

**Concurrency Decision Matrix (2026):**

| Workload Type | Best Tool | Why |
| :--- | :--- | :--- |
| High-concurrency I/O (100s–10,000s sockets/APIs) | **`asyncio`** | Single-thread event loop, minimal RAM |
| Blocking sync I/O libraries (`boto3`, legacy DB drivers) | **`ThreadPoolExecutor`** | Releases GIL during OS I/O |
| Pure Python CPU-bound crunching | **`ProcessPoolExecutor`** | Bypasses GIL across CPU cores |
| Matrix/DataFrame crunching | **`numpy` / `polars` / Rust ext** | Releases GIL in native C/Rust |

### 4. Production Best Practices
- **Always** guard `ProcessPoolExecutor` / `multiprocessing` with `if __name__ == "__main__":`.
- Always protect shared mutable state in threads with `threading.Lock()`—even with the GIL, compound operations like `counter += 1` are **not atomic** across bytecode instructions!
- Never spawn unbounded threads/processes; always cap `max_workers`.

---

## Daily Practice Exercise (15 Minutes)

1. Write a script demonstrating a **race condition** where 10 threads each increment a shared `counter += 1` 100,000 times without a lock, then fix it with `threading.Lock()`.
2. Benchmark 4 I/O tasks (`time.sleep(0.5)`) sequentially vs `ThreadPoolExecutor(max_workers=4)`.
