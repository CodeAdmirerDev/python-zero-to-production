# Week 1 Practice Labs: Python Foundations (Easy → Medium → Difficult)

> **Instructions:** Create a `uv` project for your labs (`uv init week1-labs && cd week1-labs && uv add --dev ruff mypy pytest`). Solve all three labs in order, and verify every item in the **Definition of Done** checklist before moving to Week 2.

---

## Lab 1 (Easy): Log Line Normalizer & Masker

### Real-World Scenario
Your observability team receives raw log lines from multiple legacy services. Some lines have inconsistent spacing, lowercase log levels (`warn`, `error`), and accidentally include raw user email addresses (PII). You need a clean Python function to normalize and mask them before ingestion.

**Sample Input:**
```python
raw_logs = [
    "  2026-12-08T10:00:01Z | warn  | User alice.smith@corp.com failed login  ",
    "2026-12-08T10:00:05Z | error | Timeout for bob@gmail.com on /checkout",
    "   ",
]
```

**Expected Output:**
```python
[
    "2026-12-08T10:00:01Z | WARN | User a***h@corp.com failed login",
    "2026-12-08T10:00:05Z | ERROR | Timeout for b***@gmail.com on /checkout",
]
```

### Step-by-Step Tips to Solve
1. Use `.strip()` to ignore empty/whitespace-only lines (guard clause).
2. Split each line by `"|"` (`maxsplit=2`) and `.strip()` each part.
3. Normalize the log level using `.upper()`.
4. Write a helper `mask_email(word: str) -> str` that checks if `"@"` is in a token, splits into `local, domain = token.split("@", 1)`, and masks `local` using slicing (`local[0] + "***" + local[-1]` if `len(local) > 2` else `"***"`).
5. Reassemble the normalized line with an f-string.

### Definition of Done
- [ ] Empty/whitespace lines are skipped cleanly without crashing.
- [ ] Log levels are uppercased (`WARN`, `ERROR`, `INFO`).
- [ ] Emails are masked without altering surrounding punctuation.
- [ ] Functions have full Python 3.13 type hints (`list[str]`, `-> list[str]`).
- [ ] `uv run ruff check .` and `uv run ruff format --check .` pass with 0 warnings.

---

## Lab 2 (Medium): Config-Driven Expense Aggregator

### Real-World Scenario
You are building a CLI utility for a fintech team. Given a list of transaction dictionaries and a category budget dictionary, compute:
1. Total spend per category (using `Decimal`—never `float`!).
2. Which categories exceeded their budget.
3. A sorted summary report.

**Sample Input:**
```python
transactions = [
    {"id": "t1", "category": "cloud", "amount": "120.50"},
    {"id": "t2", "category": "saas", "amount": "45.00"},
    {"id": "t3", "category": "cloud", "amount": "85.25"},
    {"id": "t4", "category": "travel", "amount": "310.00"},
    {"id": "t5", "category": "unknown", "amount": "invalid"},  # Bad record!
]
budgets = {"cloud": "200.00", "saas": "100.00"}
```

### Step-by-Step Tips to Solve
1. Create a `collections.defaultdict(Decimal)` to accumulate totals per category.
2. Convert `amount` strings using `Decimal(tx["amount"])` inside a `try ... except InvalidOperation:` block (from `decimal import Decimal, InvalidOperation`).
3. Skip or log invalid records without crashing the whole batch.
4. Compare accumulated category totals against `budgets` (use `budgets.get(cat)` and handle unbudgeted categories explicitly).
5. Return a structured dict with `totals`, `over_budget`, and `skipped_ids`.

### Definition of Done
- [ ] Zero `float` arithmetic is used for currency.
- [ ] Invalid amounts (`"invalid"`, `None`, negative if disallowed) are captured in `skipped_ids` without crashing.
- [ ] Unbudgeted categories (like `"travel"`) are handled gracefully without `KeyError`.
- [ ] `budgets` input dictionary is never mutated.
- [ ] `ruff check` and `mypy` pass cleanly.

---

## Lab 3 (Difficult): Resilient CSV-to-JSON ETL Pipeline with Validation

### Real-World Scenario
A nightly batch job receives a messy `orders.csv` file from an external vendor. Some rows have missing columns, invalid quantities, or duplicate `order_id`s. Write a production-grade script using `pathlib.Path`, `csv.DictReader`, `json`, and custom exceptions that:
1. Streams the CSV file row-by-row (so it works on large files).
2. Validates each row using `match/case` or clean guard clauses:
   - `order_id` must be non-empty and not a duplicate (track seen IDs in a `set`).
   - `quantity` must be an `int > 0`.
   - `unit_price` must be a valid `Decimal > 0`.
3. Writes valid normalized records to `output/valid_orders.json` (atomically via `.tmp` + `.replace()`) and rejected rows with reasons to `output/dead_letter.json`.
4. Raises a custom `PipelineError` (chained with `from exc`) if the input CSV file does not exist.

### Step-by-Step Tips to Solve
1. Define `class PipelineError(Exception): pass`.
2. Open the input CSV with `input_path.open("r", encoding="utf-8", newline="")` inside `try ... except FileNotFoundError as exc: raise PipelineError(...) from exc`.
3. Use `csv.DictReader(f)` to stream rows one at a time.
4. Keep `seen_ids: set[str] = set()` for `O(1)` duplicate detection.
5. Write a helper `write_json_atomic(path: Path, data: object) -> None` that writes to `path.with_suffix(".tmp")` and calls `tmp.replace(path)`.
6. Note: `json.dump` does not serialize `Decimal` by default—convert `Decimal` to `str` (e.g. `str(total)`) to preserve exact precision in JSON!

### Definition of Done
- [ ] Missing input file raises `PipelineError` with preserved `__cause__`.
- [ ] Duplicate `order_id`s are caught in `O(1)` time via `set` and routed to `dead_letter.json` with reason `"duplicate_order_id"`.
- [ ] Output files are created in `output/` using `pathlib.Path` (works on Windows & Linux) with `encoding="utf-8"`.
- [ ] Atomic file write is implemented (`tmp.replace(target)`).
- [ ] Entry point uses `if __name__ == "__main__": main()`.
- [ ] `ruff check`, `ruff format --check`, and `mypy` all pass with 0 errors.
