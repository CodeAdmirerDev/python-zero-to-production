# Day 05: Loops, Comprehensions & Iteration Basics

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Write Pythonic loops using `enumerate` and `zip(strict=True)`, transform data cleanly with comprehensions, and avoid memory blowups with generator expressions.

---

## Concept 1: Pythonic Iteration (`enumerate`, `zip(strict=True)`, `for/else`)

### 1. What It Is (Plain English + Analogy)
In C/Java, you loop by manually incrementing an index `i = 0, 1, 2...`. In Python, `for` loops iterate **directly over items** (like a conveyor belt). When you need an index, use `enumerate(items)`. When pairing two sequences, use `zip(a, b, strict=True)` (Python 3.10+).

**Analogy:** Instead of pointing at shelf #0, shelf #1, shelf #2 and asking "what's on shelf `i`?", Python hands you each item directly. `enumerate` simply puts a numbered sticker on each item as it arrives.

### 2. Why It Is Required (What Breaks Without It)
- **Off-by-one bugs:** Manual `range(len(items))` indexing is noisy and error-prone.
- **Silent data truncation in `zip`:** Without `strict=True`, `zip([1, 2, 3], ["a", "b"])` silently drops `3`! In financial or ML pipelines, misaligned columns corrupt datasets silently.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (C-style indexing & unsafe `zip`):**
```python
names = ["Alice", "Bob", "Charlie"]
scores = [95, 88]  # Missing Charlie's score!

for i in range(len(names)):
    print(i + 1, names[i])

# BUG: Silently drops "Charlie" instead of failing loudly!
paired = list(zip(names, scores))
print("Silent truncation:", paired)  # [('Alice', 95), ('Bob', 88)]
```

**✅ GOOD (`enumerate` + `zip(..., strict=True)`):**
```python
names = ["Alice", "Bob", "Charlie"]
scores = [95, 88, 92]

for rank, name in enumerate(names, start=1):
    print(f"#{rank}: {name}")

# Fails loudly with ValueError if lengths don't match!
for name, score in zip(names, scores, strict=True):
    print(f"{name} -> {score}")
```

**Visual Input / Output Table:**

| Pattern | Input | Behavior | Output |
| :--- | :--- | :--- | :--- |
| `enumerate(names, start=1)` | `["Alice", "Bob"]` | Yields `(index, item)` | `(1, "Alice")`, `(2, "Bob")` |
| `zip(a, b)` (default) | `len(a)=3, len(b)=2` | Silently stops at 2 | 2 pairs (data loss!) |
| `zip(a, b, strict=True)` | `len(a)=3, len(b)=2` | Raises `ValueError` | Loud failure (safe!) |

### 4. Production Best Practices
- **Never** modify a list while iterating over it (`for x in items: items.remove(x)` skips elements!). Iterate over a copy or build a new filtered list.
- Always pass `strict=True` to `zip()` whenever inputs are expected to have equal length.

---

## Concept 2: Comprehensions (List, Dict, Set) & Readability Limits

### 1. What It Is (Plain English + Analogy)
A comprehension is a concise one-line expression that transforms and filters an iterable into a new `list`, `dict`, or `set`.
- List: `[expr for x in items if cond]`
- Dict: `{k: v for x in items if cond}`
- Set: `{expr for x in items if cond}`

**Analogy:** Instead of setting up an empty bucket, walking an assembly line, and calling `.append()` on every piece, a comprehension is a **declarative filter-and-map funnel** that produces the final bucket in one clean expression.

### 2. Why It Is Required (What Breaks Without It)
- **Boilerplate & slower loops:** Manual `.append()` loops allocate and resize repeatedly; comprehensions run the loop in optimized C bytecode (`LIST_APPEND`).
- **Over-nesting readability crash:** Nesting 3 `for` loops inside one comprehension makes code unreadable.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Verbose loop OR unreadable nested comprehension):**
```python
# Too verbose for simple transform:
emails_bad = []
users = [{"email": "ALICE@CORP.COM", "active": True}, {"email": "bob@corp.com", "active": False}]
for u in users:
    if u["active"]:
        emails_bad.append(u["email"].lower())

# Also BAD: Unreadable 3-level nested comprehension
matrix = [[[1, 2], [3, 4]], [[5, 6]]]
flat_bad = [z for x in matrix for y in x for z in y if z % 2 == 0]
```

