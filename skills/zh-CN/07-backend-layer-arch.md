---
description: "后端分层架构（Controller/Service/Repo）的严格隔离限制"
globs: "*.{py,java,go}"
---
<context>
保持后端架构职责单一原则的分层规范。
</context>
<rules>
1. **Controller 层**：仅负责参数校验、调用 Service、组装响应。严禁在此编写业务逻辑或 SQL。
2. **Service 层**：核心业务逻辑所在，负责事务与权限。必须是原子化的可复用单元。
3. **Repository 层**：仅负责数据库 CRUD。复杂查询在此封装。严禁在 Service 层直接拼接 SQL。
4. **跨层调用规则**：禁止跨层调用。Controller 不得调用 Repo，Service 不得调用 Controller。
</rules>
