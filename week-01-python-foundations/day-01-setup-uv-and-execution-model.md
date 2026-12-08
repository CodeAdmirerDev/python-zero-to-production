# Day 01: Python 2026 Ecosystem, `uv`, `ruff` & Execution Model

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Set up a modern 2026 Python toolchain (`uv` + `ruff` + `pyproject.toml`) and understand how Python actually executes your code under the hood.

---

## Concept 1: The Python Execution Model (Source → Bytecode → PVM)

### 1. What It Is (Plain English + Analogy)
Python is often called an "interpreted language," which makes beginners think it reads your `.py` file line by line like a human reading a recipe. In reality, Python is a **two-step compiled-then-interpreted** system:
1. First, Python compiles your human-readable `.py` code into compact **bytecode** (`.pyc` files inside `__pycache__/`).
2. Then, the **Python Virtual Machine (PVM)** executes that bytecode one instruction at a time.

**Analogy:** Imagine an international conference. Your `.py` file is a speech written in English. Instead of translating it word-by-word live on stage (slow), a translator converts the whole speech into compact shorthand notes (**bytecode**) backstage, and a fast speaker (**PVM**) reads those shorthand notes to the audience.

### 2. Why It Is Required (What Breaks Without Understanding This)
- **Debugging mystery files:** Beginners delete a `.py` file or wonder why `__pycache__` folders appear in Git. If you don't `.gitignore` `__pycache__/`, you pollute repositories with machine-specific binaries.
- **Startup latency & containers:** In serverless (AWS Lambda) or large microservices, cold-start time matters. Knowing how bytecode caching works explains why pre-compiling (`python -m compileall`) speeds up container startups.
- **2026 Runtime Context (Python 3.13 / 3.14):** Modern CPython includes an experimental **copy-and-patch JIT compiler** and **free-threaded builds (PEP 703)**—understanding the bytecode/PVM boundary is essential to knowing when CPU-bound code gets faster and when C-extensions still dominate.

### 3. Runnable Example: Inspecting Bytecode (`❌ BAD` vs `✅ GOOD` Mental Model)

**❌ BAD (Guessing performance without understanding execution):**
```python
# bad_concat.py — String concatenation in a loop without knowing PVM cost
def build_csv_bad(rows: list[str]) -> str:
    result = ""
    for row in rows:
        result += row + "\n"  # Allocates a brand-new string object on every iteration
    return result
```

**✅ GOOD (Using `dis` to inspect what the PVM actually executes):**
```python
import dis


def add_numbers(a: int, b: int) -> int:
    return a + b


def build_csv_good(rows: list[str]) -> str:
    return "\n".join(rows)


if __name__ == "__main__":
    print("=== Bytecode for add_numbers ===")
    dis.dis(add_numbers)
    print("\nOutput:", build_csv_good(["id,name", "1,Alice", "2,Bob"]))
```

**Visual Input / Output Table:**

| Step | Input | What Happens Inside Python | Output |
| :--- | :--- | :--- | :--- |
| 1. Parse & Compile | `return a + b` | CPython compiles AST → Bytecode | `LOAD_FAST a`, `LOAD_FAST b`, `BINARY_OP +`, `RETURN_VALUE` |
| 2. PVM Execution | `add_numbers(2, 3)` | PVM pushes `2` and `3` onto stack, executes `BINARY_OP` | `5` |
| 3. `build_csv_good` | `["id,name", "1,Alice", "2,Bob"]` | Single C-level memory allocation via `str.join` | `"id,name\n1,Alice\n2,Bob"` |

### 4. Production Best Practices
- Always include `__pycache__/`, `*.py[cod]`, and `.venv/` in `.gitignore`.
- In Docker production images, pass `PYTHONDONTWRITEBYTECODE=1` *only* for ephemeral dev containers, or pre-compile bytecode during the Docker build (`uv run python -m compileall src/`) for faster pod startup.
- Use `dis.dis()` when micro-benchmarking hot paths to verify if Python is doing hidden work.

---

## Concept 2: Modern Environment & Dependency Management (`uv` + `pyproject.toml`)

### 1. What It Is (Plain English + Analogy)
`uv` (written in Rust by Astral) is the **2026 industry-standard all-in-one Python package and project manager**. It replaces `pip`, `venv`, `pyenv`, `pip-tools`, and `poetry` with a single, blazingly fast tool.  
`pyproject.toml` is the single configuration file describing your project's Python version, dependencies, and tool settings.

**Analogy:** Think of global `pip` like throwing every kitchen ingredient for 10 different recipes into one giant shared pot—eventually, the salt from Project A ruins the cake in Project B. **`uv` + `.venv`** gives every project its own sealed, labeled kitchen with an exact ingredient lockfile (`uv.lock`) so every chef (developer & CI server) cooks the exact same dish.

