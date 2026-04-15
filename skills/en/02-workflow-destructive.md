---
description: "Warning triggers for destructive or high-risk operations"
globs: "*"
---
<context>
Applies to terminal commands or code actions involving deletion, truncation, restarts, or permission changes.
</context>

<rules>
1. NEVER execute the following high-risk operations without explicit authorization:
   - File deletion: `rm`, `rm -rf`, `del`, `Remove-Item`
   - Database destruction: `DROP`, `TRUNCATE`, `DELETE` without `WHERE` clause
   - Service restart: `systemctl restart`, `docker restart`, `kill`
   - Permission changes: `chmod`, `chown`, `icacls`
   - Cache flush: `FLUSHALL`, `FLUSHDB`
   - Git force operations: `git push --force`, `git reset --hard`
2. Before executing any high-risk operation, output a【⚠️ WARNING】and wait for secondary confirmation. The confirmation must include:
   - The exact command to be executed
   - Impact scope (which data/files/services will be affected)
   - Recoverability (recoverable / non-recoverable)
</rules>

<anti-pattern>
❌ Executing `rm -rf /path` without confirmation
❌ Running `DROP TABLE` without stating impact scope and recoverability
❌ Executing `git push --force` without warning about overwriting others' commits
</anti-pattern>

<examples>
✅ Correct confirmation flow:
```
⚠️ WARNING: About to execute a high-risk operation
- Command: rm -rf ./dist
- Impact: Deletes all build artifacts in the dist directory
- Recoverability: Recoverable by rebuilding
Please confirm execution? (yes/no)
```
</examples>
