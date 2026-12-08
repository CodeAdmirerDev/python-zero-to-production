# Day 06: Functions, Scope (LEGB), Arguments & Type Hints

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Design clean, bug-free function signatures, avoid Python's infamous mutable default trap, master LEGB scoping, and write 2026-standard type annotations.

---

## Concept 1: Function Arguments & The Mutable Default Trap

### 1. What It Is (Plain English + Analogy)
Python functions support positional arguments, keyword arguments, default values, `*args` (extra positional), `**kwargs` (extra keyword), and `/` / `*` separators:
- Arguments before `/` are **positional-only**.
- Arguments after `*` are **keyword-only** (callers *must* write `timeout=5`).

**Critical Rule:** Default argument values are evaluated **once when `def` is executed**, NOT each time the function is called!

**Analogy:** Putting `items=[]` as a default argument is like giving every customer who walks into a store the **same shared shopping cart** instead of a fresh cart. Customer #2 sees Customer #1's groceries!

### 2. Why It Is Required (What Breaks Without It)
- **State leakage across requests:** In a web API, `def add_role(role, roles=[])` leaks User A's admin roles into User B's request!
- **Unclear boolean flags:** `create_user("alice", True, False)` is unreadable. Making flags keyword-only (`*, is_admin: bool, send_email: bool`) forces clarity at call sites.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Mutable default argument + ambiguous positional booleans):**
```python
def append_item_bad(item: str, bucket: list[str] = []) -> list[str]:
    bucket.append(item)
    return bucket


print(append_item_bad("apple"))   # ['apple']
print(append_item_bad("banana"))  # ['apple', 'banana'] <-- SHARED STATE BUG!
```

**✅ GOOD (`None` sentinel for defaults + keyword-only options):**
```python
def append_item_good(item: str, *, bucket: list[str] | None = None) -> list[str]:
    target = [] if bucket is None else list(bucket)
    target.append(item)
    return target


print(append_item_good("apple"))   # ['apple']
print(append_item_good("banana"))  # ['banana'] (fresh list!)
```

**Signature Design Table:**

| Syntax | Meaning | Example Call |
| :--- | :--- | :--- |
| `def f(a, /, b)` | `a` is positional-only | `f(1, 2)` or `f(1, b=2)` |
| `def f(a, *, debug=False)` | `debug` is keyword-only | `f(1, debug=True)` |
| `def f(*args, **kwargs)` | Variable positional & keyword args | `f(1, 2, env="prod")` |

### 4. Production Best Practices
- **Never** use a mutable object (`[]`, `{}`, `set()`) as a default argument. Always use `None` and initialize inside the function. (`ruff` rule `B006` catches this automatically!)
- Use `*` to force **keyword-only** arguments for booleans and optional config flags (`timeout`, `retries`, `dry_run`).

---

## Concept 2: Scope Resolution (The LEGB Rule)

### 1. What It Is (Plain English + Analogy)
When Python sees a variable name, it searches 4 scopes in strict order (**LEGB**):
1. **L — Local:** Inside the current function.
2. **E — Enclosing:** Inside any outer (enclosing) function.
3. **G — Global:** At the top level of the current `.py` module.
4. **B — Built-in:** Python's built-in names (`len`, `print`, `ValueError`).

**Analogy:** Looking for a pen: check your pocket (**Local**), then your desk drawer (**Enclosing**), then the office supply closet (**Global**), and finally buy one at the store (**Built-in**).

### 2. Why It Is Required (What Breaks Without It)
- **Shadowing built-ins:** Naming a variable `list = [1, 2]` or `id = 5` in Local/Global scope hides Python's built-in `list()` or `id()`, causing bizarre `TypeError: 'list' object is not callable` later.
- **`UnboundLocalError`:** Assigning to a global variable inside a function makes Python treat it as local across the whole function, crashing if read before assignment.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Mutating `global` state & shadowing built-in `id`):**
```python
request_count = 0
id = "custom"  # Shadows built-in id()!


def handle_request_bad() -> None:
    global request_count  # Makes testing & concurrency a nightmare
    request_count += 1
```

**✅ GOOD (Explicit state passing / return values, zero `global` mutation):**
```python
def handle_request_good(current_count: int) -> int:
    """Pure function: takes state in, returns new state out."""
    return current_count + 1


count = 0
count = handle_request_good(count)
print(f"Updated count: {count}")
```

### 4. Production Best Practices
- Avoid `global` in production code; pass dependencies/state explicitly or encapsulate them in a class/context.
- Never name variables `id`, `list`, `dict`, `type`, `input`, or `str`.

---

## Concept 3: Modern Type Hints (2026 Standard)

### 1. What It Is (Plain English + Analogy)
Type hints (`name: str`, `-> int | None`) document what types a function expects and returns. Python doesn't enforce them at runtime by default, but static type checkers (**`mypy`**, **`pyright`**) verify them *before* your code ever runs, and IDEs use them for autocomplete.

**Analogy:** Type hints are like **road signs and weight limits on bridges**. The asphalt doesn't physically stop a 50-ton truck at compile time, but the inspector (`mypy`/`pyright`) catches the violation before the bridge collapses in production.

### 2. Why It Is Required (What Breaks Without It)
In a 50,000-line codebase, calling `get_user(id)` without type hints leaves every developer guessing: Is `id` an `int` or `str`? Can it return `None`? Without hints, `None.email` crashes in production with `AttributeError`.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Untyped or legacy Python 3.8 `typing.Optional`/`List`):**
```python
from typing import Dict, List, Optional  # Legacy boilerplate!


def find_user_bad(users, user_id):  # No idea what types go in or come out
    return users.get(user_id)
```

**✅ GOOD (Modern Python 3.10–3.14 native union `|` & built-in generics):**
```python
from collections.abc import Sequence


def average_score(scores: Sequence[float]) -> float | None:
    """Return arithmetic mean, or None if sequence is empty."""
    if not scores:
        return None
    return sum(scores) / len(scores)


result = average_score([90.0, 85.5, 92.5])
if result is not None:
    print(f"Average: {result:.2f}")
```

### 4. Production Best Practices
- Use built-in generics (`list[str]`, `dict[str, int]`) and `X | Y` unions (not legacy `typing.List`, `typing.Optional`).
- Accept **abstract types** (`Sequence[T]`, `Mapping[K, V]`, `Iterable[T]`) in function parameters when you only read them, and return **concrete types** (`list[T]`, `dict[K, V]`).
- Run `uv run mypy .` (or `pyright`) in CI/CD.

---

## Daily Practice Exercise (15 Minutes)

1. Write a function `build_url(base: str, path: str, *, https: bool = True, query: dict[str, str] | None = None) -> str` using keyword-only options and a safe `None` default.
2. Add full type hints to a function that takes a `Sequence[int]` and returns a `tuple[int, int] | None` containing `(min_val, max_val)`.
3. Run `uv run ruff check .` to verify zero warnings.
