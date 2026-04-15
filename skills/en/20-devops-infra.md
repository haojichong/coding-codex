---
description: "DevOps, Containerization, Nginx, and Object Storage rules."
globs: "Dockerfile,docker-compose.yml,nginx.conf,*.{ts,py,java}"
---
<context>
Infrastructure and deployment-readiness requirements.
</context>
<rules>
1. **Docker**: Provide multi-stage build Dockerfiles and `docker-compose.yml`. NO hardcoded secrets; inject exclusively via `.env`.
2. **Nginx**: Proxy APIs using explicit `location` blocks (e.g., `/api/`). Long-lived/WebSocket connections MUST explicitly configure `connection_upgrade` headers.
3. **Storage**: Use Object Storage (MinIO/S3) for files. Isolate paths/buckets (e.g., prod vs dev). Large file transfers should use client direct-upload/pre-signed URLs, bypassing backend memory.
</rules>
