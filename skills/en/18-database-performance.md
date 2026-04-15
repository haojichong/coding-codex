---
description: "Auditing queries to prevent N+1 performance issues."
globs: "*.{py,java,go}"
---
<context>
Applies to database query logic and ORM usage.
</context>
<rules>
1. ABSOLUTELY NO database queries or remote RPC calls inside loop iterations (For/While).
2. Collection data processing MUST use batch queries (e.g., `IN` clause) beforehand.
3. Assemble relations in memory using Map/Dict lookups.
</rules>
<anti-pattern>
❌ `for user in users: profile = db.query(Profile).filter(user_id=user.id) # N+1 problem`
</anti-pattern>
