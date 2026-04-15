---
description: "后端分层架构（Controller/Service/Repo）的严格隔离限制"
globs: "*.{py,java,go}"
---
<context>
保持后端架构职责单一原则的分层规范。适用于所有采用 Controller/Service/Repository 分层的后端项目。
</context>
<rules>
1. **Controller 层**：仅负责参数校验、调用 Service、组装响应。严禁在此编写业务逻辑、事务控制或 SQL。Controller 方法体不得超过 20 行（不含参数校验注解）。
2. **Service 层**：核心业务逻辑所在，负责事务管理与权限校验。每个 Service 方法必须是原子化的可复用单元，单个方法不得超过 50 行。
3. **Repository 层**：仅负责数据库 CRUD 和查询封装。复杂查询在此封装为语义化方法（如 `findActiveUsersByRole`）。严禁在 Service 层直接拼接 SQL 或构建查询条件。
4. **跨层调用规则**：禁止跨层调用——Controller 不得调用 Repository，Service 不得调用 Controller。调用方向只允许 Controller → Service → Repository。
5. **同层调用规则**：当超过 2 个 Service 依赖同一段业务逻辑时，必须将该逻辑提取为独立的 DomainService，禁止在多个 Service 中复制粘贴相同逻辑。
</rules>
<anti-pattern>
❌ Controller 中直接查询数据库：`db.query(User).filter(id=user_id)`
❌ Controller 中编写事务控制：`@Transactional` 注解放在 Controller 方法上
❌ Service 中拼接 SQL 字符串：`sql = "SELECT * FROM users WHERE " + condition`
❌ 多个 Service 复制粘贴相同的价格计算逻辑，而未提取 DomainService
</anti-pattern>
<examples>
✅ 正确的三层调用链：
```
Controller.createOrder(req)
  → OrderService.create(dto)        // 业务逻辑、事务控制
    → OrderRepository.save(entity)   // 数据持久化
    → InventoryRepository.deduct()   // 库存扣减
```
✅ 同层复用：PriceCalculationService 被 OrderService 和 QuoteService 共同调用
</examples>
