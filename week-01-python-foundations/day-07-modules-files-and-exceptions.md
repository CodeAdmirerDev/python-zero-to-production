# Day 07: Modules, Packages, File I/O & Error Handling

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Organize code into clean modules, perform cross-platform file I/O safely with `pathlib` and `with`, and handle failures cleanly using EAFP and custom exceptions.

---

## Concept 1: Modules, Packages & `if __name__ == "__main__":`

### 1. What It Is (Plain English + Analogy)
- A **module** is any `.py` file.
- A **package** is a folder containing `__init__.py` and one or more modules.
- `if __name__ == "__main__":` checks whether the file is being **executed directly** (`python app.py`) vs **imported** by another module (`import app`).

**Analogy:** A module is a toolbox. `if __name__ == "__main__":` is the "Demo Mode" button on the toolbox—if you run the file directly, it runs the demo; if another file imports it just to borrow a wrench, the demo stays quiet.

### 2. Why It Is Required (What Breaks Without It)
Without `if __name__ == "__main__":`, importing a module in unit tests or `multiprocessing` workers accidentally executes top-level scripts, opens DB connections, or spawns infinite processes!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Side effects run on import + wildcard import):**
```python
from math import *  # Pollutes namespace; hides where names came from

print("Connecting to production DB...")  # Runs even during `import my_module`!
```

**✅ GOOD (Explicit imports + clean entry point):**
```python
from math import ceil


def calculate_pages(total_items: int, page_size: int = 20) -> int:
    if page_size <= 0:
        raise ValueError("page_size must be positive")
    return ceil(total_items / page_size)


def main() -> None:
    print(f"Pages needed: {calculate_pages(95)}")


if __name__ == "__main__":
    main()
```

### 4. Production Best Practices
- **Never** use `from module import *` in production code.
- Keep top-level module code free of side effects (no network calls, no file writes at import time).

---

## Concept 2: Modern File I/O (`pathlib.Path` + `with` Context Manager)

### 1. What It Is (Plain English + Analogy)
- `pathlib.Path` represents file system paths as **objects** (works identically on Windows `\` and Linux `/`).
- `with open(...) as f:` is a **context manager** that guarantees the file is closed automatically, even if an exception occurs mid-read/write.

**Analogy:** Opening a file without `with` is like leaving a refrigerator door open when you walk away—eventually you leak resources (`Too many open files` OS error). `with` is a spring-loaded door that always shuts behind you.

### 2. Why It Is Required (What Breaks Without It)
- **Cross-platform crashes:** Hardcoding `"data\\users.json"` breaks on Linux Docker containers.
- **Encoding crashes on Windows:** `open(path)` without `encoding="utf-8"` uses `cp1252` on Windows and crashes with `UnicodeDecodeError` on emojis or international names!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Manual `close()`, string path concatenation, missing UTF-8):**
```python
f = open("logs\\app.log", "w")  # Fails on Linux; leaks handle if write() raises!
f.write("Started\n")
f.close()
```

**✅ GOOD (`pathlib.Path` + `with` + explicit `encoding="utf-8"`):**
```python
import json
from pathlib import Path

data_dir = Path("output")
data_dir.mkdir(parents=True, exist_ok=True)
config_path = data_dir / "settings.json"  # Clean `/` operator works on Windows & Linux!

payload = {"service": "billing", "currency": "USD", "retries": 3}

# Write JSON safely
with config_path.open("w", encoding="utf-8") as f:
    json.dump(payload, f, indent=2)

# Read JSON safely
with config_path.open("r", encoding="utf-8") as f:
    loaded = json.load(f)

print("Loaded:", loaded)
```

### 4. Production Best Practices
- Always use `pathlib.Path` instead of `os.path.join` string manipulation.
- Always pass `encoding="utf-8"` when opening text files.
- For atomic writes (preventing half-written corrupted files on crash), write to a `.tmp` file in the same directory and call `tmp_path.replace(target_path)`.

---

## Concept 3: Error Handling (`try/except/else/finally`, EAFP & Custom Exceptions)

### 1. What It Is (Plain English + Analogy)
Python favors **EAFP** (*Easier to Ask for Forgiveness than Permission*): try the operation and catch the specific exception if it fails, rather than **LBYL** (*Look Before You Leap*) pre-checks that can suffer race conditions.
- `try`: Code that might fail.
- `except SpecificError as exc`: Handle *only* expected errors.
- `else`: Runs *only* if `try` succeeded (keeps `try` block minimal!).
- `finally`: Runs *always* (cleanup).

**Analogy:** LBYL is calling a restaurant to ask if a table is free, driving 20 minutes, and finding someone else took it anyway (race condition). EAFP is walking in and handling "Sorry, we're full" gracefully if it happens.

### 2. Why It Is Required (What Breaks Without It)
- **Swallowing bugs:** `except Exception: pass` hides `TypeError`, `KeyError`, and network outages, making debugging impossible.
- **Catching `KeyboardInterrupt`:** Bare `except:` catches `Ctrl+C` (`KeyboardInterrupt`) and `sys.exit()` (`SystemExit`)!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Bare `except`, swallowing errors, huge `try` block):**
```python
def load_port_bad(raw: str) -> int:
    try:
        port = int(raw)
        return port
    except:  # Catches Ctrl+C and hides real bugs!
        return 8080
```

**✅ GOOD (Specific exception, domain error chaining `raise ... from exc`):**
```python
class ConfigError(Exception):
    """Raised when application configuration is invalid."""


def parse_port(raw: str) -> int:
    try:
        port = int(raw)
    except ValueError as exc:
        raise ConfigError(f"Invalid port value: {raw!r}") from exc
    else:
        if not (1 <= port <= 65535):
            raise ConfigError(f"Port out of range: {port}")
        return port


try:
    print("Port:", parse_port("not_a_number"))
except ConfigError as err:
    print(f"Handled config error: {err} (cause: {err.__cause__})")
```

### 4. Production Best Practices
- **Never** write bare `except:`. Catch the most specific exception possible (`ValueError`, `FileNotFoundError`, `json.JSONDecodeError`).
- Always preserve the original traceback using `raise DomainError(...) from exc`.
- Keep `try` blocks as small as possible (1–3 lines) and put post-success logic in `else:`.

---

## Daily Practice Exercise (15 Minutes)

1. Create a `Path("data/users.json")` file, write a list of user dicts to it with `encoding="utf-8"`, and read it back.
2. Write a function `read_json_safe(path: Path) -> dict | list` that raises a custom `StorageError` (chained with `from exc`) if the file is missing or contains invalid JSON.
3. Wrap your script's execution in `def main() -> None:` and `if __name__ == "__main__": main()`.
