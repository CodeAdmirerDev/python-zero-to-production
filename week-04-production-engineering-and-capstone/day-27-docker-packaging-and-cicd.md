# Day 27: Packaging, Multi-Stage Docker (`uv`) & CI/CD Quality Gates

> **Week 4 — Production Engineering & System Design** | **Level:** Beginner to Senior Architect  
> **Goal:** Build minimal, fast, non-root production Docker images using `uv` multi-stage builds, and automate quality gates (`ruff`, `mypy`, `pytest`) in GitHub Actions.

---

## Concept 1: Multi-Stage Docker Builds with `uv` (2026 Standard)

### 1. What It Is (Plain English + Analogy)
A **multi-stage `Dockerfile`** uses:
1. **Builder stage:** Installs `uv`, syncs locked dependencies (`uv sync --frozen --no-dev`) into `/app/.venv`, and compiles bytecode.
2. **Runtime stage:** Copies **only** `/app/.venv` and `src/` into a slim image, runs as a **non-root user**, and starts `uvicorn` / `gunicorn`.

**Analogy:** You don't ship the scaffolding, cranes, and cement mixers inside a finished apartment building. Multi-stage builds leave build tools behind in Stage 1 so your production container is tiny, fast, and has a minimal attack surface.

### 2. Why It Is Required (What Breaks Without It)
- **Root containers:** Running as `root` inside Docker means any app RCE vulnerability gives attackers root inside the container.
- **Unpinned builds:** Running `pip install -r requirements.txt` without a lockfile or `--frozen` installs different versions in staging vs production.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD` `Dockerfile`)

**❌ BAD (Single-stage, runs as `root`, unpinned `pip install`, leaks build cache):**
```dockerfile
FROM python:3.13
WORKDIR /app
COPY . .
RUN pip install fastapi uvicorn  # Unpinned! Slow! Runs as root!
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0"]
```

**✅ GOOD (2026 Multi-Stage `uv` Dockerfile — slim, frozen, non-root):**
```dockerfile
# Stage 1: Builder
FROM ghcr.io/astral-sh/uv:0.6-python3.13-bookworm-slim AS builder
WORKDIR /app
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

COPY src/ ./src/
RUN uv sync --frozen --no-dev

# Stage 2: Minimal Non-Root Runtime
FROM python:3.13-slim-bookworm AS runtime
WORKDIR /app

RUN useradd --create-home --shell /bin/bash appuser
COPY --from=builder --chown=appuser:appuser /app/.venv /app/.venv
COPY --from=builder --chown=appuser:appuser /app/src /app/src

ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1
USER appuser

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 4. Production Best Practices
- Always add a `.dockerignore` excluding `.git/`, `.venv/`, `__pycache__/`, `tests/`, and `.env`.
- Set `UV_COMPILE_BYTECODE=1` in the builder for faster container cold starts.
- Add a GitHub Actions CI workflow running:
  1. `uv run ruff check .`
  2. `uv run ruff format --check .`
  3. `uv run mypy .`
  4. `uv run pytest --cov=src --cov-fail-under=85`

---

## Daily Practice Exercise (15 Minutes)

1. Write a `.github/workflows/ci.yml` file for a `uv` Python 3.13 project using `astral-sh/setup-uv@v5` that runs `ruff`, `mypy`, and `pytest`.
2. Write a `.dockerignore` file for a Python FastAPI service.
