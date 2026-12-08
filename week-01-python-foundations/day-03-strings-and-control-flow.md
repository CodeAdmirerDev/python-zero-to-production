# Day 03: Strings, F-Strings & Control Flow

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Write clean, readable text processing and branching logic using modern f-strings, truthiness rules, and structural pattern matching (`match/case`).

---

## Concept 1: Strings, Slicing & Modern F-Strings

### 1. What It Is (Plain English + Analogy)
A Python `str` is an **immutable** sequence of Unicode characters.
- **Slicing** (`s[start:stop:step]`) extracts substrings cleanly without `IndexError`.
- **F-strings** (`f"..."`) evaluate expressions directly inside string literals and support alignment, number formatting, and `f"{var=}"` debug printing. (Since Python 3.12+, f-strings even allow nested quotes and multi-line expressions!)

**Analogy:** Slicing is like using a pair of scissors on a photocopy of a receipt—you can cut out lines 2 to 5 without damaging the original receipt, and if you ask for lines 2 to 100 on a 10-line receipt, it politely gives you lines 2 to 10 without crashing.

### 2. Why It Is Required (What Breaks Without It)
- **Slow & unreadable formatting:** Legacy `%` formatting and `.format()` are verbose and error-prone when positional arguments shift.
- **Log injection / formatting bugs:** Improper string building in logs or SQL (e.g., f-strings inside SQL queries!) causes **SQL Injection** vulnerabilities.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Concatenation + unsafe SQL f-string):**
```python
user_input = "admin' OR '1'='1"
# SECURITY VULNERABILITY: Never use f-strings to build SQL!
query = f"SELECT * FROM users WHERE username = '{user_input}'"

# Ugly formatting
latency = 0.045678
msg = "Latency: " + str(round(latency * 1000, 2)) + " ms"
```

**✅ GOOD (F-strings for display/debugging, parameterized queries for SQL):**
```python
service = "auth-api"
latency_ms = 45.678
requests = 1250000

# Clean f-string formatting: thousands separator + 2 decimal places
print(f"[{service:>10}] requests={requests:,} | latency={latency_ms:.2f}ms")

# Python 3.8+ debug specifier `=`
status_code = 200
print(f"{status_code=}")  # Outputs: status_code=200

# Safe slicing (never raises IndexError)
token = "tok_live_987654321"
masked = f"{token[:9]}...{token[-4:]}"
print(f"Masked token: {masked}")
```

**Visual Input / Output Table:**

| Expression | Input | Output | Use Case |
| :--- | :--- | :--- | :--- |
| `f"{1250000:,}"` | `1250000` | `"1,250,000"` | Human-readable metrics |
| `f"{45.678:.2f}"` | `45.678` | `"45.68"` | Fixed precision display |
| `f"{status_code=}"` | `200` | `"status_code=200"` | Quick debugging |
| `token[-4:]` | `"tok_live_987654321"` | `"4321"` | Masking secrets in logs |

### 4. Production Best Practices
- **Never** use f-strings for SQL queries, shell commands, or HTML templates (use parameterized queries, `subprocess.run([...])` lists, or escaping templates).
- Always mask PII/secrets (`token[-4:]`) before logging.
- Note for logging: In `logging.info("User %s", user_id)`, prefer `%s` lazy formatting over f-strings so Python doesn't format strings if the log level is disabled.

---

## Concept 2: Control Flow, Truthiness & Guard Clauses

### 1. What It Is (Plain English + Analogy)
Control flow (`if` / `elif` / `else`) decides which branch of code executes. Python evaluates any object in a boolean context using **Truthiness**:
- **Falsy values:** `False`, `None`, `0`, `0.0`, `""`, `[]`, `{}`, `set()`.
- **Truthy values:** Almost everything else (non-zero numbers, non-empty collections/strings).

