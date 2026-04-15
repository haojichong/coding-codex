---
description: "Frontend network resilience and graceful degradation."
globs: "*.{ts,tsx,vue,js,jsx}"
---
<context>
Applies to API integration in frontend views.
</context>
<rules>
1. All API calls must have timeouts.
2. Implement retry mechanisms for failed GET requests.
3. If the backend is unavailable or offline, the UI MUST display elegant error placeholders/fallbacks, NEVER a blank page.
</rules>
