# Day 17: Memory Management, Garbage Collection, `__slots__` & `weakref`

> **Week 3 — Advanced Python & Internals** | **Level:** Beginner to Senior Architect  
> **Goal:** Understand how CPython allocates and frees memory (Refcounting + Cyclic GC), slash object memory footprints by 50%+ with `__slots__`, and avoid memory leaks with `weakref`.

---

## Concept 1: Reference Counting + Cyclic Garbage Collector

### 1. What It Is (Plain English + Analogy)
CPython frees memory using **two mechanisms**:
1. **Reference Counting (Primary, immediate):** Every object tracks how many variables/containers point to it (`sys.getrefcount`). When the count hits `0`, CPython frees it **instantly**.
2. **Cyclic Garbage Collector (`gc`, Secondary):** Reference counting alone cannot free **reference cycles** (`a.child = b; b.parent = a`). Periodically, the generational GC (`gen 0, 1, 2`) detects unreachable cycles and frees them.

**Analogy:** Reference counting is like turning off a room's light the instant the last person walks out. Cyclic GC is a nightly janitor who checks if two empty rooms are holding each other's doors open with nobody inside the building.

### 2. Why It Is Required (What Breaks Without It)
- **Memory leaks in long-running services:** Global caches (`dict`), circular references in callbacks/listeners, or `@lru_cache` on instance methods keep refcounts `> 0` forever—slowly growing pod RAM until Kubernetes **OOMKills** your service.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Memory leak via strong references in a cache / listener registry):**
```python
class UserSession:
    def __init__(self, user_id: str) -> None:
        self.user_id = user_id


# Strong dict holds references forever even after sessions are deleted elsewhere!
active_cache_bad: dict[str, UserSession] = {}
s = UserSession("u-1")
active_cache_bad["u-1"] = s
del s  # Session is STILL trapped in `active_cache_bad` forever!
```

**✅ GOOD (`weakref.WeakValueDictionary` — auto-evicts when no strong refs remain):**
```python
import gc
import weakref


class UserSession:
    def __init__(self, user_id: str) -> None:
        self.user_id = user_id


active_cache: weakref.WeakValueDictionary[str, UserSession] = weakref.WeakValueDictionary()
session = UserSession("u-1")
active_cache["u-1"] = session
print("While alive:", list(active_cache.keys()))  # ['u-1']

del session
gc.collect()
print("After del  :", list(active_cache.keys()))  # [] (auto-freed!)
```

### 4. Production Best Practices
- Use `weakref.WeakValueDictionary` / `WeakSet` for observer registries and in-memory object caches so cached objects don't outlive their owners.
- Monitor GC pauses (`gc.get_stats()`) in latency-sensitive microservices; large in-memory caches with millions of objects trigger expensive `gen 2` GC sweeps.

---

## Concept 2: `__slots__` for High-Volume Memory Optimization

### 1. What It Is (Plain English + Analogy)
By default, every Python class instance creates a dynamic **`__dict__` hash table** to store its attributes (`self.x`, `self.y`). That hash table takes ~100+ extra bytes per object!  
Defining `__slots__ = ("x", "y")` tells Python: "This class will *only* ever have `x` and `y`—skip the `__dict__` and store them in a compact fixed C struct."

**Analogy:** A normal class gives every employee a **giant expandable filing cabinet (`__dict__`)** just in case they want to invent new folders later. `__slots__` gives them a **compact 2-slot tray**—saving massive floor space when you have 10 million employees!

### 2. Why It Is Required (What Breaks Without It)
Creating 5,000,000 `Tick` or `LogRecord` objects in RAM without `__slots__` can consume **~800 MB** instead of **~250 MB**, blowing container memory limits.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Default `__dict__` overhead on millions of small objects):**
```python
class MetricBad:
    def __init__(self, name: str, value: float, ts: int) -> None:
        self.name = name
        self.value = value
        self.ts = ts
```

**✅ GOOD (`__slots__` or `@dataclass(slots=True)`):**
```python
from dataclasses import dataclass
import sys


@dataclass
class MetricDict:
    name: str
    value: float
    ts: int


@dataclass(slots=True)
class MetricSlotted:
    name: str
    value: float
    ts: int


m1 = MetricDict("cpu", 0.75, 1700000000)
m2 = MetricSlotted("cpu", 0.75, 1700000000)

print("With __dict__:", sys.getsizeof(m1) + sys.getsizeof(m1.__dict__), "bytes")
print("With __slots__:", sys.getsizeof(m2), "bytes")
```

**Memory Comparison Table:**

| Feature | Normal Class (`__dict__`) | `__slots__` / `@dataclass(slots=True)` |
| :--- | :--- | :--- |
| Dynamic attributes (`obj.extra = 1`) | Allowed | Raises `AttributeError` (catches typos!) |
| Per-instance RAM (3 fields) | ~152–200+ bytes | ~56–64 bytes (2.5–3x smaller!) |
| Attribute lookup speed | Dict hash lookup | Direct C pointer offset (faster!) |

### 4. Production Best Practices
- Use `@dataclass(slots=True)` (Python 3.10+) by default for high-volume DTOs, events, and AST/graph nodes.
- Note: If a class using `__slots__` needs `weakref` support, include `"__weakref__"` in `__slots__`.

---

## Daily Practice Exercise (15 Minutes)

1. Measure the memory of 100,000 instances of `@dataclass` vs `@dataclass(slots=True)` using `tracemalloc`.
2. Create a `WeakValueDictionary` cache and verify that deleting the last strong reference automatically removes the entry from the cache.
