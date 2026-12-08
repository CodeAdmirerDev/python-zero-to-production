# Day 13: Context Managers & Resource Lifecycle

> **Week 2 — Intermediate Python & OOP** | **Level:** Beginner to Senior Architect  
> **Goal:** Guarantee deterministic cleanup of files, DB transactions, locks, and timers using `__enter__`/`__exit__`, `@contextmanager`, and `contextlib.ExitStack`.

---

## Concept 1: The Context Manager Protocol (`__enter__` & `__exit__`)

### 1. What It Is (Plain English + Analogy)
A **context manager** is any object that works with the `with` statement. It defines setup (`__enter__`) and guaranteed teardown (`__exit__`)—even if an exception is raised inside the `with` block.

**Analogy:** A context manager is like a **hotel keycard power slot**: when you insert the card (`__enter__`), the room lights turn on; when you leave (`__exit__`), the power shuts off automatically—even if you rushed out in an emergency (exception).

### 2. Why It Is Required (What Breaks Without It)
- **Resource leaks:** Forgetting `conn.close()` or `lock.release()` on an exception path exhausts database connection pools or causes permanent **deadlocks**!
- **Partial DB writes:** Without transactional context managers (`commit` on success, `rollback` on exception), failed requests leave half-written corrupt data in your database.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Manual acquire/release — leaks lock if an error occurs):**
```python
class FakeLock:
    def acquire(self) -> None: print("Lock acquired")
    def release(self) -> None: print("Lock released")


lock = FakeLock()
lock.acquire()
# If work() raises ValueError here, lock.release() is NEVER called -> DEADLOCK!
# work()
lock.release()
```

**✅ GOOD (Class-based context manager with `__enter__` / `__exit__`):**
```python
import time
from types import TracebackType


class TimerContext:
    """Measure elapsed wall time for a code block."""

    def __init__(self, label: str) -> None:
        self.label = label
        self.start = 0.0

    def __enter__(self) -> "TimerContext":
        self.start = time.perf_counter()
        return self

    def __exit__(
        self,
        exc_type: type[BaseException] | None,
        exc_val: BaseException | None,
        exc_tb: TracebackType | None,
    ) -> bool:
        elapsed_ms = (time.perf_counter() - self.start) * 1000
        status = "FAILED" if exc_type else "OK"
        print(f"[{self.label}] {status} in {elapsed_ms:.2f}ms")
        return False  # False = do NOT suppress exceptions!


with TimerContext("db-query"):
    sum(range(100_000))
```

### 4. Production Best Practices
- **Always return `False` (or `None`) from `__exit__`** unless you intentionally want to swallow an exception—swallowing exceptions silently is a major anti-pattern.

---

## Concept 2: `@contextmanager` & `contextlib.ExitStack`

### 1. What It Is (Plain English + Analogy)
- **`@contextlib.contextmanager`** lets you write a context manager as a simple generator function (`setup` → `yield resource` → `finally: cleanup`) without writing a whole class.
- **`contextlib.ExitStack`** lets you dynamically manage a *variable number* of context managers (e.g., opening N files from a list) cleanly.

**Analogy:** `@contextmanager` is a **lightweight pop-up tent** instead of building a full cabin (class). `ExitStack` is a **master keychain** that unlocks N doors and guarantees all N doors lock again in reverse order when you leave.

### 2. Why It Is Required (What Breaks Without It)
- **Forgetting `try ... finally:` inside `@contextmanager`:** If the `with` body raises an exception, code after `yield` is **skipped** unless wrapped in `try: yield finally: cleanup()`!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (`@contextmanager` without `try/finally` — leaks on exception!):**
```python
from contextlib import contextmanager


@contextmanager
def db_session_bad():
    print("OPEN connection")
    yield "conn"
    print("CLOSE connection")  # SKIPPED if caller raises an exception!
```

**✅ GOOD (`@contextmanager` with `try/except/else/finally` + `ExitStack`):**
```python
from collections.abc import Iterator
from contextlib import ExitStack, contextmanager


@contextmanager
def db_transaction() -> Iterator[list[str]]:
    tx_log: list[str] = []
    print("BEGIN transaction")
    try:
        yield tx_log
    except Exception:
        print("ROLLBACK transaction")
        raise
    else:
        print(f"COMMIT transaction ({len(tx_log)} ops)")
    finally:
        print("RELEASE connection")


with db_transaction() as ops:
    ops.append("INSERT user")

# Dynamic number of context managers with ExitStack:
with ExitStack() as stack:
    tx1 = stack.enter_context(db_transaction())
    tx2 = stack.enter_context(db_transaction())
    tx1.append("op1")
    tx2.append("op2")
```

### 4. Production Best Practices
- **Always** wrap `yield` in `try ... finally:` inside `@contextmanager`.
- Use `contextlib.suppress(FileNotFoundError)` instead of `try: path.unlink() except FileNotFoundError: pass`.
- Use `ExitStack` (or `AsyncExitStack` in Week 3) whenever you enter a dynamic list of resources.

---

## Daily Practice Exercise (15 Minutes)

1. Write a `@contextmanager` named `temp_env(key: str, value: str)` that temporarily sets `os.environ[key] = value` and restores the original value (or deletes it if it wasn't set) in `finally:`.
2. Test that restoration still works even when an exception is raised inside the `with` block.
3. Try `contextlib.suppress(FileNotFoundError)` when deleting a non-existent `Path`.
