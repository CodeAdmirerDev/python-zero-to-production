# Week 2 Top 10 Interview Questions (FAANG/MAANG & Top Indian MNCs)

> **Target Companies:** Google, Amazon, Meta, Microsoft, Netflix, TCS, Infosys, Wipro, Accenture, Deloitte.  
> **How to Practice:** State your answer clearly in 60–90 seconds, then check the Senior/Architect depth and follow-up traps.

---

### 1. What is the difference between `__repr__` and `__str__`? When is each called?
*(Asked at: Amazon, TCS, Infosys, Accenture)*

- **Beginner Answer:** `__str__` is for human-readable output (`print(obj)`, `str(obj)`), while `__repr__` is for unambiguous developer/debugging output (`repr(obj)`, debugger, containers like `[obj]`).
- **Senior / Architect Depth:** If a class only implements `__repr__`, Python falls back to `__repr__` when `str(obj)` is called—but NOT the reverse! In production logging, containers (`list[Order]`, `dict`) always call `__repr__` on their elements. So **always implement `__repr__`** first.

---

### 2. Why does Python's `Protocol` (PEP 544) often beat `abc.ABC` in modern architectures?
*(Asked at: Google, Meta, Microsoft)*

- **Beginner Answer:** `ABC` requires explicit inheritance (`class X(Base):`), whereas `Protocol` uses structural ("duck") typing—any class with matching methods satisfies the interface without inheriting.
- **Senior / Architect Depth:** `Protocol` enables **zero-coupling boundaries**: you can define a `Protocol` in your domain layer for a third-party SDK (like `boto3` or `httpx`) without modifying or subclassing the third-party code, and write lightweight in-memory fakes for unit tests with full `mypy`/`pyright` verification. Use `ABC` only when you need shared template methods or runtime instantiation enforcement.

---

### 3. Explain Python's MRO (Method Resolution Order) and the Diamond Problem.
*(Asked at: Amazon, Deloitte, Wipro, TCS)*

- **Beginner Answer:** When a class inherits from multiple parents (`class D(B, C):`), MRO defines the exact order Python searches for methods, ensuring `super()` visits each class only once.
- **Senior / Architect Depth:** Python uses **C3 Linearization** (`D.__mro__`), which preserves local precedence (left-to-right in `class D(B, C)`) and monotonicity. Using `super().__init__()` cooperatively across all classes in the hierarchy ensures the shared base class (`A`) is initialized **exactly once**, avoiding duplicate initialization bugs.

---

### 4. Compare `@dataclass`, `NamedTuple`, and Pydantic `BaseModel`. When do you use each?
*(Asked at: Google, Fintech/Payments rounds, Accenture, Deloitte)*

- **Beginner Answer:** `NamedTuple` is an immutable tuple with named fields; `@dataclass` generates `__init__`/`__repr__`/`__eq__` for general classes; Pydantic `BaseModel` validates and parses data at runtime.
- **Senior / Architect Depth:** `@dataclass(frozen=True, slots=True)` has minimal overhead and is ideal for **trusted internal domain objects**. Pydantic v2 (`BaseModel`, Rust-powered `pydantic-core`) performs runtime coercion and validation, making it ideal for **untrusted external boundaries** (HTTP JSON, webhooks, env config). Using Pydantic inside tight inner loops adds unnecessary validation cost; validate once at the boundary.

---

### 5. What is a Decorator, and why is `@functools.wraps(func)` mandatory in production?
*(Asked at: Amazon, Microsoft, Infosys, TCS)*

- **Beginner Answer:** A decorator wraps a function to add behavior before/after it runs without changing the function's source code.
- **Senior / Architect Depth:** Without `@functools.wraps(func)`, the returned `wrapper` replaces the original function's `__name__`, `__doc__`, `__annotations__`, and `__wrapped__`. This breaks **FastAPI route registration, `pytest` test discovery, Sphinx docs, and `inspect.signature`**. `@wraps` copies that metadata and sets `__wrapped__` so debuggers and tools can unwrap it.

---

### 6. What is the late-binding closure bug in Python loops, and how do you fix it?
*(Asked at: Google, Meta, Wipro)*

- **Beginner Answer:** Creating lambdas/functions inside `for i in range(3): funcs.append(lambda: i)` causes every function to return `2` because `i` is looked up when the function is *called*, not when it is *created*.
- **Senior / Architect Depth:** Closures capture **cell references** to enclosing variables, not snapshots of their values. Fix it by binding the value as a default argument (`lambda val=i: val`) or using a factory function (`def make_fn(val): return lambda: val`), which creates a new scope per iteration.

---

### 7. How do Generators (`yield`) work under the hood, and what is `yield from` used for?
*(Asked at: Netflix, Amazon, Deloitte)*

- **Beginner Answer:** `yield` pauses a function, returns a value, and remembers its local state for the next `next()` call. `yield from` delegates iteration to a sub-generator.
- **Senior / Architect Depth:** Calling a generator function returns a generator object holding a suspended **stack frame** (`gi_frame`) and instruction pointer (`gi_lasti`), using `O(1)` memory instead of `O(N)` lists. `yield from` establishes a transparent bidirectional channel for values, `.send()`, `.throw()`, and `StopIteration` return values between caller and sub-generator.

---

### 8. Why must `@contextmanager` always wrap `yield` in `try ... finally:`?
*(Asked at: Microsoft, Accenture, Infosys)*

- **Beginner Answer:** If an exception happens inside the `with` block, Python throws that exception at the `yield` line. Without `try ... finally:`, cleanup code after `yield` is skipped!
- **Senior / Architect Depth:** In production, skipping cleanup leaks database connections, file descriptors, or distributed locks under error conditions—causing cascading outages. Wrapping `yield` in `try ... except: rollback(); raise ... finally: close()` guarantees deterministic teardown.

---

### 9. In `pytest`, when should you use a `Protocol` fake vs `unittest.mock.patch`?
*(Asked at: Google, Amazon, Senior SDET/Backend rounds)*

- **Beginner Answer:** `patch` replaces an object/function by import path during a test, while a fake is a lightweight test implementation of an interface.
- **Senior / Architect Depth:** Overusing `patch("module.Class.method")` couples tests tightly to internal implementation details and breaks silently during refactors (especially if someone imports a symbol differently). Injecting dependencies via a **`Protocol`** and passing an in-memory fake keeps tests fast, refactoring-safe, and readable. Reserve `monkeypatch` / `patch` for legacy code you can't inject into or environment variables (`monkeypatch.setenv`).

---

### 10. Why should `__hash__` NEVER be implemented on a mutable object if it's based on mutable fields?
*(Asked at: Meta, Google, TCS Digital)*

- **Beginner Answer:** If an object's fields change after you put it in a `set` or `dict`, its hash changes and Python can no longer find it in the hash table.
- **Senior / Architect Depth:** Python `dict`/`set` store entries in buckets indexed by `hash(key)`. Mutating a key changes its hash while leaving it stranded in the old bucket—causing `key in my_set` to return `False` even though the object is still inside! That's why Python automatically sets `__hash__ = None` whenever you define `__eq__` without `__hash__`, and why `@dataclass(frozen=True)` is required to safely generate `__hash__`.
