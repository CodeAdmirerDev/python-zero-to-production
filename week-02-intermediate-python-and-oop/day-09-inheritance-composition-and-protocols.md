# Day 09: Inheritance, Composition, ABCs & Protocols

> **Week 2 — Intermediate Python & OOP** | **Level:** Beginner to Senior Architect  
> **Goal:** Know when to use Composition instead of Inheritance, understand Python's MRO, and decouple systems cleanly using `abc.ABC` and structural `typing.Protocol`.

---

## Concept 1: Composition Over Inheritance (Avoiding the Fragile Base Class)

### 1. What It Is (Plain English + Analogy)
- **Inheritance ("is-a"):** `AdminUser` inherits from `User` (`class AdminUser(User):`).
- **Composition ("has-a"):** `OrderService` *holds* a `PaymentGateway` and a `Notifier` (`self.gateway = gateway`) instead of inheriting from them.

**Analogy:** If you want a car that has GPS and heated seats, you don't make `Car` inherit from `GPS` and `HeatedSeat`—you **compose** a `Car` that *contains* a `GPS` module and `HeatedSeat` module, so you can swap the GPS brand anytime without rebuilding the car.

### 2. Why It Is Required (What Breaks Without It)
Deep inheritance hierarchies (`BaseService -> LoggedService -> RetryingService -> CachedUserService`) create tight coupling:
- Changing one method in `BaseService` unexpectedly breaks 12 subclasses.
- Multiple inheritance can trigger diamond-problem conflicts if `super()` isn't used consistently.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Inheritance abuse for code reuse):**
```python
class PostgresClient:
    def query(self, sql: str) -> list[dict]:
        return [{"id": 1}]


# BAD: A UserService is NOT a PostgresClient! It just uses one.
class UserServiceBad(PostgresClient):
    def get_user(self, user_id: int) -> list[dict]:
        return self.query(f"SELECT * FROM users WHERE id = {user_id}")
```

**✅ GOOD (Composition + Dependency Injection):**
```python
class InMemoryRepo:
    def fetch_user(self, user_id: int) -> dict[str, object]:
        return {"id": user_id, "name": "Alice"}


class UserService:
    """Composes a repository; easy to swap for Postgres or a test fake."""

    def __init__(self, repo: InMemoryRepo) -> None:
        self._repo = repo

    def get_user_name(self, user_id: int) -> str:
        user = self._repo.fetch_user(user_id)
        return str(user["name"])


service = UserService(InMemoryRepo())
print(service.get_user_name(42))  # Alice
```

### 4. Production Best Practices
- **Default to Composition.** Only use inheritance when there is a true **"is-a"** relationship (Liskov Substitution Principle: a subclass can safely replace the parent anywhere) and keep hierarchy depth ≤ 2–3 levels.
- Always call `super().__init__(...)` when subclassing so Python's **MRO (Method Resolution Order, C3 linearization)** works predictably (`Cls.__mro__`).

---

## Concept 2: Abstract Base Classes (`abc.ABC`) vs Structural Typing (`typing.Protocol`)

### 1. What It Is (Plain English + Analogy)
Both `ABC` and `Protocol` define **interfaces** (contracts) that components must satisfy:
- **`abc.ABC` (Nominal typing):** Subclasses *must explicitly inherit* from the base class (`class StripeGateway(PaymentGateway):`). Python refuses to instantiate a subclass if an `@abstractmethod` is missing.
- **`typing.Protocol` (Structural / "Duck" typing, 2026 favorite):** Any class that happens to have the right methods/signatures satisfies the contract **without inheriting from anything**!

**Analogy:**
- `ABC` is like a **university degree**: you must officially enroll in and graduate from that specific institution to be recognized.
- `Protocol` is like a **driving test**: we don't care where you learned to drive—if you can steer, brake, and signal, you qualify.

### 2. Why It Is Required (What Breaks Without It)
- **Without interfaces:** Business logic hardcodes `StripeClient` or `S3Storage`. When you need to test locally without hitting AWS/Stripe, or add a second provider (Razorpay/GCS), you have to rewrite your core business logic.
- **Why `Protocol` shines in 2026:** You can define a `Protocol` for third-party libraries (whose source code you don't own!) and mock/swap them cleanly with full `mypy`/`pyright` type safety.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Tightly coupled to concrete vendor class):**
```python
class SmtpEmailer:
    def send_email(self, to: str, body: str) -> None:
        print(f"[SMTP] Sent to {to}: {body}")


def notify_user_bad(to: str) -> None:
    emailer = SmtpEmailer()  # Hardcoded! Impossible to unit test without monkeypatching!
    emailer.send_email(to, "Welcome!")
```

**✅ GOOD (Decoupled via `typing.Protocol` + `@runtime_checkable`):**
```python
from typing import Protocol, runtime_checkable


@runtime_checkable
class Notifier(Protocol):
    def send(self, to: str, message: str) -> None: ...


class EmailNotifier:
    # Notice: Does NOT inherit from Notifier!
    def send(self, to: str, message: str) -> None:
        print(f"[EMAIL -> {to}] {message}")


class SlackNotifier:
    def send(self, to: str, message: str) -> None:
        print(f"[SLACK -> #{to}] {message}")


def alert_oncall(notifier: Notifier, target: str, msg: str) -> None:
    notifier.send(target, msg)


alert_oncall(EmailNotifier(), "sre@corp.com", "Disk 90% full")
alert_oncall(SlackNotifier(), "alerts", "Disk 90% full")
print("Is EmailNotifier a Notifier?", isinstance(EmailNotifier(), Notifier))  # True
```

**Comparison Table (`ABC` vs `Protocol`):**

| Feature | `abc.ABC` | `typing.Protocol` |
| :--- | :--- | :--- |
| Requires explicit inheritance? | Yes (`class X(Base):`) | No (structural match) |
| Enforced at instantiation? | Yes (`TypeError` if method missing) | Static type checker (`mypy`/`pyright`) + optional `isinstance` |
| Works with 3rd-party classes? | Only via `.register()` | Yes, natively |
| Best used for | Shared base implementation + strict plugin SDKs | Decoupled dependencies, repositories, test fakes |

### 4. Production Best Practices
- Prefer **`Protocol`** at architectural boundaries (repositories, payment gateways, HTTP clients) so domain logic has zero coupling to infrastructure.
- Use **`ABC`** when you want to provide shared template methods alongside `@abstractmethod` hooks and enforce implementation at runtime instantiation.

---

## Daily Practice Exercise (15 Minutes)

1. Define a `StorageBackend(Protocol)` with `save(self, key: str, data: bytes) -> None` and `load(self, key: str) -> bytes`.
2. Implement two classes that do **not** inherit from `StorageBackend`: `InMemoryStorage` (backed by a `dict[str, bytes]`) and `FileStorage` (backed by `pathlib.Path`).
3. Write a function `backup_config(storage: StorageBackend, key: str, payload: bytes) -> None` and test it with both implementations.
