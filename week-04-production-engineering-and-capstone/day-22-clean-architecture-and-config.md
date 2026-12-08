# Day 22: Clean Architecture, Dependency Injection & 12-Factor Config

> **Week 4 — Production Engineering & System Design** | **Level:** Beginner to Senior Architect  
> **Goal:** Structure Python services with clean dependency boundaries and fail-fast 12-factor configuration using `pydantic-settings`.

---

## Concept 1: Layered / Hexagonal Architecture (Ports & Adapters)

### 1. What It Is (Plain English + Analogy)
In a small script, SQL queries, HTTP parsing, and business rules live in one file. In production, **Clean Architecture** separates code into layers where **dependencies point inward**:
1. **Domain / Core** (pure Python entities, `Protocol` ports, business rules — zero FastAPI or SQLAlchemy imports!).
2. **Application / Services** (orchestrates use cases via `Protocol` interfaces).
3. **Infrastructure / Adapters** (FastAPI routes, Postgres repos, Redis, `httpx` clients).

**Analogy:** Think of a **power outlet (Port)** in your wall. Your laptop charger (**Core**) doesn't care whether the electricity comes from solar panels, hydro, or coal (**Adapters**)—as long as the outlet matches the 3-prong standard (`Protocol`).

### 2. Why It Is Required (What Breaks Without It)
- **Framework lock-in & untestable logic:** If your discount/tax rules live inside FastAPI route functions calling `sqlalchemy.Session` directly, you cannot unit-test a single business rule without booting a web server and database!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Business logic glued to DB & HTTP framework):**
```python
def create_invoice_bad(request_json: dict, db_conn) -> dict:
    # Mixes HTTP parsing, tax math, and raw SQL in one function!
    total = request_json["amount"] * 1.18
    db_conn.execute(f"INSERT INTO invoices VALUES ({total})")
    return {"total": total}
```

**✅ GOOD (Pure domain + `Protocol` port + injected adapter):**
```python
from dataclasses import dataclass
from decimal import Decimal
from typing import Protocol


@dataclass(frozen=True, slots=True)
class Invoice:
    invoice_id: str
    total_with_tax: Decimal


class InvoiceRepo(Protocol):
    def save(self, invoice: Invoice) -> None: ...


class InvoiceService:
    def __init__(self, repo: InvoiceRepo, tax_rate: Decimal = Decimal("0.18")) -> None:
        self._repo = repo
        self._tax_rate = tax_rate

    def issue(self, invoice_id: str, subtotal: Decimal) -> Invoice:
        total = (subtotal * (Decimal("1") + self._tax_rate)).quantize(Decimal("0.01"))
        inv = Invoice(invoice_id=invoice_id, total_with_tax=total)
        self._repo.save(inv)
        return inv
```

### 4. Production Best Practices
- Keep your `domain/` package **100% free of web/DB framework imports** so core logic tests run in milliseconds.

---

## Concept 2: Fail-Fast 12-Factor Configuration (`pydantic-settings`)

### 1. What It Is (Plain English + Analogy)
The **12-Factor App** methodology stores config in environment variables (never hardcoded in Git). **`pydantic-settings`** (`BaseSettings`) loads env vars / `.env` files at startup, validates types/constraints immediately, and masks secrets using `SecretStr`.

**Analogy:** `BaseSettings` is a **pre-flight cockpit checklist**: if the fuel gauge (`DATABASE_URL`) or altimeter (`JWT_SECRET`) is missing, the plane refuses to take off at startup rather than crashing mid-air 3 hours later!

### 2. Why It Is Required (What Breaks Without It)
Using scattered `os.getenv("TIMEOUT", 5)` calls across 20 files fails at runtime hours after deployment when `TIMEOUT="five"` crashes `int()`—or leaks `API_KEY` in startup debug logs!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Scattered `os.getenv`, silent defaults, leaked secrets):**
```python
import os

DB_URL = os.getenv("DATABASE_URL")  # Silently None if missing! Crashes later!
API_KEY = os.getenv("API_KEY", "dev-secret")
print(f"Booting with key={API_KEY}")  # Leaks secret to logs!
```

**✅ GOOD (`pydantic-settings` + `SecretStr`):**
```python
from pydantic import Field, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_prefix="APP_", extra="ignore")

    env: str = Field(default="dev", pattern="^(dev|staging|prod)$")
    database_url: str
    api_key: SecretStr
    request_timeout_s: float = Field(default=5.0, gt=0)


# Usage (fails immediately on startup if APP_DATABASE_URL or APP_API_KEY is missing):
# settings = Settings()
# print(settings.api_key)                    # SecretStr('**********') -> Safe in logs!
# raw = settings.api_key.get_secret_value()  # Explicit unwrap only when needed
```

### 4. Production Best Practices
- Use `SecretStr` for all passwords, API keys, and signing secrets so accidental `repr(settings)` never leaks credentials.
- Never commit `.env` with real secrets to Git (commit `.env.example` with placeholders only).

---

## Daily Practice Exercise (15 Minutes)

1. Add `pydantic-settings` (`uv add pydantic-settings`) and create a `Settings` class with `app_name`, `port: int = Field(ge=1024, le=65535)`, and `jwt_secret: SecretStr`.
2. Verify `ValidationError` is raised when `APP_PORT=80` or `APP_JWT_SECRET` is missing.
