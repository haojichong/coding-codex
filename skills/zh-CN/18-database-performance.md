---
description: "防 N+1 查询与数据库性能优化规范"
globs: "*.{py,java,go}"
---
<context>
防止 AI 生成导致数据库高负载的低效代码。适用于所有涉及数据库查询的业务逻辑。
</context>
<rules>
1. 绝对严禁在循环体（For/While）中执行数据库查询或远程 RPC 调用。
2. 所有集合数据的关联处理，必须使用批量查询（`IN` 语句）提前查出。`IN` 子句参数数量不得超过 1000 个，超过时必须分批查询（如每批 500）。
3. 查出数据后，必须在内存中使用字典/Map 进行组装和关联匹配，禁止嵌套循环遍历匹配。
4. 查询必须只选取需要的列（指定字段），禁止在业务代码中使用 `SELECT *`。ORM 查询也必须通过 `.only()`/`@Query` 等方式指定返回字段。
</rules>
<anti-pattern>
❌ 循环中查询（N+1）：`for user in users: detail = db.query(Detail).filter(user_id=user.id)`
❌ 无限制 IN 查询：`WHERE id IN (几千个ID)` — 可能超出数据库参数限制或导致慢查询
❌ 业务代码中 `SELECT *`：`db.query(User).all()` — 拉取不需要的大字段（如 blob、text）
❌ 嵌套循环匹配：`for u in users: for d in details: if d.user_id == u.id` — O(n²) 复杂度
</anti-pattern>
<examples>
✅ 批量查询 + Map 组装：
```python
user_ids = [u.id for u in users]
details = db.query(Detail).filter(Detail.user_id.in_(user_ids)).all()
detail_map = {d.user_id: d for d in details}  # Map 索引
for user in users:
    user.detail = detail_map.get(user.id)      # O(1) 查找
```
✅ 指定字段查询：`db.query(User.id, User.name, User.email).filter(...)`
✅ 分批 IN 查询：将 3000 个 ID 拆分为 6 批，每批 500 个执行查询后合并结果
</examples>
