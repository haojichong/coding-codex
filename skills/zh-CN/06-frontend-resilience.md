---
description: "前端断网、超时控制与优雅降级机制"
globs: "*.{ts,tsx,vue,js,jsx}"
---
<context>
适用于前端发起的 API 网络请求场景。
</context>
<rules>
1. 所有的 API 调用都必须具备明确的超时限制。
2. 对于 GET 请求，必须实现失败重试机制。
3. 当后端服务不可用或断网时，UI 界面必须展示优雅的错误占位图（Fallback），绝对禁止出现白屏或空白页。
</rules>
