# Day 26: Security, Auth (JWT / HMAC), Secrets & Supply Chain

> **Week 4 — Production Engineering & System Design** | **Level:** Beginner to Senior Architect  
> **Goal:** Eliminate common Python security vulnerabilities (timing attacks, unsafe deserialization, SSRF/SQLi, weak password hashing) and verify webhook signatures safely.

---

## Concept 1: Constant-Time Comparison, Password Hashing & Webhook Signatures

### 1. What It Is (Plain English + Analogy)
- **Password Hashing:** Never store plaintext or fast SHA-256 hashes of passwords; use slow, salted memory-hard algorithms (**Argon2id** or **bcrypt**).
- **HMAC Webhook Verification:** Services like Stripe/GitHub sign webhook payloads with a shared secret. Always verify signatures using **`hmac.compare_digest()`** (constant-time comparison).

**Analogy:** Using `==` to compare a secret token is like a safe that **clicks loudly on each right digit**—an attacker measures response time (`timing attack`) to guess your secret one character at a time. `hmac.compare_digest` checks the whole lock in constant silence.

### 2. Why It Is Required (What Breaks Without It)
- **Timing attacks:** `if signature == expected:` short-circuits on the first mismatched byte.
- **Pickle RCE:** Calling `pickle.loads(untrusted_bytes)` executes **arbitrary OS commands** on your server! Never unpickle untrusted data—use JSON or Pydantic.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Timing-attack vulnerable `==`, unsafe `pickle`, `yaml.load`):**
```python
import pickle


def verify_sig_bad(provided: str, expected: str) -> bool:
    return provided == expected  # Timing side-channel!


def load_payload_bad(raw: bytes):
    return pickle.loads(raw)  # CRITICAL RCE VULNERABILITY on untrusted input!
```

**✅ GOOD (Constant-time HMAC-SHA256 verification + safe JSON parsing):**
```python
import hashlib
import hmac
import json


def verify_webhook_signature(secret: bytes, payload: bytes, signature_hex: str) -> bool:
    """Verify HMAC-SHA256 signature in constant time."""
    expected = hmac.new(secret, payload, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature_hex)


secret = b"whsec_super_secret_key"
body = b'{"event": "invoice.paid", "amount": 5000}'
valid_sig = hmac.new(secret, body, hashlib.sha256).hexdigest()

print("Valid signature?  ", verify_webhook_signature(secret, body, valid_sig))
print("Tampered payload? ", verify_webhook_signature(secret, b"{}", valid_sig))
print("Parsed safely:    ", json.loads(body))
```

### 4. Production Best Practices
- **Never** use `pickle.loads()`, `eval()`, `exec()`, `yaml.load()` (use `yaml.safe_load()`), or `subprocess.run(..., shell=True)` with user input.
- Run `ruff` security rules (`S` / flake8-bandit) and `uv audit` / Dependabot in CI to catch vulnerable dependencies.
- For JWTs (`PyJWT` / `authlib`), **always** pin allowed algorithms (`algorithms=["HS256"]` or `["RS256"]`) to prevent `alg=none` bypass attacks, and enforce short `exp` lifetimes.

---

## Daily Practice Exercise (15 Minutes)

1. Implement `verify_webhook_signature(secret: bytes, payload: bytes, header_sig: str) -> bool` supporting the `"sha256=<hex>"` prefix format used by GitHub webhooks.
2. Write `pytest` cases testing valid signature, wrong secret, tampered body, and missing `"sha256="` prefix.
