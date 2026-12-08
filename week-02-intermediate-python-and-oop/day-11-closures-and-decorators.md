# Day 11: Functional Python, Lambdas, Closures & Decorators

> **Week 2 — Intermediate Python & OOP** | **Level:** Beginner to Senior Architect  
> **Goal:** Understand first-class functions and closures, and build production-grade decorators (with `functools.wraps`) for logging, timing, and retries.

---

## Concept 1: First-Class Functions & Closures

### 1. What It Is (Plain English + Analogy)
In Python, functions are **first-class objects**: you can store them in variables, pass them as arguments, and return them from other functions.  
A **closure** is an inner function that **remembers** variables from its enclosing (outer) function's scope even after the outer function has finished executing.

**Analogy:** A closure is like a **backpack** packed by a parent before a child leaves for school. Even after the parent goes to work (outer function returns), the child (inner function) still has access to everything packed inside the backpack (enclosing variables).

### 2. Why It Is Required (What Breaks Without It)
- **Late-binding loop closure bug:** Creating lambdas/functions inside a `for` loop (`[lambda: i for i in range(3)]`) makes every lambda print `2` instead of `0, 1, 2` because they all reference the *same* loop variable `i`!
- **Why closures matter:** Decorators, FastAPI dependencies, and callback factories are all built on closures.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Late-binding closure trap in a loop):**
```python
callbacks_bad = []
for i in range(3):
    callbacks_bad.append(lambda: i)  # Captures variable `i`, NOT its current value!

print([fn() for fn in callbacks_bad])  # [2, 2, 2] <-- SURPRISE!
```

**✅ GOOD (Capture loop value via default arg OR factory function):**
```python
def make_multiplier(factor: int):
    """Closure factory: `factor` is remembered by `multiply`."""
    def multiply(value: int) -> int:
        return value * factor

    return multiply


double = make_multiplier(2)
triple = make_multiplier(3)
print(double(5), triple(5))  # 10 15

# Fixing loop capture cleanly:
callbacks_good = [lambda val=i: val for i in range(3)]
print([fn() for fn in callbacks_good])  # [0, 1, 2]
```

### 4. Production Best Practices
- Prefer `def` over complex `lambda` expressions (`ruff` `E731`: never assign `f = lambda x: ...`). Reserve `lambda` for short inline keys like `sorted(users, key=lambda u: u.age)`.

---

## Concept 2: Decorators & `functools.wraps`

### 1. What It Is (Plain English + Analogy)
A **decorator** is a function that takes another function, wraps it with extra behavior (timing, auth check, logging, caching, retries), and returns the enhanced function—using the `@decorator` syntax.

**Analogy:** A decorator is like **gift-wrapping** a box. The gift inside (your business logic) stays untouched, while the wrapping paper adds a label, ribbon, or barcode scanner (logging, timing, auth) around it.

### 2. Why It Is Required (What Breaks Without It)
- **Cross-cutting boilerplate:** Without decorators, you copy-paste timing, error logging, or auth checks into 40 different functions.
- **Forgetting `@functools.wraps(func)`:** Without `@wraps`, the decorated function loses its `__name__`, `__doc__`, and type metadata—breaking **FastAPI routing, pytest discovery, and stack traces**!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Missing `@wraps` — destroys function identity and metadata):**
```python
def log_call_bad(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper  # Forgot @wraps(func)!


@log_call_bad
def compute_tax(amount: float) -> float:
    """Compute 10% tax."""
    return amount * 0.10


print("Name:", compute_tax.__name__)  # 'wrapper' <-- WRONG!
print("Doc :", compute_tax.__doc__)   # None <-- LOST!
```

**✅ GOOD (Typed decorator with `@functools.wraps` + parameterized decorator):**
```python
import functools
import time
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")


def timed(func: Callable[P, R]) -> Callable[P, R]:
    """Measure and log execution duration of any function."""

    @functools.wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            elapsed_ms = (time.perf_counter() - start) * 1000
            print(f"[TIMING] {func.__name__} took {elapsed_ms:.2f}ms")

    return wrapper


@timed
def compute_tax(amount: float) -> float:
    """Compute 10% tax."""
    return amount * 0.10


print("Result:", compute_tax(250.0))
print("Name  :", compute_tax.__name__)  # 'compute_tax' (preserved!)
print("Doc   :", compute_tax.__doc__)   # 'Compute 10% tax.' (preserved!)
```

### 4. Production Best Practices
- **Always** apply `@functools.wraps(func)` on every decorator wrapper.
- Use `time.perf_counter()` (monotonic high-res clock), never `time.time()`, for measuring durations.
- Use built-in `@functools.lru_cache(maxsize=128)` / `@functools.cache` for pure, deterministic expensive functions—but **never** on methods of mutable objects without care (it leaks `self` references in memory!).

---

## Daily Practice Exercise (15 Minutes)

1. Write a parameterized decorator `@retry(max_attempts: int = 3)` that retries a function if it raises `ValueError` and re-raises the last exception if all attempts fail.
2. Verify `@functools.wraps` preserves `__name__` and `__doc__`.
3. Use `@functools.lru_cache(maxsize=64)` on a recursive Fibonacci function and compare runtime for `fib(35)` with and without caching.