**✅ GOOD (Clean single-level comprehension & readable helper):**
```python
users = [
    {"id": 1, "email": "ALICE@CORP.COM", "active": True},
    {"id": 2, "email": "bob@corp.com", "active": False},
    {"id": 3, "email": "CAROL@CORP.COM", "active": True},
]

# List comprehension: clean transform + filter
active_emails = [u["email"].lower() for u in users if u["active"]]

# Dict comprehension: instant ID -> email lookup table
email_by_id = {u["id"]: u["email"].lower() for u in users if u["active"]}

print("Active emails:", active_emails)  # ['alice@corp.com', 'carol@corp.com']
print("Lookup map   :", email_by_id)    # {1: 'alice@corp.com', 3: 'carol@corp.com'}
```

### 4. Production Best Practices
- **Rule of 2:** Never put more than 2 `for` clauses or complex ternary logic inside a comprehension. If it spans > 2 lines, use a normal `for` loop or helper function.
- Never use a comprehension purely for side effects (e.g., `[print(x) for x in items]`)—it builds a useless list of `None`s in memory!

---

## Concept 3: List Comprehensions vs Generator Expressions (Memory Efficiency)

### 1. What It Is (Plain English + Analogy)
- `[x * 2 for x in range(1_000_000)]` (**List comprehension**): Computes **all** 1 million items immediately and stores them in RAM.
- `(x * 2 for x in range(1_000_000))` (**Generator expression**): Computes **one item at a time on demand** (lazy evaluation), using almost zero RAM.

**Analogy:** A list comprehension is like downloading a 4GB movie before watching frame 1. A generator expression is like **Netflix streaming**—it buffers only the current frame.

### 2. Why It Is Required (What Breaks Without It)
Summing or scanning a 2GB log file with `[parse(line) for line in file]` loads the entire file into RAM and triggers an **OOM (Out Of Memory) Kill** in Docker/Kubernetes!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Allocates huge temporary list just to sum or check `any`):**
```python
# Allocates a list of 1,000,000 integers in RAM, sums it, then throws the list away!
total_bad = sum([x * x for x in range(1_000_000)])
```

**✅ GOOD (Generator expression — O(1) memory):**
```python
import sys

list_comp = [x * x for x in range(100_000)]
gen_expr = (x * x for x in range(100_000))

print(f"List RAM: {sys.getsizeof(list_comp):,} bytes")  # ~800,984 bytes
print(f"Gen  RAM: {sys.getsizeof(gen_expr):,} bytes")   # ~200 bytes!

# Pass generator directly into sum(), any(), all(), max()
total_good = sum(x * x for x in range(1_000_000))
has_large = any(x > 999_990 for x in range(1_000_000))  # Short-circuits early!
print(f"{total_good=}, {has_large=}")
```

### 4. Production Best Practices
- Whenever passing a sequence into `sum()`, `any()`, `all()`, `min()`, `max()`, or `"\n".join()`, omit the square brackets `[]` so Python streams a generator expression.
- Remember: a generator is **single-use** (exhausted after one pass). If you need to iterate twice, materialize to a `list` or `tuple`.

---

## Daily Practice Exercise (15 Minutes)

1. Given `headers = ["id", "name", "role"]` and `row = [101, "Maya", "Architect"]`, build a dict using `zip(headers, row, strict=True)`.
2. Write a dict comprehension that inverts `{ "a": 1, "b": 2, "c": 3 }` into `{ 1: "a", 2: "b", 3: "c" }`.
3. Use `any()` with a generator expression to check if any line in a list of log strings contains `"CRITICAL"` without creating an intermediate list.
