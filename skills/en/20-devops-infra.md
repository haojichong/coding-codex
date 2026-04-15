---
description: "DevOps, Containerization, Nginx, and Object Storage rules."
globs: "Dockerfile,docker-compose.yml,nginx.conf,*.{ts,py,java}"
---
<context>
Infrastructure and deployment-readiness requirements.
</context>
<rules>
1. **Docker**: Dockerfile MUST use multi-stage builds (builder stage for compilation + runtime stage with minimal base image like `alpine`). Production images MUST NOT contain build toolchains. Provide a `docker-compose.yml`.
2. **Environment Variables**: All secrets injected via `.env`, NEVER hardcoded. Use unified prefix grouping: `APP_` (application), `DB_` (database), `REDIS_` (cache), `OSS_` (object storage). Project root MUST include `.env.example` listing all required variables with comments.
3. **Nginx**: Proxy APIs using explicit `location` blocks. Long-lived/WebSocket connections MUST explicitly configure `connection_upgrade` headers.
4. **Object Storage**: Use Object Storage (MinIO/S3) abstraction for files. Large file transfers MUST use client direct-upload/pre-signed URLs, NEVER stream entire files through backend memory.
5. **Health Check**: All services MUST expose a health check endpoint (`/health` or `/api/health`). `docker-compose.yml` MUST configure `healthcheck`.
</rules>
<anti-pattern>
❌ Single-stage Dockerfile:
```dockerfile
# Forbidden: production image contains build tools, bloated and insecure
FROM node:18
COPY . .
RUN npm install && npm run build
CMD ["node", "dist/main.js"]
```
❌ Hardcoded secrets:
```python
# Forbidden: secrets directly in source code
DB_PASSWORD = "MyS3cretPass!"
```
</anti-pattern>
<examples>
✅ Multi-stage Dockerfile:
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
✅ .env.example:
```env
APP_PORT=3000          # Application port
DB_HOST=localhost      # Database host
DB_PASSWORD=           # Database password (required)
REDIS_URL=             # Redis connection URL
OSS_BUCKET=            # Object storage bucket name
```
</examples>
