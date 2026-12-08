# Day 28: Pythonic Design Patterns & Distributed Task Queues

> **Week 4 — Production Engineering & System Design** | **Level:** Beginner to Senior Architect  
> **Goal:** Apply Pythonic design patterns (Strategy, Factory, Outbox) without Java-style over-engineering, and design idempotent background workers for reliable distributed systems.

---

## Concept 1: Pythonic Strategy & Factory Patterns (Functions + `Protocol`)

### 1. What It Is (Plain English + Analogy)
Classic Gang-of-Four patterns (Strategy, Command, Factory) become **10x simpler in Python** because functions are first-class objects and dictionaries map keys to callables/classes cleanly.

**Analogy:** In Java, swapping a shipping-rate formula requires creating an `AbstractRateStrategy` interface and 3 separate classes. In Python, a **Strategy** can just be a `dict[str, Callable]` lookup table!

### 2. Why It Is Required (What Breaks Without It)
- **Giant `if/elif` chains:** Adding a 10th notification channel or pricing tier by editing a 200-line `if/elif` function violates Open/Closed Principle and causes merge conflicts.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Growing `if/elif` monolith):**
```python
def calculate_shipping_bad(tier: str, weight_kg: float) -> float:
    if tier == "standard":
        return 5.0 + weight_kg * 1.5
    elif tier == "express":
        return 15.0 + weight_kg * 3.0
    elif tier == "overnight":
        return 30.0 + weight_kg * 5.0
    raise ValueError(f"Unknown tier: {tier}")
```

**✅ GOOD (Pythonic Strategy Registry via `Callable` dict):**
```python
from collections.abc import Callable

ShippingStrategy = Callable[[float], float]

SHIPPING_STRATEGIES: dict[str, ShippingStrategy] = {
    "standard": lambda w: 5.0 + w * 1.5,
    "express": lambda w: 15.0 + w * 3.0,
    "overnight": lambda w: 30.0 + w * 5.0,
}


def calculate_shipping(tier: str, weight_kg: float) -> float:
    strategy = SHIPPING_STRATEGIES.get(tier)
    if strategy is None:
        raise ValueError(f"Unknown tier: {tier!r}")
    return strategy(weight_kg)


print("Express 2kg:", calculate_shipping("express", 2.0))  # 21.0
```

---

## Concept 2: Background Queues, Idempotency & the Outbox Pattern

### 1. What It Is (Plain English + Analogy)
Web APIs must respond in `<200ms`. Heavy work (sending emails, generating PDFs, calling slow webhooks) belongs in a **background queue** (Celery, ARQ, Temporal, or RabbitMQ/SQS) processed by **idempotent workers**—meaning if the same job is delivered **twice** (at-least-once delivery), processing it a second time produces the exact same state without double-charging!

**Analogy:** An **idempotent** elevator button: pressing "Floor 5" once or five times in a row still takes the elevator to Floor 5 **once**, not five separate trips.

### 2. Why It Is Required (What Breaks Without It)
- **Duplicate processing:** Network blips cause queues to redeliver messages. Non-idempotent workers send duplicate emails or double-charge customers!
- **Dual-write bug:** Saving an order to Postgres and then failing before pushing to Redis/SQS leaves an order stuck forever. The **Transactional Outbox Pattern** writes the event into an `outbox` table in the *same DB transaction* as the order, and a relay publishes it reliably.

### 3. Production Best Practices
- Always pass an **`idempotency_key`** (e.g., `event_id` or `UUID`) and enforce a `UNIQUE` constraint or atomic `INSERT ... ON CONFLICT DO NOTHING` in Postgres before executing side effects.
- Configure a **Dead Letter Queue (DLQ)** so poison-pill messages that fail N retries are quarantined for inspection instead of blocking healthy jobs.

---

## Daily Practice Exercise (15 Minutes)

1. Refactor a 4-branch `if/elif` discount calculator into a Strategy `dict[str, Callable[[Decimal], Decimal]]`.
2. Write an in-memory `IdempotentWorker` class that tracks processed `event_id`s in a `set[str]` (simulating a DB unique constraint) and proves delivering the same event twice executes the handler only once.
