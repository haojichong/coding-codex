---
description: "容器化、Nginx反代与对象存储等 DevOps 规范"
globs: "Dockerfile,docker-compose.yml,nginx.conf,*.{ts,py,java}"
---
<context>
确保代码从第一天起就为部署和运维做好准备。
</context>
<rules>
1. **容器化**：所有服务必须配套标准化的多阶段构建 `Dockerfile` 及 `docker-compose.yml`。所有敏感配置必须通过 `.env` 注入，严禁硬编码密钥。
2. **Nginx**：API 路由必须通过明确的 `location` 反向代理。长连接/WebSocket 必须显式配置 `connection_upgrade` 头部防截断。
3. **对象存储**：文件上传下载统一使用对象存储（MinIO/S3）抽象层。大文件传输必须采用客户端直传/预签名 URL，严禁通过后端服务器内存做全量数据流转。
</rules>
