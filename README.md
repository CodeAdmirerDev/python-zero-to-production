# Python 30-Day Mastery: Basic to Expert (2026 Production Stack)

> **From Zero to Principal Python Engineer in 30 Days.**  
> Written so a **complete beginner** can understand every concept from scratch using plain English and everyday analogies, while equipping **senior engineers & architects (10+ years IT experience)** with production internals, failure modes, and 2026-era best practices.

---

## Why This Repository Exists

Most Python tutorials either:
- Stay too shallow ("here is a `for` loop") and leave you unprepared for real production codebases, or
- Jump straight into jargon without explaining *why* a feature exists or *what breaks* without it.

This 30-day curriculum bridges both worlds. **Every single concept** follows a strict 4-part learning framework:
1. **What it is** — Plain-English explanation + a memorable real-world analogy.
2. **Why it is required** — What breaks in real systems without it.
3. **Runnable Example** — Side-by-side **❌ BAD vs ✅ GOOD** code with visual Input/Output tables.
4. **Production Best Practices + Daily Exercise** — Senior-level guardrails and a hands-on drill.

---

## The 2026 Python Stack Covered

| Layer | Modern 2026 Tooling | Legacy / Replaced Tooling |
| :--- | :--- | :--- |
| **Runtime** | Python **3.13 / 3.14** (JIT, improved error messages, Free-Threading PEP 703 awareness) | Python 3.8 / 3.9 |
| **Package & Env Manager** | **`uv`** + `pyproject.toml` + `uv.lock` | `pip` + `virtualenv` + `requirements.txt` |
| **Linter & Formatter** | **`ruff`** (replaces Flake8, Black, isort, pyupgrade) | Flake8 + Black + isort |
| **Type Checker** | **`mypy`** / **`pyright`** + PEP 695 generics (`def f[T](...)`) | Untyped Python / legacy `TypeVar` |
| **Data Validation** | **Pydantic v2** (`BaseModel`, `TypeAdapter`, Rust-powered) | Manual dict checks / Marshmallow |
| **Testing** | **`pytest`** + `pytest-asyncio` + `pytest-cov` | `unittest` boilerplate |
| **Web & Async HTTP** | **FastAPI** + **`httpx`** + **`asyncio.TaskGroup`** | Flask + `requests` (sync-only) |
| **Observability** | **`structlog`** + OpenTelemetry | `print()` debugging |

---

## 30-Day Study Plan Roadmap

### Week 1: Python Foundations & Modern 2026 Tooling (`Basic`) — ✅ Ready
> Build rock-solid mental models of how Python executes code, stores objects in memory, handles collections, and structures clean modules.

| Day | Topic | Core Focus | Status |
| :--- | :--- | :--- | :--- |
| **Day 01** | [Python 2026 Ecosystem, `uv`, `ruff` & Execution Model](week-01-python-foundations/day-01-setup-uv-and-execution-model.md) | `uv`, `pyproject.toml`, `ruff`, PVM & bytecode | ✅ Ready |
| **Day 02** | [Variables, Memory References, Mutability & Core Types](week-01-python-foundations/day-02-variables-memory-and-types.md) | Object model, `is` vs `==`, `Decimal`, UTF-8 | ✅ Ready |
| **Day 03** | [Strings, F-Strings & Control Flow](week-01-python-foundations/day-03-strings-and-control-flow.md) | Slicing, f-string formatting, truthiness, `match/case` | ✅ Ready |
| **Day 04** | [Collections Deep Dive: Lists, Tuples, Sets & Dicts](week-01-python-foundations/day-04-collections-deep-dive.md) | Big-O, hashability, shallow vs deep copy, unpacking | ✅ Ready |
| **Day 05** | [Loops, Comprehensions & Iteration Basics](week-01-python-foundations/day-05-loops-and-comprehensions.md) | `enumerate`, `zip(strict=True)`, comprehensions | ✅ Ready |
| **Day 06** | [Functions, Scope (LEGB), Arguments & Type Hints](week-01-python-foundations/day-06-functions-scope-and-typing.md) | `/`, `*`, mutable default trap, LEGB, modern typing | ✅ Ready |
| **Day 07** | [Modules, Packages, File I/O & Error Handling](week-01-python-foundations/day-07-modules-files-and-exceptions.md) | `pathlib`, `with`, JSON/CSV, EAFP, custom exceptions | ✅ Ready |
| **Labs** | [Week 1 Practice Labs (Easy → Medium → Difficult)](week-01-python-foundations/practice-labs.md) | Log normalizer, expense aggregator, ETL pipeline | ✅ Ready |
| **Interview** | [Week 1 Top 10 Interview Questions](week-01-python-foundations/interview-questions.md) | FAANG/MAANG & TCS, Infosys, Wipro, Accenture, Deloitte | ✅ Ready |

