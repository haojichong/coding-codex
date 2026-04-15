---
description: "数据库表结构设计与审计字段强制要求"
globs: "*.{sql,py,java}"
---
<context>
适用于数据库表结构设计和 ORM 实体创建。
</context>
<rules>
1. 所有业务表必须包含标准审计字段：`id`（主键）、`created_at`、`updated_at`、`deleted_at`（软删除）、`created_by`、`updated_by`。严禁省略。
2. 所有外键关联必须显式命名（如 `fk_order_user_id`）。
3. 必须在设计文档或注释中明确说明级联删除策略（CASCADE/RESTRICT/SET NULL）。
</rules>
