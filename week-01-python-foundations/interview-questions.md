# Week 1 Top 10 Interview Questions (FAANG/MAANG & Top Indian MNCs)

> **Target Companies:** Google, Amazon, Meta, Microsoft, Netflix, TCS, Infosys, Wipro, Accenture, Deloitte.  
> **How to Practice:** Answer each question out loud in 60–90 seconds *before* reading the Senior/Architect answer.

---

### 1. What is the difference between `is` and `==` in Python? Why does `a = 256; b = 256; a is b` return `True`, while `1000 is int("1000")` returns `False`?
*(Asked at: Amazon, TCS, Infosys, Deloitte)*

- **Beginner Answer:** `==` compares **values** ("do they look equal?"), while `is` compares **memory identity** ("are they the exact same object in memory?").
- **Senior / Architect Depth:** CPython pre-allocates (interns) small integers from `-5` to `256` at startup as a memory optimization. So `256` always points to the same singleton object. Larger integers like `1000` created dynamically at runtime live at different memory addresses. **Rule:** Always use `is` *only* for `None`, `True`, `False`, or custom sentinels; use `==` for everything else.

---

### 2. Explain the Mutable Default Argument trap in Python. How does it happen and how do you fix it?
*(Asked at: Google, Meta, Wipro, Accenture)*

- **Beginner Answer:** If you write `def add_item(x, items=[])`, Python creates that `[]` list **once** when the function is defined, not every time it is called. So every call shares and mutates the same list.
- **Senior / Architect Depth:** Default values are stored in `func.__defaults__` at `def` execution time. In multi-request services (FastAPI/Django), this causes cross-request data leaks. **Fix:** Use `items: list[str] | None = None` and initialize `items = [] if items is None else list(items)` inside the body. Linters like `ruff` (`B006`) catch this automatically.

---

### 3. What is the difference between a `list`, `tuple`, `set`, and `dict`? Compare their lookup time complexity.
*(Asked at: Amazon, Microsoft, TCS, Infosys)*

- **Beginner Answer:** `list` is ordered & mutable; `tuple` is ordered & immutable; `set` stores unique items with no order; `dict` stores key-value pairs.
- **Senior / Architect Depth:**
  - `list` / `tuple` membership (`x in c`) is **`O(N)`** linear scan.
  - `set` / `dict` lookup (`x in c`) is **`O(1)` average** via open-addressing hash tables (requiring hashable/immutable keys).
  - Since Python 3.7+, `dict` is guaranteed to preserve insertion order using a compact two-array design (saving ~20–25% RAM over older Python).
  - **Follow-up trap:** Why can't a `list` be a `dict` key? Because `list` is mutable and unhashable (`__hash__ = None`); mutating a key would break the hash bucket invariant.

---

### 4. Explain Shallow Copy vs Deep Copy. When does `dict.copy()` fail?
*(Asked at: Deloitte, Accenture, Amazon)*

- **Beginner Answer:** A shallow copy creates a new outer container, but nested objects inside it are still shared references. A deep copy recursively clones everything inside.
- **Senior / Architect Depth:** `d.copy()`, `list(x)`, and `x[:]` are all shallow. If `d = {"db": {"host": "prod"}}`, `d2 = d.copy(); d2["db"]["host"] = "dev"` mutates `d`! Use `copy.deepcopy(d)` for nested mutable structures—or better, use immutable `frozen=True` dataclasses / Pydantic models to eliminate defensive copying overhead.

---

### 5. Why should you NEVER use `float` for financial/currency calculations? What should you use instead?
*(Asked at: JP Morgan, Goldman Sachs, Deloitte, Infosys)*

- **Beginner Answer:** `float` uses binary (base-2) representation, so numbers like `0.1 + 0.2` produce `0.30000000000000004`, failing exact equality checks.
- **Senior / Architect Depth:** Use `decimal.Decimal` initialized from **strings** (`Decimal("0.10")`, never `Decimal(0.1)`) with explicit `ROUND_HALF_UP` / `ROUND_HALF_EVEN` (banker's rounding), OR store amounts in **integer minor units** (e.g., cents/paise as `int`) and format only at the UI/API boundary.

---

### 6. How does Python's LEGB scope resolution work? What causes `UnboundLocalError`?
*(Asked at: Google, Wipro, TCS)*

- **Beginner Answer:** Python looks up names in **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in order.
- **Senior / Architect Depth:** Scope is determined **statically at compile time**, not dynamically at runtime. If a function assigns `x += 1` anywhere in its body without `global x` or `nonlocal x`, Python marks `x` as Local for the *entire* function—so reading `x` before assignment raises `UnboundLocalError`.

---

### 7. Compare List Comprehensions vs Generator Expressions. When would you choose each?
*(Asked at: Meta, Amazon, Accenture)*

- **Beginner Answer:** List comprehensions (`[...]`) build the entire list in memory immediately. Generator expressions (`(...)`) yield items one by one lazily.
- **Senior / Architect Depth:** List comprehensions use `O(N)` memory and are faster when you need random indexing, `len()`, or multiple iterations. Generator expressions use `O(1)` memory, enable short-circuiting (`any()`, `all()`), and prevent OOM crashes when streaming gigabytes of logs/rows into `sum()`, `max()`, or file writers.

---

### 8. What is the difference between `EAFP` and `LBYL` in Python error handling?
*(Asked at: Microsoft, Infosys, Deloitte)*

- **Beginner Answer:** **LBYL** (*Look Before You Leap*) checks conditions first (`if key in d:`). **EAFP** (*Easier to Ask for Forgiveness than Permission*) tries the action and catches the exception (`try: ... except KeyError:`).
- **Senior / Architect Depth:** Python favors EAFP because: (1) it avoids **TOCTOU** (Time-of-Check to Time-of-Use) race conditions in file/network I/O (`os.path.exists()` followed by `open()` can still fail if another process deletes the file in between), and (2) `try` blocks in Python 3.11+ have **zero-cost** overhead when no exception is raised!

---

### 9. What does `if __name__ == "__main__":` do, and why is it critical in production?
*(Asked at: TCS, Wipro, Amazon)*

- **Beginner Answer:** It ensures code inside that block only runs when the file is executed directly (`python app.py`), not when imported by another file.
- **Senior / Architect Depth:** Beyond clean module reuse and unit testing, it is **mandatory** for `multiprocessing` on Windows/macOS (which use `spawn`, re-importing the main module in every child process). Without it, spawning workers triggers an infinite recursive process bomb!

---

### 10. How do `uv` and `ruff` improve upon traditional `pip`/`venv`/`flake8`/`black` in 2026?
*(Asked at: Modern startups, Google, Fintech & Platform Engineering rounds)*

- **Beginner Answer:** `uv` replaces `pip` + `venv` with a much faster single tool and lockfile (`uv.lock`). `ruff` replaces Flake8, Black, and isort with one ultra-fast linter + formatter.
- **Senior / Architect Depth:** Both are written in Rust, cutting CI/CD pipeline times by 10–100x. `uv` provides deterministic, cross-platform dependency resolution (`uv.lock`), manages Python interpreter versions (`uv python install`), and enforces reproducible builds (`uv sync --frozen`) in Docker—eliminating "works on my machine" drift.