### 2. Why It Is Required (What Breaks Without It)
- **"Works on my machine" syndrome:** Without a lockfile (`uv.lock`), `pip install requests` installs version `2.31` on your laptop and `2.32` in production three months later—breaking your app on Friday night.
- **System Python corruption:** Installing packages globally can break OS tools on Linux/macOS.
- **CI/CD speed:** Legacy `pip` resolves dependencies slowly (minutes). `uv` resolves and installs in **milliseconds to seconds**.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD` Project Workflow)

**❌ BAD (2018-era workflow — fragile, unpinned, slow):**
```bash
# Installs into global Python, no lockfile, no Python version pin
pip install fastapi pydantic
pip freeze > requirements.txt  # Dumps transitive deps without hash/platform locks
python main.py
```

**✅ GOOD (2026-era `uv` workflow):**
```bash
# 1. Install Python 3.13 and initialize a structured project
uv python install 3.13
uv init hello-2026
cd hello-2026

# 2. Add dependencies (updates pyproject.toml AND generates uv.lock)
uv add pydantic

# 3. Add dev-only tools (linters, type checkers, test runners)
uv add --dev ruff mypy pytest

# 4. Run code inside the isolated environment automatically
uv run python main.py
```

Resulting `pyproject.toml`:
```toml
[project]
name = "hello-2026"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = ["pydantic>=2.10.0"]

[dependency-groups]
dev = ["mypy>=1.14.0", "pytest>=8.3.0", "ruff>=0.9.0"]
```

### 4. Production Best Practices
- **Commit `uv.lock` to Git** for applications/services so production builds are 100% reproducible (`uv sync --frozen`).
- Never use `pip install` inside a `uv`-managed project; use `uv add <pkg>` or `uv sync`.
- Pin `requires-python = ">=3.13"` (or your team's target) in `pyproject.toml`.

---

## Concept 3: Automated Code Quality (`ruff`)

### 1. What It Is (Plain English + Analogy)
`ruff` is an ultra-fast Python **linter** (catches bugs, unused imports, anti-patterns) and **formatter** (auto-formats spacing, quotes, and line length). In 2026, `ruff` replaces Flake8, Black, isort, and pyupgrade in one tool.

**Analogy:** `ruff` is like an automated spellchecker + copyeditor + safety inspector for your code. It fixes formatting automatically so humans never waste code-review time arguing about spaces vs tabs.

### 2. Why It Is Required (What Breaks Without It)
- **Silent bugs ship to production:** Unused variables, shadowed built-ins (`list = ...`), or bare `except:` clauses slip into `main` when nobody runs a linter.
- **Noisy Git diffs:** If Developer A uses 2 spaces and single quotes and Developer B uses 4 spaces and double quotes, every pull request has hundreds of meaningless formatting diffs.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Unlinted, unformatted code with hidden traps):**
```python
import os, sys, json  # Unused imports, multiple imports on one line

def calc(list):  # Shadows built-in `list`!
  try:
      x = 1/0
  except:  # Bare except catches KeyboardInterrupt & SystemExit!
      pass
```

**✅ GOOD (Clean code verified by `ruff check` & `ruff format`):**
```python
import logging

logger = logging.getLogger(__name__)


def safe_divide(numerator: float, denominator: float) -> float | None:
    """Divide two numbers, returning None if denominator is zero."""
    if denominator == 0:
        logger.warning("Division by zero attempted")
        return None
    return numerator / denominator
```

Configure `ruff` inside `pyproject.toml`:
```toml
[tool.ruff]
line-length = 100
target-version = "py313"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]  # Errors, Pyflakes, isort, pyupgrade, bugbear, simplify
```

Run it:
```bash
uv run ruff check --fix .
uv run ruff format .
```

### 4. Production Best Practices
- Enforce `ruff check` and `ruff format --check` in CI/CD so unformatted or buggy code cannot merge.
- Enable the `B` (flake8-bugbear) and `UP` (pyupgrade) rule sets to catch subtle Python traps and keep syntax modern.

---

## Daily Practice Exercise (15 Minutes)

1. Install `uv` on your machine and install Python `3.13`.
2. Create a new project folder `day01-lab` using `uv init day01-lab`.
3. Add `ruff` as a dev dependency (`uv add --dev ruff`) and configure `[tool.ruff]` in `pyproject.toml`.
4. Write a small script `main.py` with a function `greet(name: str) -> str`, inspect its bytecode using `dis.dis(greet)`, and run `uv run ruff check .` and `uv run ruff format .`.
5. Verify there are **zero** lint warnings.
