---
description: "Global exception handling and preventing silent failures."
globs: "*.{py,java,go}"
---
<context>
Applies to error handling in backend services.
</context>
<rules>
1. Establish a GlobalExceptionHandler.
2. NEVER catch an exception in the Service layer, print a log, and silently suppress it.
3. All business errors must be encapsulated into custom Exceptions carrying standardized Error Codes.
</rules>
<anti-pattern>
❌ `except Exception as e: print(e) # execution continues normally`
</anti-pattern>
