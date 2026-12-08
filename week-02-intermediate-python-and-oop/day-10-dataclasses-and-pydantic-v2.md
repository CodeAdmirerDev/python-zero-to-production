# Day 10: Dataclasses, `Enum`, `NamedTuple` & Pydantic v2 Basics

> **Week 2 — Intermediate Python & OOP** | **Level:** Beginner to Senior Architect  
> **Goal:** Eliminate `__init__`/`__repr__`/`__eq__` boilerplate with `@dataclass`, replace magic strings with `Enum`, and validate untrusted external data at lightning speed using Pydantic v2.

---

## Concept 1: `@dataclass(frozen=True, slots=True)` & `Enum`

### 1. What It Is (Plain English + Analogy)
- **`@dataclass`** automatically generates `__init__`, `__repr__`, and `__eq__` from type-annotated fields. Adding `frozen=True` makes it immutable (and hashable!), and `slots=True` cuts memory usage.
- **`Enum` / `StrEnum` (Python 3.11+)** defines a fixed set of valid named constants instead of error-prone raw strings.

**Analogy:** Writing `__init__`, `__repr__`, and `__eq__` manually for every data container is like hand-carving every brick for a house. `@dataclass` is a **precision brick press**, and `StrEnum` is a **dropdown menu** that prevents typos like `"pendng"` instead of `"pending"`.

### 2. Why It Is Required (What Breaks Without It)
- **Typo bugs with magic strings:** Checking `if status == "aproved":` silently fails forever when the real value is `"approved"`. `OrderStatus.APPROVED` fails immediately if misspelled.
- **Accidental mutation:** Mutable DTOs passed between layers get modified unexpectedly; `frozen=True` guarantees immutability.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Boilerplate class + magic string typos):**
```python
class JobBad:
    def __init__(self, job_id: str, status: str) -> None:
        self.job_id = job_id
        self.status = status  # Any random string allowed!


j = JobBad("j-1", "runing")  # Typo goes unnoticed!
if j.status == "running":
    print("Running")
```

**✅ GOOD (`StrEnum` + immutable `dataclass(frozen=True, slots=True)`):**
```python
from dataclasses import dataclass, field
from enum import StrEnum


class JobStatus(StrEnum):
    PENDING = "pending"
    RUNNING = "running"
    FAILED = "failed"


@dataclass(frozen=True, slots=True)
class Job:
    job_id: str
    status: JobStatus = JobStatus.PENDING
    tags: tuple[str, ...] = field(default_factory=tuple)  # Immutable default!


job = Job(job_id="j-101", status=JobStatus.RUNNING, tags=("etl", "nightly"))
print(job)  # Job(job_id='j-101', status=<JobStatus.RUNNING: 'running'>, tags=('etl', 'nightly'))
print("Is running?", job.status == JobStatus.RUNNING)
```

### 4. Production Best Practices
- Use `@dataclass(frozen=True, slots=True)` for **internal domain models, value objects, and DTOs**.
- Always use `field(default_factory=list)` (or `tuple` for frozen) for collection fields—dataclasses raise `ValueError` if you write `tags: list[str] = []`.
- Use `enum.StrEnum` (Python 3.11+) when enum values must serialize cleanly to JSON/DB strings.

---

## Concept 2: Data Validation at Boundaries with Pydantic v2

### 1. What It Is (Plain English + Analogy)
While `@dataclass` trusts that callers pass valid types (`int`, `str`), **Pydantic v2** (`BaseModel`) actively **parses, coerces, and validates** untrusted external data (JSON APIs, CSVs, env vars) at runtime using a Rust-powered core (`pydantic-core`).

**Analogy:** `@dataclass` is an **internal office memo** between trusted teammates. **Pydantic `BaseModel`** is **airport security** at the system boundary—it inspects every incoming suitcase (JSON payload), rejects invalid items with exact error messages, and hands your app clean, verified objects.

### 2. Why It Is Required (What Breaks Without It)
- **Garbage in, crash deep in business logic:** Without boundary validation, `"amount": "abc"` or `"age": -5` enters your database or crashes 5 function calls deeper with a cryptic `TypeError`.
- **Manual `if/isinstance` spaghetti:** Writing 50 lines of manual `isinstance` checks for nested JSON is brittle and hard to maintain.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Manual dict validation — incomplete and noisy):**
```python
def create_user_bad(payload: dict) -> dict:
    if "email" not in payload or "@" not in str(payload["email"]):
        raise ValueError("Invalid email")
    if "age" not in payload or not isinstance(payload["age"], int) or payload["age"] < 18:
        raise ValueError("Must be 18+")
    return payload
```

**✅ GOOD (Pydantic v2 `BaseModel` with constraints & `@field_validator`):**
```python
from decimal import Decimal
from pydantic import BaseModel, Field, ValidationError, field_validator


class CreateOrderRequest(BaseModel):
    customer_email: str = Field(min_length=5, pattern=r"^[^@]+@[^@]+\.[^@]+$")
    quantity: int = Field(gt=0, le=1000)
    unit_price: Decimal = Field(gt=Decimal("0"))

    @field_validator("customer_email")
    @classmethod
    def normalize_email(cls, v: str) -> str:
        return v.strip().lower()


# Valid payload (even coerces "3" -> 3 and "19.99" -> Decimal("19.99"))
order = CreateOrderRequest(
    customer_email="  ALICE@Corp.com ",
    quantity="3",
    unit_price="19.99",
)
print("Validated:", order.model_dump())

# Invalid payload produces structured, actionable errors
try:
    CreateOrderRequest(customer_email="bad", quantity=0, unit_price="-5")
except ValidationError as exc:
    print("Validation errors:", exc.error_count())
```

**When to Use Which (`dataclass` vs `NamedTuple` vs `Pydantic`):**

| Tool | Runtime Validation? | Memory / Speed | Best Use Case |
| :--- | :--- | :--- | :--- |
| `NamedTuple` | No | Ultra-lightweight, unpackable | Fixed 2–4 field coordinate/pair returns |
| `@dataclass(frozen=True, slots=True)` | No (type hints only) | Very fast, low RAM | Internal domain entities & value objects |
| Pydantic `BaseModel` | **Yes (Rust-powered)** | Fast boundary parsing | API requests/responses, config, untrusted JSON |

### 4. Production Best Practices
- Validate **at the boundary** (API input, webhook payload, config load) with Pydantic v2, then pass clean domain objects internally.
- Remember Pydantic v2 method names: `model_validate()`, `model_dump()`, `model_dump_json()` (replaces legacy v1 `.parse_obj()`, `.dict()`, `.json()`).

---

## Daily Practice Exercise (15 Minutes)

1. Install Pydantic in your lab (`uv add pydantic`) and create a `WebhookEvent(BaseModel)` with `event_id: str`, `event_type: EventType` (`StrEnum`), and `retry_count: int = Field(ge=0, le=5)`.
2. Test `WebhookEvent.model_validate_json(...)` with both valid JSON and invalid JSON, catching `ValidationError`.
3. Create a `@dataclass(frozen=True, slots=True)` `Point(x: float, y: float)` and verify you can put `Point` instances into a `set`.
