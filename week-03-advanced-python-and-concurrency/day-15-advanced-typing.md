# Day 15: Advanced Typing — PEP 695 Generics, `ParamSpec`, `TypeGuard` & `mypy`

> **Week 3 — Advanced Python & Internals** | **Level:** Beginner to Senior Architect  
> **Goal:** Write reusable, type-safe libraries and APIs using Python 3.12+ PEP 695 generics, `TypeGuard`, `Literal`, and strict static type checking (`mypy` / `pyright`).

---

## Concept 1: Modern Generics (PEP 695 `def f[T](...)` Syntax)

### 1. What It Is (Plain English + Analogy)
**Generics** let you write a function or class that works with **any type `T`**, while remembering the exact type `T` that was passed in so the return type stays precise (instead of turning into `Any`).  
Python 3.12+ introduced clean built-in syntax (`def first[T](items: Sequence[T]) -> T:`), replacing the noisy `TypeVar("T")` boilerplate.

**Analogy:** A generic function is like a **clear glass shipping box**. Whether you put an apple (`int`) or a laptop (`User`) inside, the box doesn't care what's inside—and when it arrives on the other end, you still know *exactly* whether you're holding an apple or a laptop (unlike an opaque `Any` box where you have to guess).

### 2. Why It Is Required (What Breaks Without It)
- **The `Any` virus:** Returning `Any` disables type checking for every downstream caller—IDE autocomplete disappears and `mypy` can't catch `user.emial` typos!
- **Duplicate functions:** Without generics, you'd have to write `first_int(list[int]) -> int` and `first_str(list[str]) -> str`.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (`Any` erases type safety; legacy `TypeVar` is noisy):**
```python
from typing import Any


def first_item_bad(items: list[Any]) -> Any:
    return items[0] if items else None


val = first_item_bad(["hello", "world"])
# mypy/IDE has NO idea `val` is `str | None`!
# val.non_existent_method() -> No static warning! Crashes at runtime!
```

**✅ GOOD (Python 3.12+ PEP 695 Generic Function & Generic Class):**
```python
from collections.abc import Sequence


def first_item[T](items: Sequence[T]) -> T | None:
    """Return first element while preserving its exact type T."""
    return items[0] if items else None


class Box[T]:
    """Generic container preserving item type T."""

    def __init__(self, value: T) -> None:
        self.value = value

    def unwrap(self) -> T:
        return self.value


name = first_item(["Alice", "Bob"])  # Static type: str | None
num_box = Box(42)                    # Static type: Box[int]
print(name, num_box.unwrap() + 8)
```

### 4. Production Best Practices
- **Never** use `Any` when you mean `object` (accepts anything, forces `isinstance` before use) or a generic `[T]` (preserves type through the call).
- Use Python 3.12+ `class Repo[T]:` and `def fn[T](...)` syntax when targeting Python ≥ 3.12.

---

## Concept 2: Type Narrowing (`TypeGuard`, `TypeIs`, `Literal`, `Never`)

### 1. What It Is (Plain English + Analogy)
**Type narrowing** is how `mypy` / `pyright` learn that a broad type (`str | int | None`) has been narrowed down to a specific type (`str`) after a check.
- `isinstance(x, str)` narrows automatically.
- **`TypeGuard[T]` / `TypeIs[T]` (3.13+)**: Custom helper functions that teach the type checker what a validation check proves!
- **`assert_never(x)` (`typing.Never`)**: Guarantees at static-check time that a `match/case` or `if/elif` covers **100% of enum/union variants**.

**Analogy:** `TypeIs` is like a **airport baggage scanner** that certifies: "Yes, everything passing through this gate is guaranteed to be `list[str]`."

### 2. Why It Is Required (What Breaks Without It)
- **Missing enum branch bugs:** When someone adds a 4th `OrderStatus.REFUNDED` to an enum, `if/elif` chains silently fall through to `else` unless `assert_never()` catches the missing case in CI!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Silent fallthrough when a new enum member is added):**
```python
from enum import StrEnum


class Status(StrEnum):
    PAID = "paid"
    FAILED = "failed"
    REFUNDED = "refunded"  # Added later!


def describe_bad(status: Status) -> str:
    if status == Status.PAID:
        return "Success"
    elif status == Status.FAILED:
        return "Error"
    return "Success"  # BUG: REFUNDED silently returns "Success"!
```

**✅ GOOD (`TypeIs` / `TypeGuard` + `assert_never` exhaustiveness check):**
```python
from enum import StrEnum
from typing import TypeGuard, assert_never


class Status(StrEnum):
    PAID = "paid"
    FAILED = "failed"
    REFUNDED = "refunded"


def describe_status(status: Status) -> str:
    match status:
        case Status.PAID:
            return "Payment succeeded"
        case Status.FAILED:
            return "Payment failed"
        case Status.REFUNDED:
            return "Payment refunded"
        case _:
            assert_never(status)  # mypy/pyright FAILS build if a Status is unhandled!


def is_str_list(val: list[object]) -> TypeGuard[list[str]]:
    return all(isinstance(item, str) for item in val)


raw: list[object] = ["a", "b"]
if is_str_list(raw):
    print(", ".join(raw))  # Static checker knows `raw` is list[str] here!
```

### 4. Production Best Practices
- Enable `strict = true` in `[tool.mypy]` inside `pyproject.toml` for new services.
- Use `assert_never()` in the default branch of `match/case` over `Enum`s and `Literal` unions so adding a new state never fails silently.

---

## Daily Practice Exercise (15 Minutes)

1. Write a generic `PaginatedResult[T]` dataclass with `items: list[T]`, `total: int`, and `page: int`.
2. Write a `TypeGuard[dict[str, str]]` helper `is_string_dict(obj: object)` and verify `mypy --strict` accepts it.
3. Add `assert_never` to a `match/case` over a 3-member `StrEnum`, temporarily comment out one `case`, and observe `mypy` catching the bug!
