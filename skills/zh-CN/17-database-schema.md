---
description: "数据库表结构设计与审计字段强制要求"
globs: "*.{sql,py,java}"
---
<context>
适用于数据库表结构设计和 ORM 实体创建。
</context>
<rules>
1. **审计字段**：所有业务数据表必须包含标准审计字段：`id`（主键）、`created_at`、`updated_at`、`deleted_at`（软删除）、`created_by`、`updated_by`。中间表（关联表）和配置表可根据场景选择性包含。
2. **外键命名**：所有外键关联必须显式命名（如 `fk_order_user_id`）。
3. **级联策略**：必须在注释中明确说明级联删除策略（CASCADE/RESTRICT/SET NULL）。
4. **命名规范**：表名使用 snake_case 复数形式（如 `user_orders`）；列名使用 snake_case；索引命名 `idx_表名_列名`（如 `idx_orders_user_id`）；唯一索引 `uk_表名_列名`。
5. **数据类型**：金额字段必须使用 `DECIMAL`，禁止使用 `FLOAT/DOUBLE`；状态字段推荐 `TINYINT` 配枚举注释说明，或直接使用 `ENUM`/`VARCHAR` 存储可读值（如 `'ACTIVE'`、`'INACTIVE'`）。
6. **软删除过滤**：包含 `deleted_at` 的表，所有查询必须默认过滤已删除记录，推荐在 ORM 层配置全局软删除过滤器。
</rules>
<anti-pattern>
❌ FLOAT 存金额：
```sql
-- 禁止：浮点精度丢失导致金额计算错误
price FLOAT DEFAULT 0
```
❌ 缺少审计字段：
```sql
-- 禁止：业务表缺少标准审计字段
CREATE TABLE products (
  id BIGINT PRIMARY KEY,
  name VARCHAR(100)
);
```
</anti-pattern>
<examples>
✅ 标准建表语句：
```sql
CREATE TABLE user_orders (
  id          BIGINT AUTO_INCREMENT PRIMARY KEY,
  user_id     BIGINT       NOT NULL COMMENT '用户ID',
  amount      DECIMAL(12,2) NOT NULL DEFAULT 0.00 COMMENT '订单金额',
  status      TINYINT      NOT NULL DEFAULT 0 COMMENT '0-待支付 1-已支付 2-已取消',
  created_at  DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at  DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at  DATETIME     DEFAULT NULL,
  created_by  BIGINT       DEFAULT NULL,
  updated_by  BIGINT       DEFAULT NULL,
  INDEX idx_user_orders_user_id (user_id),
  UNIQUE INDEX uk_user_orders_order_no (order_no)
);
```
</examples>
