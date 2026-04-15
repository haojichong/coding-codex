---
description: "核心业务的防重与幂等性控制设计"
globs: "*.{py,java,go}"
---
<context>
适用于支付、状态流转、订单创建等涉及状态变更的接口。
</context>
<rules>
1. 所有状态变更接口必须实现幂等控制，可选三种机制：请求唯一 ID（Header: `X-Idempotency-Key`）、数据库唯一约束（UNIQUE INDEX）、分布式锁（Redis Lock）。
2. 场景推荐——创建类接口使用 `X-Idempotency-Key` 去重；状态流转类使用数据库乐观锁（`WHERE status = 'pending'`）或状态机校验；支付类使用分布式锁 + 业务流水号双重保障。
3. 客户端必须生成并通过 Header `X-Idempotency-Key` 传递幂等键（推荐 UUID v4），服务端必须在执行业务逻辑前校验该键是否已处理，已处理则直接返回上次结果。
4. 幂等键的存储有效期不得少于 24 小时，超时后允许重新处理。存储介质推荐 Redis（带 TTL）或数据库幂等表。
</rules>
<anti-pattern>
❌ 无幂等控制，直接执行业务逻辑：
```python
@app.post("/api/orders")
def create_order(req):
    order = Order.create(req.data)  # 重复请求会创建多条订单
    return order
```
❌ 状态流转未校验当前状态：
```java
order.setStatus("paid");  // 未检查当前是否为 pending，可能重复扣款
orderDao.update(order);
```
</anti-pattern>
<examples>
✅ 幂等键校验流程（创建类接口）：
```python
@app.post("/api/orders")
def create_order(req):
    key = req.headers["X-Idempotency-Key"]
    cached = redis.get(f"idempotent:{key}")
    if cached:
        return json.loads(cached)  # 直接返回上次结果
    order = Order.create(req.data)
    redis.set(f"idempotent:{key}", json.dumps(order), ex=86400)
    return order
```
✅ 状态流转使用乐观锁：
```sql
UPDATE orders SET status = 'paid'
WHERE id = 1001 AND status = 'pending';
-- affected_rows = 0 表示状态已变更，拒绝重复操作
```
</examples>
