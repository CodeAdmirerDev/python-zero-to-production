# Day 14: Testing with `pytest`, Fixtures, Mocking & Coverage

> **Week 2 — Intermediate Python & OOP** | **Level:** Beginner to Senior Architect  
> **Goal:** Write fast, isolated, maintainable test suites using `pytest` fixtures, `@pytest.mark.parametrize`, `monkeypatch`, and `unittest.mock`.

---

## Concept 1: `pytest` Fundamentals & `@pytest.mark.parametrize`

### 1. What It Is (Plain English + Analogy)
`pytest` is Python's standard test framework. Unlike legacy `unittest` (which requires classes and `self.assertEqual`), `pytest` uses plain `test_*` functions and Python's native `assert` keyword, giving rich failure diffs automatically.  
`@pytest.mark.parametrize` runs **one test function** across dozens of input/output cases without duplicating code.

**Analogy:** Writing separate `test_case_1`, `test_case_2`, `test_case_3` functions is like building a new car crash-test track for every speed. `@pytest.mark.parametrize` is **one track** where you send 10 different test cars down it automatically.

### 2. Why It Is Required (What Breaks Without It)
- **Copy-paste test rot:** Duplicating 10 test functions for edge cases means when requirements change, half the tests get updated and half rot.
- **Missing edge cases:** Parametrized tables make missing boundary cases (`0`, `-1`, `None`, `""`) immediately obvious.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Legacy `unittest` boilerplate + duplicated test methods):**
```python
import unittest


class TestDiscount(unittest.TestCase):
    def test_zero(self):
        self.assertEqual(apply_discount(100, 0), 100)

    def test_ten_percent(self):
        self.assertEqual(apply_discount(100, 10), 90)
```

**✅ GOOD (Clean `pytest` with `@pytest.mark.parametrize` & `pytest.raises`):**
```python
import pytest


def apply_discount(price: float, percent: int) -> float:
    if not (0 <= percent <= 100):
        raise ValueError("percent must be between 0 and 100")
    return round(price * (1 - percent / 100), 2)


@pytest.mark.parametrize(
    ("price", "percent", "expected"),
    [
        (100.0, 0, 100.0),
        (100.0, 10, 90.0),
        (99.99, 100, 0.0),
    ],
)
def test_apply_discount_valid(price: float, percent: int, expected: float) -> None:
    assert apply_discount(price, percent) == expected


@pytest.mark.parametrize("bad_percent", [-1, 101])
def test_apply_discount_invalid_raises(bad_percent: int) -> None:
    with pytest.raises(ValueError, match="between 0 and 100"):
        apply_discount(100.0, bad_percent)
```

### 4. Production Best Practices
- Always pass `match="..."` to `pytest.raises(...)` so you verify the **exact** error message, not an accidental `ValueError` from somewhere else.
- Follow the **AAA pattern**: **Arrange** (setup) → **Act** (call function) → **Assert** (verify outcome).

---

## Concept 2: Fixtures, `tmp_path`, `monkeypatch` & Mocking

### 1. What It Is (Plain English + Analogy)
- **Fixtures (`@pytest.fixture`)**: Reusable setup/teardown factories injected into tests by parameter name. Built-in fixtures include `tmp_path` (isolated temp directory) and `monkeypatch` (safe env/attribute overrides).
- **Mocking (`unittest.mock.Mock` / `MagicMock`)**: Replaces slow or external dependencies (HTTP APIs, Stripe, SMTP) with controllable fakes during unit tests.

**Analogy:** A fixture is a **pre-staged film set** built fresh before each scene and torn down afterward. A Mock is a **stunt double** that stands in for the real actor (external API) so you don't risk real money or network outages during rehearsal.

### 2. Why It Is Required (What Breaks Without It)
- **Flaky tests:** Unit tests that hit real external URLs or write to shared `C:\temp\test.json` fail randomly in CI/CD when offline or running in parallel.
- **Over-mocking trap:** Mocking internal implementation details instead of architectural boundaries makes tests pass even when the real code is broken!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Hardcoded temp file + real network dependency):**
```python
def test_save_report_bad() -> None:
    # Pollutes repo/OS temp and fails if two tests run in parallel!
    with open("test_report.txt", "w") as f:
        f.write("ok")
```

**✅ GOOD (Isolated `tmp_path`, `monkeypatch`, and `Protocol` fake):**
```python
from pathlib import Path
import os
import pytest


def get_api_key() -> str:
    key = os.environ.get("API_KEY")
    if not key:
        raise RuntimeError("Missing API_KEY")
    return key


def write_summary(output_dir: Path, text: str) -> Path:
    target = output_dir / "summary.txt"
    target.write_text(text, encoding="utf-8")
    return target


def test_write_summary(tmp_path: Path) -> None:
    # tmp_path is unique per test and auto-cleaned by pytest!
    result_path = write_summary(tmp_path, "All checks passed")
    assert result_path.read_text(encoding="utf-8") == "All checks passed"


def test_get_api_key_uses_env(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("API_KEY", "test-secret-123")
    assert get_api_key() == "test-secret-123"
```

### 4. Production Best Practices
- Prefer **fakes implementing a `Protocol`** (e.g., `InMemoryUserRepo`) over heavy `unittest.mock.patch` strings wherever possible—fakes don't break when you refactor private method names.
- Never let unit tests touch real networks, real clocks without control, or shared filesystem paths (always use `tmp_path`).
- Run tests with coverage in CI: `uv run pytest --cov=src --cov-report=term-missing`.

---

## Daily Practice Exercise (15 Minutes)

1. In your `uv` lab, add `pytest` (`uv add --dev pytest pytest-cov`).
2. Write a `tests/test_lab.py` file testing a function with `@pytest.mark.parametrize` (at least 4 cases including edge cases) and `pytest.raises(..., match=...)`.
3. Write a test using `tmp_path` and `monkeypatch` and run `uv run pytest -v`.
