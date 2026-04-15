---
description: "API design and response format standards."
globs: "*.{py,java,go,ts}"
---
<context>
Applies when designing new RESTful APIs.
</context>
<rules>
1. Enforce camelCase naming for JSON payloads.
2. Use a fixed, standardized wrapper for all API responses (e.g., `{code, message, data}`).
3. Pagination APIs must follow a fixed response schema (e.g., `{total, page, size, items}`).
</rules>
