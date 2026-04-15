---
description: "防 N+1 查询与数据库性能优化规范"
globs: "*.{py,java,go}"
---
<context>
防止 AI 生成导致数据库高负载的低效代码。
</context>
<rules>
1. 绝对严禁在循环体（For/While）中执行数据库查询或远程 RPC 调用。
2. 所有集合数据的关联处理，必须使用批量查询（`IN` 语句）提前查出。
3. 查出数据后，必须在内存中使用字典/Map 进行组装和关联匹配。
</rules>
<anti-pattern>
❌ `for user in users: detail = db.query(Detail).filter(user_id=user.id) # 典型的 N+1 问题`
</anti-pattern>