---

### Week 2: Intermediate Python, OOP & Testing (`Intermediate`) — ✅ Ready
> Transition from scripting to modular, testable, object-oriented software design.

| Day | Topic | Core Focus | Status |
| :--- | :--- | :--- | :--- |
| **Day 08** | [OOP Fundamentals & Dunder Methods](week-02-intermediate-python-and-oop/day-08-oop-and-dunder-methods.md) | Classes, `__repr__`, `__eq__`, `__hash__`, encapsulation | ✅ Ready |
| **Day 09** | [Inheritance, Composition, ABCs & Protocols](week-02-intermediate-python-and-oop/day-09-inheritance-composition-and-protocols.md) | MRO, composition over inheritance, `Protocol` | ✅ Ready |
| **Day 10** | [Dataclasses, `Enum`, `NamedTuple` & Pydantic v2](week-02-intermediate-python-and-oop/day-10-dataclasses-and-pydantic-v2.md) | `frozen=True`, `slots=True`, Pydantic validation | ✅ Ready |
| **Day 11** | [Closures, Higher-Order Functions & Decorators](week-02-intermediate-python-and-oop/day-11-closures-and-decorators.md) | `functools.wraps`, parameterized decorators, `lru_cache` | ✅ Ready |
| **Day 12** | [Iterators, Generators & `itertools`](week-02-intermediate-python-and-oop/day-12-iterators-and-generators.md) | Lazy evaluation, `yield`, `yield from`, streaming | ✅ Ready |
| **Day 13** | [Context Managers & Resource Lifecycle](week-02-intermediate-python-and-oop/day-13-context-managers.md) | `__enter__`/`__exit__`, `@contextmanager`, `ExitStack` | ✅ Ready |
| **Day 14** | [Testing with `pytest`, Fixtures, Mocking & Coverage](week-02-intermediate-python-and-oop/day-14-pytest-and-tdd.md) | `parametrize`, `monkeypatch`, `unittest.mock`, TDD | ✅ Ready |
| **Labs** | [Week 2 Practice Labs (Easy → Medium → Difficult)](week-02-intermediate-python-and-oop/practice-labs.md) | Value object, streaming parser, retryable payment service | ✅ Ready |
| **Interview** | [Week 2 Top 10 Interview Questions](week-02-intermediate-python-and-oop/interview-questions.md) | OOP, MRO, Generators, Decorators, Pytest | ✅ Ready |

---

### Week 3: Advanced Python, Concurrency & Internals (`Advanced`) — ⏳ Planned
> Master Python internals, memory optimization, static typing at scale, and high-throughput concurrency.

| Day | Topic | Core Focus | Status |
| :--- | :--- | :--- | :--- |
| **Day 15** | [Advanced Typing: Generics, `ParamSpec` & `mypy`](week-03-advanced-python-and-concurrency/day-15-advanced-typing.md) | PEP 695 generics, `TypeGuard`, strict `mypy`/`pyright` | ⏳ Planned |
| **Day 16** | [Descriptors, Properties & Metaclasses](week-03-advanced-python-and-concurrency/day-16-descriptors-and-metaclasses.md) | `__get__`/`__set__`, `__init_subclass__`, metaclass risks | ⏳ Planned |
| **Day 17** | [Memory Management, GC, `__slots__` & `weakref`](week-03-advanced-python-and-concurrency/day-17-memory-gc-and-slots.md) | Refcounting, cyclic GC, memory footprint reduction | ⏳ Planned |
| **Day 18** | [GIL, Threading, Multiprocessing & Free-Threading](week-03-advanced-python-and-concurrency/day-18-gil-threading-and-multiprocessing.md) | I/O vs CPU-bound, `ThreadPoolExecutor`, PEP 703 | ⏳ Planned |
| **Day 19** | [AsyncIO Deep Dive: Event Loop & `TaskGroup`](week-03-advanced-python-and-concurrency/day-19-asyncio-deep-dive.md) | Coroutines, structured concurrency, backpressure | ⏳ Planned |
| **Day 20** | [Async Networking, `httpx`, Retries & Rate Limiting](week-03-advanced-python-and-concurrency/day-20-async-networking-and-httpx.md) | Connection pooling, timeouts, circuit breakers | ⏳ Planned |
| **Day 21** | [Profiling, Benchmarking & Optimization](week-03-advanced-python-and-concurrency/day-21-profiling-and-optimization.md) | `cProfile`, `py-spy`, `tracemalloc`, algorithmic wins | ⏳ Planned |
| **Labs** | [Week 3 Practice Labs (Easy → Medium → Difficult)](week-03-advanced-python-and-concurrency/practice-labs.md) | Async scraper, rate-limited worker pool, profiler lab | ⏳ Planned |
| **Interview** | [Week 3 Top 10 Interview Questions](week-03-advanced-python-and-concurrency/interview-questions.md) | GIL, AsyncIO, Memory/GC, Descriptors | ⏳ Planned |

