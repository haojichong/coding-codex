---
description: "前端断网、超时控制与优雅降级机制"
globs: "*.{ts,tsx,vue,js,jsx}"
---
<context>
适用于前端发起的 API 网络请求场景。
</context>
<rules>
1. **超时限制**：API 请求默认超时 10 秒，文件上传类请求超时 60 秒。禁止使用无限等待的默认配置（如 `timeout: 0` 或不设置 timeout）。
2. **GET 重试**：GET 请求失败自动重试最多 3 次，间隔采用指数退避（1s → 2s → 4s）。POST/PUT/DELETE 等写操作禁止自动重试。
3. **Fallback UI**：当后端不可用或断网时，UI 必须展示用户可理解的错误描述和重试按钮。禁止展示空白页、原始错误堆栈或技术性报错信息（如 `TypeError: Failed to fetch`）。
</rules>
<anti-pattern>
❌ 无超时配置：
```ts
// 禁止：无超时，请求可能永远挂起
const res = await fetch("/api/data");
```
❌ 白屏报错：
```tsx
// 禁止：直接展示原始错误
catch (e) {
  return <div>{e.message}</div>;
}
```
</anti-pattern>
<examples>
✅ 正确的超时与重试配置：
```ts
const api = axios.create({
  timeout: 10_000,             // 默认 10 秒
  retries: 3,                  // GET 重试 3 次
  retryDelay: (n) => 2 ** n * 1000, // 指数退避
});
```
✅ 正确的 Fallback UI：
```tsx
<ErrorFallback
  message="网络连接失败，请检查网络后重试"
  onRetry={() => refetch()}
/>
```
</examples>
