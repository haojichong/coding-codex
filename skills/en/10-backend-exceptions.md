---
description: "Global exception handling and preventing silent failures."
globs: "*.{py,java,go}"
---
<context>
Applies to error handling in backend services.
</context>
<rules>
1. **Global Handler**: Establish a GlobalExceptionHandler to intercept all uncaught exceptions and return standardized error responses.
2. **No Silent Failures**: NEVER catch an exception in the Service layer, log it, and silently suppress it. Exceptions MUST propagate upward or be re-thrown as custom exceptions.
3. **Error Code Format**: Use `MODULE_PREFIX_NUMBER` format (e.g., `USER_1001`, `ORDER_2001`). Pure numeric error codes without semantic meaning (e.g., `10001`) are forbidden.
4. **Exception Hierarchy**: Custom exceptions MUST be split into `BusinessException` (expected, returns HTTP 400) and `SystemException` (unexpected, returns HTTP 500). The global handler returns different status codes based on type.
</rules>
<anti-pattern>
❌ Silently swallowing exceptions:
```python
# Forbidden: catch, print, and continue as normal
try:
    process_order(order)
except Exception as e:
    print("error:", e)
```
❌ Pure numeric error codes:
```java
// Forbidden: no way to tell which module the error belongs to
throw new BizException(10001, "Operation failed");
```
</anti-pattern>
<examples>
✅ Exception class definition:
```java
public class BusinessException extends RuntimeException {
    private final String code; // e.g. "USER_1001"
    private final String message;
}
public class SystemException extends RuntimeException {
    private final String code; // e.g. "SYS_5001"
}
```
✅ Error code constants:
```java
public class UserErrorCode {
    public static final String NOT_FOUND = "USER_1001";
    public static final String DUPLICATE  = "USER_1002";
}
```
</examples>
