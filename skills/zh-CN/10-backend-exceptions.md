---
description: "全局异常处理与防止静默失败"
globs: "*.{py,java,go}"
---
<context>
适用于后端服务的异常处理与透传机制。
</context>
<rules>
1. **全局处理器**：后端必须建立全局异常处理器（GlobalExceptionHandler），统一拦截所有未捕获异常并返回标准错误响应。
2. **禁止静默失败**：严禁在 Service 层捕获异常后只打印日志而不抛出，异常必须向上传播或转换为自定义异常重新抛出。
3. **错误码格式**：采用 `模块前缀_序号` 格式（如 `USER_1001`、`ORDER_2001`），禁止使用无语义的纯数字错误码（如 `10001`）。
4. **异常分层**：自定义异常必须分为 `BusinessException`（业务异常，可预期，返回 HTTP 400）和 `SystemException`（系统异常，不可预期，返回 HTTP 500）。全局处理器根据类型返回不同状态码。
</rules>
<anti-pattern>
❌ 静默吞掉异常：
```python
# 禁止：捕获后仅打印，代码继续正常执行
try:
    process_order(order)
except Exception as e:
    print("error:", e)
```
❌ 纯数字错误码：
```java
// 禁止：无法判断错误归属模块
throw new BizException(10001, "操作失败");
```
</anti-pattern>
<examples>
✅ 异常类定义：
```java
public class BusinessException extends RuntimeException {
    private final String code; // e.g. "USER_1001"
    private final String message;
}
public class SystemException extends RuntimeException {
    private final String code; // e.g. "SYS_5001"
}
```
✅ 错误码常量：
```java
public class UserErrorCode {
    public static final String NOT_FOUND = "USER_1001";
    public static final String DUPLICATE  = "USER_1002";
}
```
</examples>
