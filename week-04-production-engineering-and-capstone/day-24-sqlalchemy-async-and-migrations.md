# Day 24: Databases, SQLAlchemy 2.0 Async & Migrations

> **Week 4 — Production Engineering & System Design** | **Level:** Beginner to Senior Architect  
> **Goal:** Use SQLAlchemy 2.0's modern `Mapped` / `mapped_column` async API, eliminate the classic N+1 query bug, and manage schema changes safely with Alembic.

---

## Concept 1: SQLAlchemy 2.0 Async Engine, Sessions & N+1 Prevention

### 1. What It Is (Plain English + Analogy)
**SQLAlchemy 2.0** is Python's premier ORM & SQL toolkit. In 2026 production services, we use:
- `create_async_engine` + `async_sessionmaker(expire_on_commit=False)`.
- Type-safe declarative models (`Mapped[int]`, `mapped_column(...)`).
- **Eager loading** (`selectinload` / `joinedload`) to fetch related rows in 1–2 queries instead of N+1 queries!

**Analogy (The N+1 Trap):** Imagine asking a grocery runner to fetch 50 orders. **N+1** is sending the runner to the store once to get the list of 50 order IDs, then making **50 separate car trips** to fetch the items for each order! **`selectinload`** fetches all 50 orders' items in **one extra bulk trip**.

### 2. Why It Is Required (What Breaks Without It)
- **Async `MissingGreenlet` crash:** In async SQLAlchemy, lazy loading (`order.items`) raises `sqlalchemy.exc.MissingGreenlet` because implicit sync I/O inside `await` is forbidden!
- **`expire_on_commit=True` trap:** Accessing `user.id` after `await session.commit()` triggers an implicit refresh query and crashes in async mode unless `expire_on_commit=False` is set.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (N+1 queries + missing `expire_on_commit=False`):**
```python
# Legacy pattern: triggers 1 query for orders + N queries for order.items!
# In async SQLAlchemy, lazy-loading `order.items` crashes with MissingGreenlet!
for order in orders:
    print(order.id, len(order.items))
```

**✅ GOOD (SQLAlchemy 2.0 Typed Model + Async Session + `selectinload`):**
```python
from sqlalchemy import ForeignKey, String, select
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship, selectinload


class Base(DeclarativeBase):
    pass


class Order(Base):
    __tablename__ = "orders"
    id: Mapped[int] = mapped_column(primary_key=True)
    customer: Mapped[str] = mapped_column(String(100))
    items: Mapped[list["OrderItem"]] = relationship(back_populates="order")


class OrderItem(Base):
    __tablename__ = "order_items"
    id: Mapped[int] = mapped_column(primary_key=True)
    order_id: Mapped[int] = mapped_column(ForeignKey("orders.id"))
    sku: Mapped[str] = mapped_column(String(50))
    order: Mapped[Order] = relationship(back_populates="items")


# Engine & session factory (create once at app startup):
# engine = create_async_engine("postgresql+asyncpg://...", pool_size=10, max_overflow=20)
# SessionLocal = async_sessionmaker(engine, expire_on_commit=False)


async def fetch_orders_with_items(session: AsyncSession) -> list[Order]:
    # Fetches all orders AND their items in just 2 queries total (zero N+1)!
    stmt = select(Order).options(selectinload(Order.items)).limit(50)
    result = await session.execute(stmt)
    return list(result.scalars().all())
```

### 4. Production Best Practices
- **Always** set `expire_on_commit=False` on `async_sessionmaker`.
- **Always** use `selectinload()` or `joinedload()` for relationships you will serialize—never rely on implicit lazy loading.
- Use **Alembic** (`alembic revision --autogenerate -m "..."`) for versioned schema migrations, and **always review** generated migrations before running `alembic upgrade head` in production (watch out for table locks on large tables!).

---

## Daily Practice Exercise (15 Minutes)

1. Install `sqlalchemy[asyncio]` and `aiosqlite` (`uv add "sqlalchemy[asyncio]" aiosqlite`).
2. Create an in-memory async SQLite engine (`sqlite+aiosqlite:///:memory:`), create `Order` and `OrderItem` tables, insert 2 orders with items, and query them using `selectinload(Order.items)`.
