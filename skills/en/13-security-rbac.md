---
description: "RBAC, authorization, and data sanitization rules."
globs: "*.{py,java,go}"
---
<context>
Applies to API security and log sanitization.
</context>
<rules>
1. All protected APIs must pass through Authentication/Authorization middleware.
2. Explicitly verify if the current user has permission to access/modify the requested resource ID (Prevent IDOR).
3. NEVER print passwords, Tokens, or sensitive credentials in logs.
4. NEVER return raw `SELECT *` data containing password hashes to the frontend.
</rules>
