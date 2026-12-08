# Day 04: Collections Deep Dive — Lists, Tuples, Sets & Dicts

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Choose the right data structure based on Big-O complexity, understand hashability, and avoid shallow-copy bugs in nested structures.

---

## Concept 1: Choosing the Right Collection (Big-O & Semantics)

### 1. What It Is (Plain English + Analogy)
Python has four built-in workhorse collections:
- **`list`**: Ordered, mutable dynamic array (`[1, 2, 3]`).
- **`tuple`**: Ordered, immutable sequence (`(1, 2, 3)`). Great for fixed records.
- **`set`**: Unordered collection of **unique, hashable** items (`{1, 2, 3}`).
- **`dict`**: Insertion-ordered key-value hash table (`{"id": 1}`).

**Analogy:**
- `list` = A numbered **train** (fast to add to the end, slow to search every car for a passenger).
- `tuple` = **Sealed concrete** (cannot add/remove cars once poured).
- `set` = A **VIP guest list** at a club (instant `O(1)` yes/no check if someone is on the list, no duplicates).
- `dict` = A **coat-check ticket system** (hand over ticket `#42`, get your exact coat back in `O(1)` time).

### 2. Why It Is Required (What Breaks Without It)
Checking `if item in my_list:` inside a loop over 100,000 items turns an `O(N)` job into `O(N²)`—taking **minutes or hours** instead of **milliseconds**. Switching `my_list` to a `set` fixes it in one line!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (`O(N²)` membership check using a `list`):**
```python
blocked_ips_list = [f"10.0.0.{i}" for i in range(50_000)]
incoming_ips = [f"10.0.0.{i}" for i in range(49_990, 50_010)]

# Scans up to 50,000 items for EVERY incoming IP!
blocked_hits = [ip for ip in incoming_ips if ip in blocked_ips_list]
```

**✅ GOOD (`O(1)` hash-table lookup using a `set`):**
```python
blocked_ips_set = {f"10.0.0.{i}" for i in range(50_000)}
incoming_ips = [f"10.0.0.{i}" for i in range(49_990, 50_010)]

# Instant O(1) lookup per IP
blocked_hits = [ip for ip in incoming_ips if ip in blocked_ips_set]
print(f"Blocked count: {len(blocked_hits)}")  # 10
```

**Big-O Cheat Sheet (CPython 3.13):**

| Operation | `list` | `tuple` | `set` | `dict` |
| :--- | :--- | :--- | :--- | :--- |
| Index access (`c[i]`) | `O(1)` | `O(1)` | N/A | `O(1)` (by key) |
| Membership (`x in c`) | **`O(N)` (slow!)** | `O(N)` | **`O(1)` avg** | **`O(1)` avg (keys)** |
| Append / Add | `O(1)` amortized | N/A (immutable) | `O(1)` avg | `O(1)` avg |
| Insert/Pop at start (`c.pop(0)`) | **`O(N)` (shifts all!)** | N/A | N/A | `O(1)` (`popitem`) |

> **Senior Tip:** Need fast `pop(0)` / FIFO queue? Use `collections.deque`, which gives `O(1)` `append` and `popleft()`.

### 4. Production Best Practices
- Use **`set`** for membership testing, deduplication, and set math (`a & b`, `a - b`).
- Use **`tuple`** for fixed-structure return values or dictionary keys (e.g., `(tenant_id, user_id)`).
- Never use `list.pop(0)` in a loop; use `collections.deque`.

---

## Concept 2: Safe Dictionary Access & Unpacking (`get`, `setdefault`, `|`)

### 1. What It Is (Plain English + Analogy)
Dictionaries are the backbone of JSON, configs, and caches in Python. Safe access patterns (`dict.get()`, `collections.defaultdict`, `collections.Counter`, and `d1 | d2` merge operator) prevent `KeyError` crashes.

