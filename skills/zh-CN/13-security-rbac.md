---
description: "RBAC 权限校验、越权防范与数据脱敏"
globs: "*.{py,java,go}"
---
<context>
接口级安全防范与日志脱敏规范。适用于所有需要身份认证和数据保护的后端服务。
</context>
<rules>
1. 所有受保护的接口必须经过鉴权中间件，未认证请求直接返回 401，权限不足返回 403。
2. 严禁越权访问——数据操作必须校验数据归属权，查询条件中必须包含 `WHERE user_id = :currentUserId` 或等效的数据权限过滤。禁止仅凭前端传入的 ID 直接操作数据（防止 IDOR 攻击）。
3. 日志中绝对禁止打印敏感信息。敏感字段清单：`password`、`token`、`secret`、`creditCard`、`idCard`、`privateKey`。日志输出前必须脱敏处理（如替换为 `***`）。
4. 接口按需返回数据，严禁通过 `SELECT *` 直接将包含密码哈希、密钥等敏感字段的对象返回给前端。
</rules>
<anti-pattern>
❌ 仅凭 ID 查询无权限校验：`SELECT * FROM orders WHERE id = :orderId` — 缺少 `AND user_id = :currentUserId`
❌ 日志打印 Token：`log.info("User token: " + token)` — 泄露凭证
❌ 前端传入 `userId` 参数直接信任：`DELETE FROM data WHERE user_id = :requestBody.userId`
❌ 接口返回完整用户对象（含 password_hash、secret_key 字段）
</anti-pattern>
<examples>
✅ 安全的数据查询：`SELECT id, name, email FROM orders WHERE id = :orderId AND user_id = :currentUserId`
✅ 日志脱敏：`log.info("User login: " + maskSensitive(token))` → 输出 `User login: eyJ***...`
</examples>
