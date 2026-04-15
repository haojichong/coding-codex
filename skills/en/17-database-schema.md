---
description: "Database table design and audit field constraints."
globs: "*.{sql,py,java}"
---
<context>
Applies to ORM model creation and database migrations.
</context>
<rules>
1. **Audit Fields**: ALL business data tables MUST include standard audit fields: `id` (PK), `created_at`, `updated_at`, `deleted_at` (soft delete), `created_by`, `updated_by`. Junction tables (association tables) and configuration tables may selectively include them based on context.
2. **Foreign Key Naming**: All foreign keys must be explicitly named (e.g., `fk_order_user_id`).
3. **Cascade Policy**: Cascade deletion policies (CASCADE/RESTRICT/SET NULL) must be explicitly documented in comments.
4. **Naming Convention**: Table names use snake_case plural (e.g., `user_orders`); column names use snake_case; index naming `idx_table_column` (e.g., `idx_orders_user_id`); unique index `uk_table_column`.
5. **Data Types**: Monetary fields MUST use `DECIMAL`, NEVER `FLOAT/DOUBLE`; status fields SHOULD use `TINYINT` with enum comments, or `ENUM`/`VARCHAR` to store readable values (e.g., `'ACTIVE'`, `'INACTIVE'`).
6. **Soft Delete Filter**: Tables with `deleted_at` MUST default-filter deleted records in all queries. Configure a global soft-delete filter at the ORM layer.
</rules>
<anti-pattern>
❌ FLOAT for monetary values:
```sql
-- Forbidden: floating-point precision loss causes calculation errors
price FLOAT DEFAULT 0
```
❌ Missing audit fields:
```sql
-- Forbidden: business table without standard audit fields
CREATE TABLE products (
  id BIGINT PRIMARY KEY,
  name VARCHAR(100)
);
```
</anti-pattern>
<examples>
✅ Standard table creation:
```sql
CREATE TABLE user_orders (
  id          BIGINT AUTO_INCREMENT PRIMARY KEY,
  user_id     BIGINT       NOT NULL COMMENT 'User ID',
  amount      DECIMAL(12,2) NOT NULL DEFAULT 0.00 COMMENT 'Order amount',
  status      TINYINT      NOT NULL DEFAULT 0 COMMENT '0-Pending 1-Paid 2-Cancelled',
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
