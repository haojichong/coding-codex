---
description: "防止内存溢出的资源释放闭环规范"
globs: "*.{py,java,go,ts}"
---
<context>
适用于文件流、数据库连接、锁、定时器等资源管理。确保所有获取的资源都有对应的释放逻辑。
</context>
<rules>
1. 所有占用的外部资源（文件流、DB 连接、Redis 锁）以及前端的定时器，都必须显式关闭/销毁，禁止依赖 GC 自动回收。
2. **后端资源清理**：必须使用语言级安全机制确保资源释放——Python 用 `with` 语句或 `try/finally`；Java 用 `try-with-resources`；Go 用 `defer`。禁止在无保护的代码路径中打开资源。
3. **前端资源清理**：`setInterval`/`setTimeout`/`addEventListener`/WebSocket 连接必须在组件卸载时清理——React 在 `useEffect` 的 cleanup 函数中执行；Vue 在 `onUnmounted` 钩子中执行。
</rules>
<anti-pattern>
❌ 后端文件流无 finally：`f = open(path); data = f.read()` — 异常时文件句柄泄漏
❌ 前端未清理定时器：`useEffect(() => { setInterval(fn, 1000) }, [])` — 缺少 cleanup 返回
❌ Java 手动关闭连接但未放在 finally 中：`conn = getConnection(); ... conn.close()` — 异常时连接泄漏
❌ Go 中未使用 defer：`f, _ := os.Open(path); ... f.Close()` — 中途 return 导致未关闭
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
