# Day 12: Iterators, Generators & `itertools`

> **Week 2 — Intermediate Python & OOP** | **Level:** Beginner to Senior Architect  
> **Goal:** Build memory-constant (`O(1)` RAM) streaming data pipelines using the iterator protocol, `yield` / `yield from`, and `itertools`.

---

## Concept 1: The Iterator Protocol (`__iter__` & `__next__`)

### 1. What It Is (Plain English + Analogy)
- An **Iterable** is anything you can loop over (`list`, `str`, `dict`, `Path.open()`). It implements `__iter__()`, which returns an Iterator.
- An **Iterator** is a stateful bookmark that remembers where it is and produces the next item on `next(it)` until it raises `StopIteration`.

**Analogy:** A book is an **Iterable**. A physical **bookmark** is an **Iterator**—you can place two bookmarks in the same book at different pages, and each bookmark tracks its own `next()` page independently.

### 2. Why It Is Required (What Breaks Without It)
Understanding iterables vs iterators explains why:
- A `list` can be looped over 10 times (each `for` creates a fresh iterator).
- A file handle or generator is an **iterator** (single-pass)—looping over it a second time yields **zero items** silently!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Assuming a generator/iterator can be iterated twice):**
```python
def get_events():
    yield "start"
    yield "finish"


events = get_events()
print("First pass :", list(events))  # ['start', 'finish']
print("Second pass:", list(events))  # [] <-- EXHAUSTED SILENTLY!
```

**✅ GOOD (Explicitly understanding `iter()` / `next()` and single-pass behavior):**
```python
class Countdown:
    """Custom iterable/iterator counting down from `start` to 1."""

    def __init__(self, start: int) -> None:
        self.current = start

    def __iter__(self) -> "Countdown":
        return self

    def __next__(self) -> int:
        if self.current <= 0:
            raise StopIteration
        val = self.current
        self.current -= 1
        return val


print(list(Countdown(5)))  # [5, 4, 3, 2, 1]
```

### 4. Production Best Practices
- If a function accepts `items: Iterable[T]` and iterates over `items` **more than once** (e.g., `len(items)` then `for x in items:`), convert it first (`items_list = list(items)`) or accept `Sequence[T]`.

---

## Concept 2: Generators (`yield`, `yield from`) & Streaming Pipelines

### 1. What It Is (Plain English + Analogy)
A **generator function** uses `yield` instead of `return`. Every time it hits `yield`, it pauses, hands the value to the caller, and freezes its local variables until the next item is requested. `yield from sub_gen()` cleanly delegates to a nested generator.

**Analogy:** A normal function returning a `list` is a bakery that bakes 10,000 loaves before opening the door. A `yield` generator is a **made-to-order kitchen** that bakes one loaf only when the customer asks for it.

### 2. Why It Is Required (What Breaks Without It)
Loading a 10 GB log file or 5 million database rows into a `list` crashes containers with `MemoryError` / OOMKill. Streaming with `yield` keeps RAM flat at a few kilobytes regardless of file size!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Eager loading — blows up RAM on large datasets):**
```python
def parse_errors_bad(lines: list[str]) -> list[str]:
    results = []
    for line in lines:
        if "ERROR" in line:
            results.append(line.strip())
    return results  # Holds ALL matching lines in memory at once!
```

**✅ GOOD (Lazy `yield` pipeline — `O(1)` memory):**
```python
from collections.abc import Iterable, Iterator


def read_non_empty(lines: Iterable[str]) -> Iterator[str]:
    for line in lines:
        cleaned = line.strip()
        if cleaned:
            yield cleaned


def filter_errors(lines: Iterable[str]) -> Iterator[str]:
    for line in lines:
        if "ERROR" in line:
            yield line


def flatten_batches(batches: Iterable[Iterable[str]]) -> Iterator[str]:
    for batch in batches:
        yield from batch  # Clean delegation!


raw = ["INFO ok\n", "  \n", "ERROR db timeout\n", "ERROR auth failed\n"]
pipeline = filter_errors(read_non_empty(raw))
for err in pipeline:
    print("Streamed:", err)
```

### 4. Production Best Practices
- Compose ETL stages as chained generators (`extract -> transform -> filter -> load`) so data flows record-by-record with constant memory.
- Use `itertools.islice(gen, 100)` to take the first N items from an infinite or huge generator, and `itertools.batched(iterable, 500)` (Python 3.12+) to chunk streams into bulk DB insert batches!

---

## Daily Practice Exercise (15 Minutes)

1. Write a generator `chunked(iterable, size: int)` (or use `itertools.batched` in Python 3.12+) to process 25 items in batches of 10 (`[10, 10, 5]`).
2. Write a generator `tail_errors(lines: Iterable[str])` using `yield` that strips lines, skips comments (`#`), and yields only lines containing `"ERROR"`.
3. Verify with `next(gen)` that it computes one item at a time.
