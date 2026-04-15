---
description: "Rules for integrating external third-party HTTP services."
globs: "*.{py,java,go,ts}"
---
<context>
Applies to outgoing HTTP requests to external APIs.
</context>
<rules>
1. All external HTTP calls MUST configure explicit timeouts (e.g., connect=3s, read=10s). NEVER use infinite default timeouts.
2. GET requests can auto-retry (max 3 times, exponential backoff).
3. POST/PUT/DELETE requests MUST NOT auto-retry unless explicitly designed as idempotent.
</rules>
