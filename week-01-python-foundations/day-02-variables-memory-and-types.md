# Day 02: Variables, Memory References, Mutability & Core Data Types

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Understand how Python variables actually point to objects in memory, why mutability causes the #1 beginner bug, and which numeric/text types to use in production.

---

## Concept 1: Variables as Labels (Object References, `id()`, `is` vs `==`)

### 1. What It Is (Plain English + Analogy)
In languages like C or Java, a variable is a **box** in memory where you put a value.  
In Python, **a variable is NOT a box — it is a sticky-note label attached to an object floating in memory.** Multiple labels can point to the exact same object.

- `==` checks **value equality** ("Do these two objects look the same?").
- `is` checks **identity equality** ("Are these two labels stuck to the exact same object in memory?").

**Analogy:** Two people can own identical red Toyota Camrys (`car_a == car_b` is `True`), but they are two separate physical cars (`car_a is car_b` is `False`). If both you and your spouse share one key to the same car, then `your_car is spouse_car` is `True`.

### 2. Why It Is Required (What Breaks Without It)
- **Accidental mutation across functions:** If you pass a list to a function and modify it, the caller's list changes too—causing phantom data corruption.
- **Wrong `is` comparisons:** Using `x is 1000` instead of `x == 1000` can return `True` for small integers (`-5` to `256` due to CPython interning) and `False` for `1000`—creating bugs that pass tests with small numbers and fail in production!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Using `is` for value comparison):**
```python
user_id = 1000
expected_id = int("1000")

# BUG: `is` checks memory address, NOT numeric value!
if user_id is expected_id:
    print("Match!")
else:
    print("Mismatch!")  # Prints Mismatch! Because 1000 is not interned
```

**✅ GOOD (`==` for values, `is` ONLY for `None` / singletons):**
```python
user_id = 1000
expected_id = int("1000")
optional_token: str | None = None

print("Value equal:", user_id == expected_id)       # True
print("Same object:", user_id is expected_id)       # False
print("id(user_id):", id(user_id), "id(expected_id):", id(expected_id))

# Always use `is None` / `is not None`
if optional_token is None:
    print("No token provided")
```

**Visual Memory & Output Table:**

| Expression | What Python Checks | Result | Safe in Production? |
| :--- | :--- | :--- | :--- |
| `256 is int("256")` | Memory address (interned `-5..256`) | `True` (accident!) | ❌ Never rely on this |
| `1000 is int("1000")` | Memory address (different objects) | `False` | ❌ Bug |
| `1000 == int("1000")` | Numeric value | `True` | ✅ Yes |
| `x is None` | Singleton identity | `True` / `False` | ✅ Always use for `None` |

### 4. Production Best Practices
- **Rule of thumb:** Use `is` / `is not` **only** for `None`, `True`, `False`, or custom sentinel objects. Use `==` for everything else.
- Never write `if x == None:` (linter `E711`); custom classes can override `__eq__` and lie, whereas `is None` cannot be spoofed.

---

## Concept 2: Mutability vs Immutability

### 1. What It Is (Plain English + Analogy)
- **Immutable objects** (`int`, `float`, `str`, `tuple`, `bytes`, `frozenset`): Once created, their internal state can **never** change. Any "modification" creates a brand-new object.
- **Mutable objects** (`list`, `dict`, `set`, `bytearray`): Their contents can be changed in-place without changing their memory address (`id()`).

**Analogy:**
- **Immutable (`str` / `tuple`)** is like a **printed book**: to fix a typo, you must print a new edition.
- **Mutable (`list` / `dict`)** is like a **whiteboard**: you can erase and rewrite items on the same board.

### 2. Why It Is Required (What Breaks Without It)
- **Shared state bugs:** Modifying a mutable `dict` or `list` shared between two services/functions silently corrupts upstream data.
- **Hashability:** Python `dict` keys and `set` elements **must** be immutable (hashable). If a key could mutate after insertion, its hash would change and Python could never find it again.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Mutating caller's list unintentionally):**
```python
def add_audit_tag_bad(tags: list[str]) -> list[str]:
    tags.append("audited")  # Mutates the caller's original list in place!
    return tags


original = ["prod", "api"]
updated = add_audit_tag_bad(original)
print("original:", original)  # ['prod', 'api', 'audited'] <-- SURPRISE!
```

**✅ GOOD (Pure function returning a new list, or explicit copy):**
```python
def add_audit_tag_good(tags: list[str]) -> list[str]:
    return [*tags, "audited"]  # Creates a new list; original stays untouched


original = ["prod", "api"]
updated = add_audit_tag_good(original)
print("original:", original)  # ['prod', 'api']
print("updated :", updated)   # ['prod', 'api', 'audited']
```

### 4. Production Best Practices
- Prefer **returning new objects** or using immutable types (`tuple`, `frozenset`, `frozen=True` dataclasses) for configuration and DTOs.
- When a function *must* mutate an argument in place (for memory efficiency on huge lists), document it clearly and return `None` (like `list.sort()` does).

---

## Concept 3: Core Data Types & The Floating-Point Money Trap

### 1. What It Is (Plain English + Analogy)
Python's core primitive types are:
- `int`: Arbitrary-precision integers (never overflows like 32-bit/64-bit `int` in C/Java!).
- `float`: IEEE 754 64-bit binary floating-point numbers (fast, approximate).
- `Decimal` (from `decimal` module): Exact base-10 arithmetic for finance.
- `bool`: Subclass of `int` (`True == 1`, `False == 0`).
- `str`: Immutable sequence of Unicode code points (UTF-8 aware).
- `bytes`: Raw immutable binary data (network packets, files).

**Analogy:** `float` is like measuring ingredients with a kitchen scoop—fast and great for cooking/physics, slightly imprecise. `Decimal` is like a bank's accounting ledger—exact down to the last cent.

### 2. Why It Is Required (What Breaks Without It)
Using `float` for money causes classic rounding errors (`0.1 + 0.2 == 0.30000000000000004`), which fails reconciliation checks in banking, e-commerce carts, and tax calculations.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Using `float` for currency):**
```python
price = 0.10
tax = 0.20
total = price + tax
print(f"Total: {total}")           # 0.30000000000000004
print("Exact 0.30?", total == 0.30)  # False! Payment check fails!
```

**✅ GOOD (Using `Decimal` initialized from strings, or integer cents):**
```python
from decimal import ROUND_HALF_UP, Decimal

price = Decimal("0.10")  # Always pass strings, NEVER floats, to Decimal()!
tax = Decimal("0.20")
total = (price + tax).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

print(f"Total: {total}")                    # 0.30
print("Exact 0.30?", total == Decimal("0.30"))  # True
```

### 4. Production Best Practices
- **Never** construct `Decimal(0.1)` from a `float`—that captures the binary inaccuracy! Always use `Decimal("0.1")` or store money in **integer minor units** (e.g., `1050` cents instead of `$10.50`).
- Always distinguish `str` (text) from `bytes` (raw I/O) at system boundaries (decode on input, encode on output with explicit `encoding="utf-8"`).

---

## Daily Practice Exercise (15 Minutes)

1. Write a script that demonstrates why `a = [1, 2]; b = a; b.append(3)` changes `a`, and show how `b = a.copy()` prevents it.
2. Calculate the compound interest on `$1000.00` at `5.25%` over 3 years using both `float` and `Decimal`, and print the difference.
3. Verify that `isinstance(True, int)` is `True` and explain in a comment why `type(x) is bool` is safer than `isinstance(x, int)` when distinguishing booleans from integers.
