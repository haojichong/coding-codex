---
description: "RBAC, authorization, and data sanitization rules."
globs: "*.{py,java,go}"
---
<context>
Applies to API security and log sanitization. Covers all backend services requiring authentication and data protection.
</context>
<rules>
1. All protected APIs must pass through Authentication/Authorization middleware. Return 401 for unauthenticated requests, 403 for insufficient permissions.
2. Prevent unauthorized access—data operations MUST verify data ownership. Queries MUST include `WHERE user_id = :currentUserId` or equivalent data-scope filtering. NEVER trust client-supplied IDs to operate on data directly (prevent IDOR attacks).
3. NEVER print sensitive information in logs. Sensitive field list: `password`, `token`, `secret`, `creditCard`, `idCard`, `privateKey`. All sensitive fields MUST be masked before logging (e.g., replace with `***`).
4. Return only necessary data from APIs. NEVER return raw `SELECT *` results containing password hashes, secret keys, or other sensitive fields to the frontend.
</rules>
<anti-pattern>
❌ Query by ID without ownership check: `SELECT * FROM orders WHERE id = :orderId` — missing `AND user_id = :currentUserId`
❌ Logging tokens: `log.info("User token: " + token)` — credential leakage
❌ Trusting client-supplied userId: `DELETE FROM data WHERE user_id = :requestBody.userId`
❌ Returning full user object (with password_hash, secret_key fields)
</anti-pattern>
<examples>
✅ Secure query: `SELECT id, name, email FROM orders WHERE id = :orderId AND user_id = :currentUserId`
✅ Log masking: `log.info("User login: " + maskSensitive(token))` → outputs `User login: eyJ***...`
</examples>
