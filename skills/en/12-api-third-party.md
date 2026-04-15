---
description: "Rules for integrating external third-party HTTP services."
globs: "*.{py,java,go,ts}"
---
<context>
Applies to outgoing HTTP/RPC requests to external APIs. Prevents system blocking or cascading failures caused by third-party service issues.
</context>
<rules>
1. All external HTTP calls MUST configure explicit timeouts (connect ≤3s, read ≤10s). NEVER use infinite default timeouts.
2. GET requests may auto-retry (max 3 times) with exponential backoff—base interval 1s, multiplier 2, max interval 30s (i.e., 1s → 2s → 4s... capped at 30s).
3. POST/PUT/DELETE requests MUST NOT auto-retry unless explicitly designed as idempotent.
4. **Circuit breaker**: When an external service fails consecutively beyond a threshold (e.g., 5 times), trigger a circuit breaker—short-circuit for 30s, then enter half-open state to probe recovery. Prevent cascading failures from piling up failed requests.
</rules>
<anti-pattern>
❌ HTTP call without timeout: `requests.get(url)` / `fetch(url)` — may block indefinitely
❌ Unthrottled retry loop: `while True: try: call_api() except: continue` — overwhelms downstream
❌ Auto-retrying POST endpoints causing duplicate order creation
❌ Ignoring circuit breaker, continuously sending requests to a downed service
</anti-pattern>