**Analogy:** `d["key"]` is like demanding a package at the post office—if it's not there, the clerk slams the window (`KeyError`). `d.get("key", default)` is asking politely: "If you don't have it, just hand me this backup."

### 2. Why It Is Required (What Breaks Without It)
External APIs and user JSON payloads frequently omit optional fields. Direct `payload["phone"]` crashes production workers with `KeyError`.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Crash-prone key access & verbose counting):**
```python
counts = {}
events = ["login", "click", "login", "logout"]
for e in events:
    if e not in counts:
        counts[e] = 0
    counts[e] += 1

# Crashes with KeyError if "metadata" or "region" is missing:
# region = payload["metadata"]["region"]
```

**✅ GOOD (`Counter`, `.get()`, and `|` dict merge):**
```python
from collections import Counter

events = ["login", "click", "login", "logout"]
counts = Counter(events)
print("Counts:", dict(counts))  # {'login': 2, 'click': 1, 'logout': 1}

payload = {"user": "alice"}
region = payload.get("metadata", {}).get("region", "us-east-1")
print("Region:", region)  # us-east-1

# Merging dicts cleanly (Python 3.9+)
defaults = {"timeout": 5, "retries": 3}
overrides = {"timeout": 15}
config = defaults | overrides  # Right side wins; neither input is mutated
print("Config:", config)       # {'timeout': 15, 'retries': 3}
```

### 4. Production Best Practices
- Use `dict.get(key, default)` when a missing key is normal; use `d[key]` when a missing key is a bug you *want* to catch loudly.
- Use `collections.Counter` for frequency counting and `collections.defaultdict(list)` for grouping.

---

## Concept 3: Shallow Copy vs Deep Copy (Nested Mutability Trap)

### 1. What It Is (Plain English + Analogy)
- **Shallow copy** (`d.copy()`, `list(items)`, `items[:]`): Creates a new outer container, **but the inner nested lists/dicts are still shared references!**
- **Deep copy** (`copy.deepcopy()`): Recursively clones the outer container *and* every nested object inside it.

**Analogy:** A shallow copy is like photocopying a folder's table of contents—both folders still point to the same physical pages in the filing cabinet. A deep copy photocopies the folder *and* every single page inside.

### 2. Why It Is Required (What Breaks Without It)
Cloning a base config dictionary with `cfg = BASE_CONFIG.copy()` and modifying `cfg["db"]["host"] = "staging"` silently overwrites `BASE_CONFIG["db"]["host"]` in production!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Shallow copy leaks nested mutations):**
```python
base_config = {"env": "prod", "db": {"host": "prod-db", "port": 5432}}
test_config = base_config.copy()  # Shallow!
test_config["db"]["host"] = "test-db"

print("BASE_CONFIG corrupted:", base_config["db"]["host"])  # 'test-db' !!
```

**✅ GOOD (`copy.deepcopy` for nested mutable configs):**
```python
import copy

base_config = {"env": "prod", "db": {"host": "prod-db", "port": 5432}}
test_config = copy.deepcopy(base_config)
test_config["db"]["host"] = "test-db"

print("BASE_CONFIG safe:", base_config["db"]["host"])  # 'prod-db'
print("TEST_CONFIG     :", test_config["db"]["host"])  # 'test-db'
```

### 4. Production Best Practices
- Use `copy.deepcopy()` when cloning nested dicts/lists, or better yet, model configs as **immutable dataclasses / Pydantic models** so accidental mutation is impossible.

---

## Daily Practice Exercise (15 Minutes)

1. Given two lists of user IDs `active_users` and `paid_users`, use `set` operations (`&`, `-`, `|`) to find: (a) paid & active, (b) active but unpaid, (c) total unique users.
2. Group a list of `(department, employee_name)` tuples into a `dict[str, list[str]]` using `collections.defaultdict(list)`.
3. Demonstrate a shallow-copy bug on a nested dictionary and fix it with `copy.deepcopy`.