**Analogy:** Instead of nesting 5 locked doors inside each other (deep `if` nesting), **guard clauses** are like a bouncer at the front door: check invalid conditions immediately and exit early, leaving the happy path flat and readable.

### 2. Why It Is Required (What Breaks Without It)
- **Arrow anti-pattern:** Deeply nested `if/else` blocks are hard to read, easy to break when adding a new condition, and hide edge cases.
- **Truthiness trap with `0`:** Writing `if count:` when `0` is a valid count treats `0` the same as `None` (missing), causing silent bugs!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Deep nesting + `0` truthiness bug):**
```python
def process_discount_bad(user: dict | None, discount: int | None) -> str:
    if user is not None:
        if user.get("active"):
            if discount:  # BUG: 0% discount is treated as missing!
                return f"Applied {discount}% discount"
            else:
                return "No discount provided"
        else:
            return "User inactive"
    else:
        return "No user"
```

**✅ GOOD (Flat guard clauses + explicit `is None` check):**
```python
def process_discount_good(user: dict | None, discount: int | None) -> str:
    if user is None:
        return "No user"
    if not user.get("active"):
        return "User inactive"
    if discount is None:
        return "No discount provided"

    return f"Applied {discount}% discount"


print(process_discount_good({"active": True}, 0))  # Applied 0% discount
```

### 4. Production Best Practices
- Use **guard clauses** (early `return`) to keep nesting depth ≤ 2 levels.
- When `0`, `""`, or `[]` are valid values distinct from "missing", **always** check `if x is None:` instead of `if not x:`.

---

## Concept 3: Structural Pattern Matching (`match` / `case`, Python 3.10+)

### 1. What It Is (Plain English + Analogy)
`match` / `case` is far more powerful than a C/Java `switch` statement. It inspects both the **shape (structure)** and **values** of data (dicts, lists, tuples, objects) and unpacks variables in one step.

**Analogy:** A `switch` statement only checks a single number on a ticket. `match/case` is like a smart mail sorter that looks at the envelope size, zip code, and stamp color simultaneously and routes it to the right bin.

### 2. Why It Is Required (What Breaks Without It)
Parsing nested API payloads, webhook events, or CLI commands with `if/elif` chains requires repetitive `isinstance()`, `"key" in d`, and `len()` checks that easily crash with `KeyError`.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Verbose, fragile `if/elif` for event routing):**
```python
def handle_event_bad(event: dict) -> str:
    if event.get("type") == "order_created" and "order_id" in event and "amount" in event:
        if event["amount"] > 0:
            return f"Order {event['order_id']} for ${event['amount']}"
    elif event.get("type") == "user_deleted" and "user_id" in event:
        return f"Deleted user {event['user_id']}"
    return "Ignored unknown event"
```

**✅ GOOD (`match` / `case` with structure unpacking & guards):**
```python
def handle_event_good(event: dict) -> str:
    match event:
        case {"type": "order_created", "order_id": oid, "amount": amt} if amt > 0:
            return f"Order {oid} for ${amt}"
        case {"type": "user_deleted", "user_id": uid}:
            return f"Deleted user {uid}"
        case _:
            return "Ignored unknown event"


print(handle_event_good({"type": "order_created", "order_id": "A-101", "amount": 49.99}))
print(handle_event_good({"type": "ping"}))
```

### 4. Production Best Practices
- Always include a wildcard fallback `case _:` (and log unexpected payloads) so unknown events don't fail silently.
- Use `match/case` for **structural dispatch** (ASTs, JSON events, state machines); use a simple `dict` lookup for flat 1-to-1 key mapping.

---

## Daily Practice Exercise (15 Minutes)

1. Write a function `mask_email(email: str) -> str` that turns `"alice.smith@company.com"` into `"a***h@company.com"` using slicing and f-strings.
2. Refactor a 4-level nested `if/else` function into flat guard clauses.
3. Write a `match/case` command parser that handles `["GET", url]`, `["POST", url, body]`, and any invalid command tuple/list.
