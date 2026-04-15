---
description: "调用第三方外部服务时的超时与重试策略"
globs: "*.{py,java,go,ts}"
---
<context>
适用于所有向外部发起的 HTTP/RPC 调用。
</context>
<rules>
1. 所有外部 HTTP 调用必须明确设置超时时间（例如：连接超时 3 秒，读取超时 10 秒）。绝对禁止使用默认的无限超时配置。
2. GET 请求允许自动重试（建议最多 3 次，并使用指数退避策略）。
3. POST/PUT/DELETE 请求绝对禁止自动重试，除非该接口已明确声明为幂等。
</rules>
