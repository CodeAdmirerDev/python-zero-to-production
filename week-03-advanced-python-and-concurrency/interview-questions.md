# Week 3 Top 10 Interview Questions (FAANG/MAANG & Top Indian MNCs)

> **Target Companies:** Google, Amazon, Meta, Microsoft, Netflix, TCS, Infosys, Wipro, Accenture, Deloitte.  
> **How to Practice:** Explain the internals clearly (e.g., *why* the GIL exists, *how* `TaskGroup` differs from `gather`) before checking the Senior/Architect answer.

---

### 1. What is the GIL (Global Interpreter Lock), why does it exist, and how do you bypass it?
*(Asked at: Google, Amazon, Meta, TCS, Infosys)*

- **Beginner Answer:** The GIL is a mutex in CPython allowing only one thread to execute Python bytecode at a time. You bypass it for CPU-bound work using `multiprocessing` (`ProcessPoolExecutor`).
- **Senior / Architect Depth:** CPython uses **reference counting** for memory management; without the GIL, every `Py_INCREF`/`Py_DECREF` would require expensive atomic operations or fine-grained locks. The GIL is **released** during OS I/O (sockets, files) and inside C-extensions (`numpy`, `polars`, `cryptography`). In Python 3.13/3.14, **PEP 703** introduces experimental free-threaded builds (`python3.13t`) using biased reference counting and deferred RC.

---

### 2. Threading vs Multiprocessing vs AsyncIO — how do you choose in production?
*(Asked at: Amazon, Microsoft, Deloitte, Accenture)*

- **Beginner Answer:** `asyncio` for high-concurrency I/O, `threading` for blocking sync I/O, `multiprocessing` for CPU-bound tasks.
- **Senior / Architect Depth:** `asyncio` uses cooperative multitasking on **1 thread** (~KB per coroutine), scaling to 10,000+ connections—ideal for FastAPI/microservices. `ThreadPoolExecutor` uses OS threads (~MB stack each, preemptive) and is best for wrapping blocking sync SDKs (`boto3`, `psycopg2`). `ProcessPoolExecutor` spawns separate OS processes (high RAM, IPC pickling overhead) for pure-Python CPU parallelism.

---

### 3. Why does `time.sleep()` or `requests.get()` inside `async def` destroy server performance?
*(Asked at: Netflix, Amazon, FastAPI backend rounds)*

- **Beginner Answer:** Because `asyncio` runs on a single-threaded Event Loop, blocking sync calls freeze the entire loop so no other coroutine can run.
- **Senior / Architect Depth:** One 500ms `requests.get()` inside an `async def` endpoint stalls **all** in-flight requests on that worker process, spiking P99 latency across unrelated endpoints. **Fix:** Use `httpx.AsyncClient` for async HTTP, or offload unavoidable sync I/O via `await asyncio.to_thread(...)`.

---

### 4. Why is `asyncio.TaskGroup` (Python 3.11+) preferred over `asyncio.gather`?
*(Asked at: Google, Meta, Senior Python rounds)*

- **Beginner Answer:** `TaskGroup` implements structured concurrency: if one task fails, it cancels all sibling tasks and guarantees all tasks finish before exiting the `async with` block.
- **Senior / Architect Depth:** `asyncio.gather()` by default leaves sibling tasks running in the background when one raises an exception (causing silent task leaks and dangling DB transactions). `TaskGroup` enforces strict lifetime scoping, cancels siblings cleanly, and surfaces multiple concurrent failures via `ExceptionGroup` (`except*`).

---

### 5. How does CPython manage memory? Explain Reference Counting vs Cyclic Garbage Collection.
*(Asked at: Microsoft, Amazon, Wipro, Infosys)*

- **Beginner Answer:** CPython primarily frees objects immediately when their reference count drops to `0`, and uses a periodic cyclic GC to clean up reference cycles (`a -> b -> a`).
- **Senior / Architect Depth:** Reference counting is deterministic (`O(1)` deallocation), but cannot collect cycles. CPython's generational cyclic GC (`gen 0`, `gen 1`, `gen 2`) tracks container objects (`list`, `dict`, `class` instances) and runs mark-and-sweep when allocation thresholds are crossed. Note: `gc` pauses can impact tail latency if millions of long-lived objects sit in `gen 2`.

---

### 6. How does `__slots__` reduce memory usage, and what are its trade-offs?
*(Asked at: Meta, Bloomberg, Deloitte)*

- **Beginner Answer:** `__slots__` replaces the per-instance `__dict__` hash table with a fixed C-level array, saving significant RAM.
- **Senior / Architect Depth:** Eliminating `__dict__` saves ~100+ bytes per instance (2–3x RAM reduction on millions of small objects) and speeds up attribute access. **Trade-offs:** (1) You cannot dynamically attach new attributes at runtime, (2) Weak references require `"__weakref__"` in `__slots__`, and (3) Multiple inheritance with multiple slotted bases can conflict.

---

### 7. What is a Descriptor in Python? Name 3 built-in Python features powered by descriptors.
*(Asked at: Google, Netflix, Senior Python rounds)*

- **Beginner Answer:** A descriptor is a class implementing `__get__`, `__set__`, or `__delete__` that customizes attribute access on another class.
- **Senior / Architect Depth:** `@property`, `@classmethod`, `@staticmethod`, and **all normal bound methods** (`obj.method` binding `self`) are descriptors! Data descriptors (defining `__get__` + `__set__`) take precedence over the instance's `__dict__` in Python's attribute lookup chain (`object.__getattribute__`).

---

### 8. When should you use `__init_subclass__` instead of a Metaclass?
*(Asked at: Amazon, Microsoft, Accenture)*

- **Beginner Answer:** `__init_subclass__` lets a base class automatically run logic whenever a subclass is created, without needing a custom metaclass.
- **Senior / Architect Depth:** Metaclasses (`class M(type):`) are hard to compose—inheriting from two classes with different metaclasses raises `TypeError: metaclass conflict` (common with `ABC` or Pydantic). `__init_subclass__` (PEP 487) handles plugin registration, validation, and attribute injection cleanly with zero metaclass conflicts.

---

### 9. Explain PEP 695 generics (`def f[T]`) and `assert_never` (`typing.Never`).
*(Asked at: Google, Stripe, Modern Typed-Python rounds)*

- **Beginner Answer:** Generics (`[T]`) preserve the input type through a function/class without losing type safety to `Any`. `assert_never` ensures all enum/union cases are handled.
- **Senior / Architect Depth:** PEP 695 (Python 3.12+) scopes type parameters lexically to the function/class without global `TypeVar` pollution. Pairing `match/case` over `Enum`/`Literal` with `assert_never(val)` turns missing-branch bugs into **static CI failures** in `mypy`/`pyright` before code ever ships.

---

### 10. How do you debug a CPU spike or memory leak in a live production Python service?
*(Asked at: FAANG SRE/Backend, Deloitte, TCS Architect rounds)*

- **Beginner Answer:** Use `cProfile` for CPU bottlenecks and `tracemalloc` for memory allocations.
- **Senior / Architect Depth:** In live production, `cProfile` adds too much overhead; attach **`py-spy`** (external sampling profiler) to generate flamegraphs with near-zero impact. For memory leaks, enable **`tracemalloc`** snapshots across requests/intervals to find growing allocation sites, inspect `gc.get_objects()` / `objgraph` for uncollected cycles or unbounded global caches, and ensure `WeakValueDictionary` or bounded `lru_cache(maxsize=...)` is used.
