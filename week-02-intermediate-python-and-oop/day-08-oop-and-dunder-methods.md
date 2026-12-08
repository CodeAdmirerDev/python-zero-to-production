# Day 08: Object-Oriented Programming Fundamentals & Dunder Methods

> **Week 2 — Intermediate Python & OOP** | **Level:** Beginner to Senior Architect  
> **Goal:** Model real-world domain entities cleanly with classes, understand Python's data model ("dunder" methods), and enforce invariants without Java-style boilerplate.

---

## Concept 1: Classes, Instances & Encapsulation (Pythonic Style)

### 1. What It Is (Plain English + Analogy)
A **class** is a blueprint that bundles **data (attributes)** and **behavior (methods)** together. An **instance** is a concrete object built from that blueprint.  
Unlike Java/C++, Python does not have strict `private` keywords; instead, it uses conventions (`_internal` for protected, `__name` for name-mangling) and `@property` for controlled access.

**Analogy:** A class is an **architectural blueprint** for a house. An instance is an actual house built on a lot. You can build 50 houses from one blueprint, and painting House #1 blue doesn't paint House #2 blue.

### 2. Why It Is Required (What Breaks Without It)
- **Scattered state ("dictionary soup"):** Passing raw dicts like `account["balance"]` everywhere means any function can set `account["balance"] = -9999` or misspell `"balnce"` silently.
- **Unnecessary getter/setter boilerplate:** Writing `get_balance()` and `set_balance()` up front clutters Python code; `@property` lets you start with plain attributes and add validation later *without breaking callers*.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Raw dict with no invariants OR Java-style getters/setters):**
```python
# Dict soup: anyone can corrupt balance!
account = {"owner": "Alice", "balance": 100}
account["balance"] = -500  # No validation!


# Or Java-style boilerplate in Python:
class BankAccountJavaStyle:
    def __init__(self, balance: float):
        self._balance = balance

    def get_balance(self) -> float:
        return self._balance

    def set_balance(self, value: float) -> None:
        self._balance = value
```

**✅ GOOD (Pythonic class enforcing domain invariants + `@property`):**
```python
from decimal import Decimal


class BankAccount:
    """Domain entity enforcing non-negative balance invariants."""

    def __init__(self, owner: str, initial_balance: Decimal = Decimal("0.00")) -> None:
        if initial_balance < Decimal("0.00"):
            raise ValueError("Initial balance cannot be negative")
        self.owner = owner
        self._balance = initial_balance  # `_` signals internal state

    @property
    def balance(self) -> Decimal:
        """Read-only view of the current balance."""
        return self._balance

    def deposit(self, amount: Decimal) -> None:
        if amount <= Decimal("0.00"):
            raise ValueError("Deposit amount must be positive")
        self._balance += amount

    def withdraw(self, amount: Decimal) -> None:
        if amount <= Decimal("0.00"):
            raise ValueError("Withdrawal amount must be positive")
        if amount > self._balance:
            raise ValueError("Insufficient funds")
        self._balance -= amount


acct = BankAccount("Alice", Decimal("100.00"))
acct.deposit(Decimal("50.00"))
print(f"{acct.owner}: ${acct.balance}")  # Alice: $150.00
```

### 4. Production Best Practices
- **Validate invariants in `__init__`** so an object can never exist in an invalid state ("Make illegal states unrepresentable").
- Start with normal attributes; use `@property` only when you need computed values, read-only access, or validation on assignment.

---

## Concept 2: Dunder (Magic) Methods — `__repr__`, `__str__`, `__eq__`, `__hash__`

### 1. What It Is (Plain English + Analogy)
"Dunder" stands for **Double Underscore** (`__repr__`, `__eq__`, `__len__`). These special methods plug your custom classes directly into Python's built-in syntax (`print()`, `==`, `len()`, `in`, `set()`, `dict` keys).

**Analogy:** Dunder methods are like **USB ports** on a custom device. By implementing the standard USB plug (`__len__`, `__eq__`, `__repr__`), your custom class works seamlessly with Python's built-in tools (`len()`, `==`, debugger logs) without needing custom method names.

### 2. Why It Is Required (What Breaks Without It)
- **Useless logs:** Without `__repr__`, printing an object in production logs outputs `<User object at 0x0000021A8F9B3D10>`—giving zero clue which user failed!
- **Broken equality & sets:** By default, `==` on custom classes compares **memory address** (`is`), not values! And if you implement `__eq__` without `__hash__`, Python automatically sets `__hash__ = None`, breaking `set()` and `dict` keys.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (No `__repr__`, default identity-based `==`):**
```python
class MoneyBad:
    def __init__(self, amount: int, currency: str) -> None:
        self.amount = amount
        self.currency = currency


m1 = MoneyBad(100, "USD")
m2 = MoneyBad(100, "USD")
print(m1)        # <__main__.MoneyBad object at 0x...> (useless in logs!)
print(m1 == m2)  # False! Even though both are 100 USD!
```

