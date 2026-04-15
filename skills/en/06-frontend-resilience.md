---
description: "Frontend network resilience and graceful degradation."
globs: "*.{ts,tsx,vue,js,jsx}"
---
<context>
Applies to API integration in frontend views.
</context>
<rules>
1. **Timeouts**: API requests default timeout 10 seconds; file upload requests timeout 60 seconds. Never use infinite-wait defaults (e.g., `timeout: 0` or omitting timeout).
2. **GET Retry**: Failed GET requests auto-retry up to 3 times with exponential backoff (1s → 2s → 4s). POST/PUT/DELETE write operations MUST NOT auto-retry.
3. **Fallback UI**: When the backend is unavailable or offline, the UI MUST display a user-friendly error description with a retry button. NEVER show blank pages, raw error stacks, or technical messages (e.g., `TypeError: Failed to fetch`).
</rules>
<anti-pattern>
❌ No timeout configured:
```ts
// Forbidden: no timeout, request may hang forever
const res = await fetch("/api/data");
```
❌ Blank screen error:
```tsx
// Forbidden: exposing raw error to user
catch (e) {
  return <div>{e.message}</div>;
}
```
</anti-pattern>
<examples>
✅ Correct timeout and retry configuration:
```ts
const api = axios.create({
  timeout: 10_000,             // default 10s
  retries: 3,                  // retry GET 3 times
  retryDelay: (n) => 2 ** n * 1000, // exponential backoff
});
```
✅ Correct Fallback UI:
```tsx
<ErrorFallback
  message="Network connection failed. Please check your connection and retry."
  onRetry={() => refetch()}
/>
```
</examples>
