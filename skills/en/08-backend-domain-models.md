---
description: "Rules for DTO, DO, and VO separation."
globs: "*.{py,java,go}"
---
<context>
Rules for object mapping and preventing DB entity leakage.
</context>
<rules>
1. Data Objects (DO), Data Transfer Objects (DTO), and View Objects (VO) MUST be separated.
2. NEVER return database entities (DO) directly to the frontend.
3. Use Mapper utilities (e.g., MapStruct in Java, Pydantic/Marshmallow in Python) for DTO<->DO conversions. Avoid manual getter/setter assignments.
</rules>
