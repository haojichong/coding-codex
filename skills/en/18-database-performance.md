---
description: "Auditing queries to prevent N+1 performance issues."
globs: "*.{py,java,go}"
---
<context>
Applies to database query logic and ORM usage. Prevents AI-generated code from causing high database load.
</context>
<rules>
1. ABSOLUTELY NO database queries or remote RPC calls inside loop iterations (For/While).
2. Collection data processing MUST use batch queries (e.g., `IN` clause) beforehand. `IN` clause parameter count MUST NOT exceed 1000; split into batches (e.g., 500 per batch) when exceeding this limit.
3. Assemble relations in memory using Map/Dict lookups. NEVER use nested loop traversal for matching.
4. Queries MUST select only required columns (specify fields). NEVER use `SELECT *` in business code. ORM queries MUST also specify return fields via `.only()`/`@Query` or equivalent.
</rules>
<anti-pattern>
❌ Query in loop (N+1): `for user in users: profile = db.query(Profile).filter(user_id=user.id)`
❌ Unbounded IN clause: `WHERE id IN (thousands of IDs)` — may exceed DB parameter limits or cause slow queries
❌ `SELECT *` in business code: `db.query(User).all()` — fetches unnecessary large fields (blob, text)
❌ Nested loop matching: `for u in users: for d in details: if d.user_id == u.id` — O(n²) complexity
</anti-pattern>
<examples>
✅ Batch query + Map assembly:
```python
user_ids = [u.id for u in users]
details = db.query(Detail).filter(Detail.user_id.in_(user_ids)).all()
detail_map = {d.user_id: d for d in details}  # Map index
for user in users:
    user.detail = detail_map.get(user.id)      # O(1) lookup
```
✅ Select specific fields: `db.query(User.id, User.name, User.email).filter(...)`
✅ Batched IN query: Split 3000 IDs into 6 batches of 500, query each batch and merge results
</examples>
