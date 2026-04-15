---
description: "容器化、Nginx反代与对象存储等 DevOps 规范"
globs: "Dockerfile,docker-compose.yml,nginx.conf,*.{ts,py,java}"
---
<context>
确保代码从第一天起就为部署和运维做好准备。
</context>
<rules>
1. **容器化**：Dockerfile 必须采用多阶段构建（builder 阶段编译 + runtime 阶段使用最小基础镜像如 `alpine`），禁止在生产镜像中包含编译工具链。配套提供 `docker-compose.yml`。
2. **环境变量**：所有敏感配置通过 `.env` 注入，严禁硬编码密钥。变量命名采用统一前缀分组：`APP_`（应用配置）、`DB_`（数据库）、`REDIS_`（缓存）、`OSS_`（对象存储）。项目根目录必须提供 `.env.example` 列出所有必需变量及注释说明。
3. **Nginx**：API 路由必须通过明确的 `location` 反向代理。长连接/WebSocket 必须显式配置 `connection_upgrade` 头部防截断。
4. **对象存储**：文件上传下载统一使用对象存储（MinIO/S3）抽象层。大文件传输必须采用客户端直传/预签名 URL，严禁通过后端服务器内存做全量数据流转。
5. **健康检查**：所有服务必须暴露健康检查端点（`/health` 或 `/api/health`），`docker-compose.yml` 中必须配置 `healthcheck`。
</rules>
<anti-pattern>
❌ 单阶段 Dockerfile：
```dockerfile
# 禁止：生产镜像包含编译工具，体积臃肿且有安全风险
FROM node:18
COPY . .
RUN npm install && npm run build
CMD ["node", "dist/main.js"]
```
❌ 硬编码密钥：
```python
# 禁止：密钥直接写在代码中
DB_PASSWORD = "MyS3cretPass!"
```
</anti-pattern>
<examples>
✅ 多阶段构建 Dockerfile：
```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/main.js"]
```
✅ .env.example：
```env
APP_PORT=3000          # 应用端口
DB_HOST=localhost      # 数据库地址
DB_PASSWORD=           # 数据库密码（必填）
REDIS_URL=             # Redis 连接地址
OSS_BUCKET=            # 对象存储桶名
```
</examples>
