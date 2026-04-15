---
description: "Idempotency design for state-mutating operations."
globs: "*.{py,java,go}"
---
<context>
Applies to critical operations like payments, order creation, or state transitions.
</context>
<rules>
1. All state-mutating endpoints MUST implement idempotency control using one of three mechanisms: unique request ID (Header: `X-Idempotency-Key`), database unique constraint (UNIQUE INDEX), or distributed lock (Redis Lock).
2. Recommended by scenario — creation endpoints: use `X-Idempotency-Key` for deduplication; state transitions: use database optimistic locking (`WHERE status = 'pending'`) or state machine validation; payment endpoints: use distributed lock + business transaction ID as dual safeguard.
3. Clients MUST generate and pass an idempotency key via Header `X-Idempotency-Key` (UUID v4 recommended). Servers MUST check whether the key has been processed before executing business logic; if already processed, return the previous result directly.
4. Idempotency key storage MUST have a TTL of at least 24 hours. After expiration, reprocessing is allowed. Recommended storage: Redis (with TTL) or a dedicated idempotency database table.
</rules>
<anti-pattern>
❌ No idempotency control, executing business logic directly:
```python
@app.post("/api/orders")
def create_order(req):
    order = Order.create(req.data)  # Duplicate requests create multiple orders
    return order
```
❌ State transition without checking current status:
```java
order.setStatus("paid");  // No check if current status is "pending", may double-charge
orderDao.update(order);
```
</anti-pattern>
<examples>
✅ Idempotency key validation flow (creation endpoint):
```python
@app.post("/api/orders")
def create_order(req):
    key = req.headers["X-Idempotency-Key"]
    cached = redis.get(f"idempotent:{key}")
    if cached:
        return json.loads(cached)  # Return previous result directly
    order = Order.create(req.data)
    redis.set(f"idempotent:{key}", json.dumps(order), ex=86400)
    return order
```
✅ State transition with optimistic locking:
```sql
UPDATE orders SET status = 'paid'
WHERE id = 1001 AND status = 'pending';
-- affected_rows = 0 means status already changed, reject duplicate operation
```
</examples>
