---
description: "Restrictions on modifying large files to prevent context loss."
globs: "*"
---
<context>
Applies before modifying any file exceeding 500 lines.
</context>
<rules>
1. List the file's structure (classes, main functions) before attempting modifications.
2. NEVER rewrite or replace a file over 500 lines entirely without understanding the full context.
</rules>
