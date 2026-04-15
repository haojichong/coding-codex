---
description: "全局异常处理与防止静默失败"
globs: "*.{py,java,go}"
---
<context>
适用于后端服务的异常处理与透传机制。
</context>
<rules>
1. 后端必须建立全局异常处理器（GlobalExceptionHandler）。
2. 严禁在 Service 层捕获异常后只打印日志而不抛出（防止静默失败）。
3. 所有业务异常必须被封装为自定义 Exception，并携带标准的错误码（Error Code）。
</rules>
<anti-pattern>
❌ `except Exception as e: print("error:", e) # 然后代码继续正常执行，这是绝对禁止的！`
</anti-pattern>
