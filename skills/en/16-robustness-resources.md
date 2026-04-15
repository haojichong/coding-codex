---
description: "Resource cleanup and preventing memory leaks."
globs: "*.{py,java,go,ts}"
---
<context>
Applies to I/O operations, DB connections, locks, and async timers. Ensures every acquired resource has a corresponding release path.
</context>
<rules>
1. File streams, database connections, Redis locks, and intervals/timers MUST be explicitly closed/destroyed. NEVER rely on GC for resource cleanup.
2. **Backend resource cleanup**: MUST use language-level safety mechanisms—Python: `with` statement or `try/finally`; Java: `try-with-resources`; Go: `defer`. NEVER open resources in unprotected code paths.
3. **Frontend resource cleanup**: `setInterval`/`setTimeout`/`addEventListener`/WebSocket connections MUST be cleaned up on component unmount—React: in `useEffect` cleanup function; Vue: in `onUnmounted` hook.
</rules>
<anti-pattern>
❌ Backend file stream without finally: `f = open(path); data = f.read()` — file handle leak on exception
❌ Frontend timer without cleanup: `useEffect(() => { setInterval(fn, 1000) }, [])` — missing cleanup return
❌ Java manual close not in finally: `conn = getConnection(); ... conn.close()` — connection leak on exception
❌ Go without defer: `f, _ := os.Open(path); ... f.Close()` — early return skips close
</anti-pattern>
<examples>
✅ Python: `with open(path) as f: data = f.read()`
✅ Java: `try (var conn = dataSource.getConnection()) { ... }`
✅ Go: `f, err := os.Open(path); if err != nil { return err }; defer f.Close()`
✅ React:
```jsx
useEffect(() => {
  const timer = setInterval(fn, 1000);
  return () => clearInterval(timer); // cleanup
}, []);
```
</examples>