**✅ GOOD (Clean `__repr__`, `__str__`, `__eq__`, and `__hash__`):**
```python
class Money:
    def __init__(self, amount_cents: int, currency: str) -> None:
        self.amount_cents = amount_cents
        self.currency = currency.upper()

    def __repr__(self) -> str:
        # Unambiguous developer/log representation
        return f"Money(amount_cents={self.amount_cents!r}, currency={self.currency!r})"

    def __str__(self) -> str:
        # Human-friendly display representation
        return f"{self.currency} {self.amount_cents / 100:.2f}"

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Money):
            return NotImplemented  # Lets Python try other.__eq__
        return (self.amount_cents, self.currency) == (other.amount_cents, other.currency)

    def __hash__(self) -> int:
        # Only safe if amount_cents & currency are never mutated!
        return hash((self.amount_cents, self.currency))


m1 = Money(1050, "usd")
m2 = Money(1050, "USD")
print("repr:", repr(m1))          # Money(amount_cents=1050, currency='USD')
print("str :", str(m1))           # USD 10.50
print("eq  :", m1 == m2)          # True
print("set :", len({m1, m2}))     # 1 (deduplicated!)
```

**Visual Dunder Behavior Table:**

| Dunder Method | Triggered By | Return Type | Rule |
| :--- | :--- | :--- | :--- |
| `__repr__` | `repr(x)`, debugger, lists | `str` | Unambiguous, ideally valid Python |
| `__str__` | `str(x)`, `print(x)`, `f"{x}"` | `str` | Human-readable; falls back to `__repr__` |
| `__eq__` | `a == b` | `bool` / `NotImplemented` | Return `NotImplemented` for unknown types |
| `__hash__` | `hash(x)`, `set`, `dict` key | `int` | Must match fields used in `__eq__` |

### 4. Production Best Practices
- **Every** domain class should define `__repr__` (or use `@dataclass` / Pydantic, which generates it automatically).
- Never implement `__hash__` on a **mutable** class—if its attributes change after being added to a `set`/`dict`, the hash table breaks silently.

---

## Concept 3: Class Attributes vs Instance Attributes & `@classmethod` / `@staticmethod`

### 1. What It Is (Plain English + Analogy)
- **Instance attribute** (`self.x`): Belongs to one specific object.
- **Class attribute** (`Cls.x`): Shared across **all** instances of the class.
- **`@classmethod`** (`cls`): Receives the class itself—ideal for **alternative constructors** (e.g., `User.from_json(...)`).
- **`@staticmethod`**: Receives neither `self` nor `cls`—a namespaced helper function.

**Analogy:** On a car assembly line, `vin_number` is an **instance attribute** (unique to each car), while `wheels = 4` is a **class attribute** (shared by all cars of that model). `@classmethod` is a specialized factory mold (`Car.from_blueprint(...)`).

### 2. Why It Is Required (What Breaks Without It)
Putting a mutable object (`errors = []`) as a **class attribute** shares that single list across every instance created in your application!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Mutable class attribute shared across all instances):**
```python
class OrderBad:
    items: list[str] = []  # BUG: Shared across EVERY OrderBad instance!

    def add(self, item: str) -> None:
        self.items.append(item)


o1 = OrderBad()
o2 = OrderBad()
o1.add("Laptop")
print("o2 items:", o2.items)  # ['Laptop'] <-- LEAKED!
```

**✅ GOOD (Instance attributes in `__init__` + `@classmethod` factory):**
```python
class Order:
    DEFAULT_CURRENCY = "USD"  # Immutable class constant (safe!)

    def __init__(self, order_id: str, items: list[str] | None = None) -> None:
        self.order_id = order_id
        self.items = [] if items is None else list(items)

    @classmethod
    def from_csv_row(cls, row: str) -> "Order":
        """Alternative constructor from a pipe-delimited string."""
        order_id, raw_items = row.split("|", maxsplit=1)
        return cls(order_id.strip(), [i.strip() for i in raw_items.split(",")])


order = Order.from_csv_row("ORD-99 | Keyboard, Mouse")
print(order.order_id, order.items)  # ORD-99 ['Keyboard', 'Mouse']
```

### 4. Production Best Practices
- **Never** define mutable class attributes (`[]`, `{}`) unless explicitly intended as a shared cache/registry (and even then, protect with locks in threaded code).
- Use `@classmethod` (`cls(...)`) instead of hardcoding the class name inside alternative constructors so subclasses inherit them properly.

---

## Daily Practice Exercise (15 Minutes)

1. Build a `Temperature` class storing `_celsius: float` with a read-only `@property` `fahrenheit` (`c * 9/5 + 32`), `__repr__`, `__eq__`, and a `@classmethod` `from_fahrenheit(cls, f: float)`.
2. Enforce absolute zero validation (`celsius < -273.15` raises `ValueError`) inside `__init__`.
3. Verify `Temperature(0) == Temperature.from_fahrenheit(32)` is `True`.
