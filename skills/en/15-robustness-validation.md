---
description: "Defensive programming and input schema validation."
globs: "*.{py,java,ts,tsx}"
---
<context>
Applies to processing external data or user inputs.
</context>
<rules>
1. All external payloads and JSON inputs MUST be schema-validated (e.g., Zod, Pydantic, JSON Schema).
2. NEVER access deeply nested dictionary/object properties directly via index/keys without prior structural validation or safe-getters.
</rules>
