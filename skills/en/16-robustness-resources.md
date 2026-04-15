---
description: "Resource cleanup and preventing memory leaks."
globs: "*.{py,java,go,ts}"
---
<context>
Applies to I/O operations, DB connections, and async timers.
</context>
<rules>
1. File streams, database connections, Redis locks, and intervals/timers MUST be explicitly closed/destroyed.
2. Always perform cleanup in `finally` blocks (backend) or `onUnmounted`/`useEffect-cleanup` lifecycle hooks (frontend) to prevent memory leaks.
</rules>
