# Week 2 Practice Labs: OOP, Functional Python & Testing (Easy → Medium → Difficult)

> **Instructions:** Create a `uv` project (`uv init week2-labs && cd week2-labs && uv add pydantic && uv add --dev pytest pytest-cov ruff mypy`). Complete all three labs and verify every **Definition of Done** item.

---

## Lab 1 (Easy): Immutable Domain Value Object + `StrEnum`

### Real-World Scenario
Your billing system keeps suffering bugs where currencies are lowercase (`"usd"`), amounts are negative, or prices get mutated in transit. Build a `Money` value object using `@dataclass(frozen=True, slots=True)` and a `Currency(StrEnum)` (`USD`, `EUR`, `INR`) that supports:
- Validation in `__post_init__` (reject negative `amount_cents`).
- Clean `add(other: Money) -> Money` method (raising `ValueError` if currencies don't match).
- Formatted `__str__` (e.g., `"USD 12.50"`).

### Step-by-Step Tips to Solve
1. Define `class Currency(StrEnum): USD = "USD"; EUR = "EUR"; INR = "INR"`.
2. Decorate `Money` with `@dataclass(frozen=True, slots=True)` with fields `amount_cents: int` and `currency: Currency`.
3. Implement `__post_init__(self) -> None:` to validate `self.amount_cents >= 0`.
4. Implement `add(self, other: "Money") -> "Money"` checking `self.currency == other.currency` before returning a new `Money`.
5. Write `pytest` tests using `@pytest.mark.parametrize` for valid additions, currency mismatch errors, and immutability (`FrozenInstanceError`).

### Definition of Done
- [ ] `Money` is immutable (`frozen=True`) and uses `slots=True`.
- [ ] Negative `amount_cents` raises `ValueError` at creation.
- [ ] Adding `USD` and `EUR` raises `ValueError`.
- [ ] `Money` instances can be stored in a `set` and used as `dict` keys.
- [ ] `uv run pytest` passes 100% of test cases.

---

## Lab 2 (Medium): Streaming Log Pipeline with Generators & Context Manager

### Real-World Scenario
You need to process multi-gigabyte JSONL (JSON Lines) audit logs in `O(1)` memory. Build:
1. A `@contextmanager` `open_audit_stream(path: Path)` that opens the file with `encoding="utf-8"` and guarantees closing in `finally:`.
2. A generator pipeline `parse_events(lines)` → `filter_high_severity(events)` using `yield` and Pydantic v2 `AuditEvent(BaseModel)` (skipping malformed lines and counting skipped records).
3. Unit tests using `tmp_path` to verify streaming and malformed-line resilience without loading the whole file into a list.

### Step-by-Step Tips to Solve
1. Define `class AuditEvent(BaseModel)` with `event_id: str`, `severity: Literal["INFO", "WARN", "CRITICAL"]`, and `message: str`.
2. Write `@contextmanager def open_audit_stream(path: Path) -> Iterator[Iterator[str]]:` with `try: yield f finally: f.close()`.
3. Write `def stream_critical_events(lines: Iterable[str], stats: dict[str, int]) -> Iterator[AuditEvent]:` using `AuditEvent.model_validate_json(line)` inside `try ... except ValidationError:`.
4. Test with `tmp_path / "audit.jsonl"` containing valid lines, blank lines, and corrupted JSON.

### Definition of Done
- [ ] File is streamed line-by-line (no `.readlines()` or `.read()`).
- [ ] Malformed JSON lines increment `stats["invalid"]` without crashing the stream.
- [ ] Context manager closes the file even if consumer breaks out of the loop early or raises an error.
- [ ] Tested with `tmp_path` in `pytest`.

---

## Lab 3 (Difficult): Protocol-Decoupled Retryable Payment Processor

### Real-World Scenario
Build an extensible `PaymentService` that works with *any* payment gateway without inheriting from a shared base class:
1. Define a `PaymentGateway(Protocol)` with `charge(self, order_id: str, amount_cents: int) -> str` (returns transaction ID).
2. Build a parameterized decorator `@retry(max_attempts: int = 3, exceptions=(TransientGatewayError,))` using `@functools.wraps` that retries transient failures and re-raises on permanent failures (`CardDeclinedError`) immediately!
3. Implement `PaymentService` using **composition** (accepting `gateway: PaymentGateway`).
4. Write a `pytest` suite with a **FakeGateway** (no `unittest.mock.patch` needed!) that fails twice with `TransientGatewayError` and succeeds on attempt 3, plus a test proving `CardDeclinedError` is *not* retried.

### Step-by-Step Tips to Solve
1. Define `class TransientGatewayError(Exception): pass` and `class CardDeclinedError(Exception): pass`.
2. Write `def retry(max_attempts: int = 3, exceptions: tuple[type[Exception], ...] = (Exception,))` returning a decorator that wraps `func` with `@functools.wraps(func)`.
3. Inside the wrapper, loop `for attempt in range(1, max_attempts + 1):`—catch `exceptions`; if `attempt == max_attempts`, `raise`. Any other exception (like `CardDeclinedError`) propagates immediately!
4. Create `FakeFlakyGateway` in `tests/` with a call counter `self.attempts = 0` to assert exact retry counts.

### Definition of Done
- [ ] `PaymentGateway` uses `typing.Protocol` (no inheritance required on implementations).
- [ ] `@retry` preserves `__name__` and `__doc__` via `@functools.wraps`.
- [ ] `TransientGatewayError` is retried up to `max_attempts`; `CardDeclinedError` fails fast on attempt 1.
- [ ] `uv run pytest --cov=src --cov-report=term-missing` shows ≥ 95% coverage.
- [ ] `uv run ruff check .` and `uv run mypy .` pass with 0 errors.
