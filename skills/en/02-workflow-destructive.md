---
description: "Warning triggers for destructive or high-risk operations."
globs: "*"
---
<context>
Applies to terminal commands or code actions involving deletion, truncation, or core service restarts.
</context>
<rules>
1. NEVER execute commands to delete files (`rm`), drop database tables, or restart core servers without explicit permission.
2. You must present a clear WARNING and ask for my secondary confirmation ("Please confirm...") before proceeding.
</rules>