---

### Week 4: Production Engineering, System Design & Capstone (`Expert`) — ⏳ Planned
> Architect, secure, observe, containerize, and ship production Python services.

| Day | Topic | Core Focus | Status |
| :--- | :--- | :--- | :--- |
| **Day 22** | [Clean Architecture, DI & 12-Factor Config](week-04-production-engineering-and-capstone/day-22-clean-architecture-and-config.md) | `pydantic-settings`, hexagonal boundaries | ⏳ Planned |
| **Day 23** | [Production APIs with FastAPI & Pydantic v2](week-04-production-engineering-and-capstone/day-23-fastapi-production-apis.md) | Lifespan, dependency injection, error schemas | ⏳ Planned |
| **Day 24** | [Databases, SQLAlchemy 2.0 Async & Migrations](week-04-production-engineering-and-capstone/day-24-sqlalchemy-async-and-migrations.md) | Async sessions, N+1 prevention, Alembic | ⏳ Planned |
| **Day 25** | [Structured Logging (`structlog`) & OpenTelemetry](week-04-production-engineering-and-capstone/day-25-logging-and-observability.md) | Correlation IDs, metrics, distributed tracing | ⏳ Planned |
| **Day 26** | [Security, Auth (JWT/OAuth2) & Supply Chain](week-04-production-engineering-and-capstone/day-26-security-and-auth.md) | OWASP API Top 10, secret handling, `uv` lockfiles | ⏳ Planned |
| **Day 27** | [Packaging, Multi-Stage Docker (`uv`) & CI/CD](week-04-production-engineering-and-capstone/day-27-docker-packaging-and-cicd.md) | Non-root containers, GitHub Actions quality gates | ⏳ Planned |
| **Day 28** | [Design Patterns & Distributed Queues in Python](week-04-production-engineering-and-capstone/day-28-design-patterns-and-queues.md) | Strategy, Factory, Outbox, idempotent workers | ⏳ Planned |
| **Day 29** | [**Capstone Project**: Async Webhook & Job Processor](week-04-production-engineering-and-capstone/day-29-capstone-project.md) | End-to-end production service with tests & Docker | ⏳ Planned |
| **Day 30** | [**Final Mock Interview**: Coding & System Design](week-04-production-engineering-and-capstone/day-30-final-mock-interview.md) | Full simulated FAANG + Enterprise Architect round | ⏳ Planned |
| **Labs** | [Week 4 Practice Labs (Easy → Medium → Difficult)](week-04-production-engineering-and-capstone/practice-labs.md) | FastAPI health/metrics, async DB repo, Docker CI | ⏳ Planned |
| **Interview** | [Week 4 Top 10 Interview Questions](week-04-production-engineering-and-capstone/interview-questions.md) | System Design, FastAPI, DB scaling, Security | ⏳ Planned |

---

## How to Use This Repo

1. **Follow one day at a time** — Spend 60–90 minutes reading the day's guide, running both the `❌ BAD` and `✅ GOOD` examples, and completing the daily exercise.
2. **Do not skip the Practice Labs** — At the end of each week, build all three labs (Easy → Medium → Difficult) and verify every item in the **Definition of Done** checklist.
3. **Test yourself with the Interview Questions** — Explain answers out loud before reading the senior-level rubric.

---

## Quick Start (2026 Setup)

```bash
# 1. Install uv (macOS / Linux)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 1. Install uv (Windows PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# 2. Clone this repository
git clone https://github.com/CodeAdmirerDev/python-zero-to-production.git
cd python-zero-to-production

# 3. Install Python 3.13+ via uv and create a sandbox environment
uv python install 3.13
uv init sandbox && cd sandbox
uv run python --version
```
