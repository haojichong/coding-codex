---
description: "Database table design and audit field constraints."
globs: "*.{sql,py,java}"
---
<context>
Applies to ORM model creation and database migrations.
</context>
<rules>
1. ALL business tables MUST include standard audit fields: `id` (PK), `created_at`, `updated_at`, `deleted_at` (soft delete), `created_by`, `updated_by`. Omission is strictly forbidden.
2. Foreign keys must be explicitly named (e.g., `fk_order_user_id`).
3. Cascade deletion policies (CASCADE/RESTRICT/SET NULL) must be explicitly documented.
</rules>
