# Day 16: Descriptors, Properties & Metaclasses

> **Week 3 — Advanced Python & Internals** | **Level:** Beginner to Senior Architect  
> **Goal:** Understand how `@property`, SQLAlchemy columns, and Pydantic fields actually work under the hood (Descriptors), and know when to use `__init_subclass__` instead of Metaclasses.

---

## Concept 1: The Descriptor Protocol (`__get__`, `__set__`, `__set_name__`)

### 1. What It Is (Plain English + Analogy)
A **descriptor** is any class that defines `__get__`, `__set__`, or `__delete__`. When you attach an instance of a descriptor as a **class attribute**, Python intercepts dot-access (`obj.attr` and `obj.attr = val`) and routes it through the descriptor!  
In fact, `@property`, `@classmethod`, `@staticmethod`, and even normal Python methods are all implemented using descriptors.

**Analogy:** A descriptor is like a **smart security gate** placed on a specific class attribute. Instead of copying the same validation `if/else` logic onto 15 `@property` methods, you build one reusable `PositiveNumber` gate and install it on `price`, `quantity`, and `tax`.

### 2. Why It Is Required (What Breaks Without It)
- **Massive `@property` boilerplate:** Writing 10 identical `@property` + `@x.setter` pairs in a financial or ORM model clutters classes and duplicates validation logic.
- **Understanding frameworks:** ORMs (SQLAlchemy `mapped_column`), Django fields, and Pydantic all rely on descriptors.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Duplicating identical `@property` validation boilerplate):**
```python
class ProductBad:
    def __init__(self, price: float, weight: float) -> None:
        self.price = price
        self.weight = weight

    @property
    def price(self) -> float: return self._price

    @price.setter
    def price(self, v: float) -> None:
        if v <= 0: raise ValueError("price must be > 0")
        self._price = v

    @property
    def weight(self) -> float: return self._weight

    @weight.setter
    def weight(self, v: float) -> None:
        if v <= 0: raise ValueError("weight must be > 0")
        self._weight = v
```

**✅ GOOD (Reusable Descriptor with `__set_name__`):**
```python
class PositiveFloat:
    """Reusable data descriptor enforcing strictly positive floats."""

    def __set_name__(self, owner: type, name: str) -> None:
        self.private_name = f"_{name}"

    def __get__(self, obj: object, objtype: type | None = None) -> float:
        if obj is None:
            return self  # type: ignore[return-value]
        return float(getattr(obj, self.private_name))

    def __set__(self, obj: object, value: float) -> None:
        if value <= 0:
            raise ValueError(f"{self.private_name[1:]} must be > 0, got {value}")
        setattr(obj, self.private_name, float(value))


class Product:
    price = PositiveFloat()
    weight = PositiveFloat()

    def __init__(self, price: float, weight: float) -> None:
        self.price = price    # Triggers PositiveFloat.__set__!
        self.weight = weight  # Triggers PositiveFloat.__set__!


p = Product(29.99, 1.5)
print(f"Price: {p.price}, Weight: {p.weight}")
```

### 4. Production Best Practices
- Always use `__set_name__` (Python 3.6+) to derive the per-instance storage key (`setattr(obj, f"_{name}", ...)`). Never store instance data on `self` inside the descriptor—it's shared across all instances!

---

## Concept 2: `__init_subclass__` vs Metaclasses

### 1. What It Is (Plain English + Analogy)
- Everything in Python is an object—even **classes themselves** are instances of a metaclass (by default, `type`).
- A **metaclass** (`class MyMeta(type):`) customizes how classes are created.
- **`__init_subclass__`** (Python 3.6+) is a simple hook on a base class that runs automatically whenever someone subclasses it—solving 95% of metaclass use cases without the complexity!

**Analogy:** A metaclass is **re-engineering the factory that builds blueprints** (rarely needed, easy to break). `__init_subclass__` is simply adding an **automatic registration checklist** to the base blueprint whenever someone extends it.

### 2. Why It Is Required (What Breaks Without It)
Using custom metaclasses unnecessarily causes **metaclass conflicts** (`TypeError: metaclass conflict: the metaclass of a derived class must be a (non-strict) subclass of the metaclasses of all its bases`) when combining classes with `ABC` or Pydantic `BaseModel`.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Overkill Metaclass for a simple plugin registry):**
```python
class PluginMetaBad(type):
    registry: dict[str, type] = {}

    def __new__(mcs, name, bases, namespace):
        cls = super().__new__(mcs, name, bases, namespace)
        if bases:
            mcs.registry[name] = cls
        return cls
```

**✅ GOOD (`__init_subclass__` — clean, readable, zero metaclass conflicts):**
```python
class PluginBase:
    """Base class that auto-registers every concrete subclass."""

    registry: dict[str, type["PluginBase"]] = {}

    def __init_subclass__(cls, *, plugin_name: str, **kwargs: object) -> None:
        super().__init_subclass__(**kwargs)
        if plugin_name in cls.registry:
            raise ValueError(f"Duplicate plugin name: {plugin_name!r}")
        cls.registry[plugin_name] = cls


class CsvExporter(PluginBase, plugin_name="csv"):
    pass


class ParquetExporter(PluginBase, plugin_name="parquet"):
    pass


print("Registered plugins:", list(PluginBase.registry.keys()))  # ['csv', 'parquet']
```

### 4. Production Best Practices
- **Tim Peters' / Python Rule:** *"Metaclasses are deeper magic than 99% of users should ever worry about."* Always reach for **`__init_subclass__`** or **class decorators** first.

---

## Daily Practice Exercise (15 Minutes)

1. Build a `NonEmptyStr` descriptor that strips strings and raises `ValueError` if empty. Attach it to a `Customer` class (`first_name`, `last_name`).
2. Build a `HandlerBase` using `__init_subclass__(cls, *, event_type: str)` that auto-registers event handlers into a dict and rejects duplicate `event_type` registrations.
