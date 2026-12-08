# Day 21: Profiling, Benchmarking & Performance Optimization

> **Week 3 — Advanced Python & Internals** | **Level:** Beginner to Senior Architect  
> **Goal:** Measure before optimizing using `cProfile`, `pstats`, `tracemalloc`, and `timeit`—and know why algorithmic complexity (`O(N²)` → `O(N)`) beats micro-tricks every time.

---

## Concept 1: CPU & Memory Profiling (`cProfile`, `tracemalloc`)

### 1. What It Is (Plain English + Analogy)
- **`cProfile` + `pstats`**: Measures **where your code spends CPU time** (function call counts, cumulative time `cumtime`, self time `tottime`).
- **`tracemalloc`**: Built-in memory profiler that pinpoints **which exact file and line** allocated the most RAM.
- **`py-spy`** (2026 production favorite): A sampling profiler you can attach to a live running Python process in production with near-zero overhead!

**Analogy:** Optimizing code without profiling is like **guessing which pipe is leaking behind a wall and tearing down the kitchen**. A profiler is a **thermal camera** that shows the exact hot spot in 5 seconds.

### 2. Why It Is Required (What Breaks Without It)
Donald Knuth's rule: *"Premature optimization is the root of all evil."* Engineers often spend hours micro-optimizing a loop that takes 0.5% of runtime while ignoring an `O(N²)` membership check or an uncached regex compile taking 92% of runtime.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Guessing & micro-optimizing while leaving an `O(N²)` bottleneck):**
```python
def find_duplicates_bad(items: list[int]) -> list[int]:
    dupes = []
    for i, val in enumerate(items):
        if val in items[i + 1 :] and val not in dupes:  # O(N^2) slicing + linear scans!
            dupes.append(val)
    return dupes
```

**✅ GOOD (Profile with `cProfile` & `tracemalloc`, then fix algorithm to `O(N)`):**
```python
import cProfile
import pstats
import tracemalloc


def find_duplicates_fast(items: list[int]) -> list[int]:
    seen: set[int] = set()
    dupes: set[int] = set()
    for val in items:
        if val in seen:
            dupes.add(val)
        else:
            seen.add(val)
    return list(dupes)


def main() -> None:
    data = list(range(10_000)) + list(range(500))

    tracemalloc.start()
    with cProfile.Profile() as pr:
        res = find_duplicates_fast(data)
    current, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()

    print(f"Found {len(res)} dupes | Peak RAM: {peak / 1024:.1f} KB")
    pstats.Stats(pr).sort_stats("cumtime").print_stats(5)


if __name__ == "__main__":
    main()
```

### 4. Production Best Practices
- **Order of optimization:** (1) Fix algorithm/Big-O (`O(N²)` → `O(N)`), (2) Batch I/O / DB queries (eliminate N+1 queries), (3) Cache (`lru_cache` / Redis), (4) Move tight numerical loops to `numpy` / `polars` / Cython / Rust.
- Never benchmark with `time.time()`; use `time.perf_counter()` or `timeit` with warm-up runs.

---

## Daily Practice Exercise (15 Minutes)

1. Profile `find_duplicates_bad(list(range(5000)) * 2)` vs `find_duplicates_fast(list(range(5000)) * 2)` using `time.perf_counter()` and `cProfile`.
2. Use `tracemalloc.take_snapshot()` to compare peak memory of building a `list` of 100,000 normal objects vs `@dataclass(slots=True)` objects.
