---
description: "Strict separation of concerns for backend layers (Controller/Service/Repo)."
globs: "*.{py,java,go}"
---
<context>
Rules for maintaining Layered Architecture integrity.
</context>
<rules>
1. **Controller**: Only handles param validation, Service invocation, and response formatting. NO business logic or SQL here.
2. **Service**: Core business logic, transactions, and auth checks. Must be atomic.
3. **Repository**: Only DB CRUD. Complex queries belong here. Service layer CANNOT concatenate SQL.
4. **Cross-layer**: Controllers cannot call Repositories. Services cannot call Controllers.
</rules>
