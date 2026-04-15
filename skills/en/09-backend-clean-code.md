---
description: "Cyclomatic complexity and code cleanliness limits."
globs: "*.{py,java,go,ts}"
---
<context>
Applies to function design in backend and complex frontend logic.
</context>
<rules>
1. **Function Length**: Business logic functions MUST NOT exceed 50 lines; pure algorithm or data transformation functions may extend to 100 lines. Extract into sub-functions if exceeded.
2. **Cyclomatic Complexity**: Function cyclomatic complexity MUST NOT exceed 10.
3. **Comments**: All public/exported methods MUST have comments explaining purpose, parameter meanings, and return value. Comment language should be consistent within the project (Chinese or English). Complex business logic blocks MUST be preceded by intent-explaining comments.
4. **Enum Constraints**: All status and type fields MUST use Enum classes. Magic numbers (e.g., `status = 1`) and magic strings (e.g., `type = "normal"`) are forbidden.
5. **Date/Time**: Use ISO 8601 format (`yyyy-MM-dd'T'HH:mm:ss`) uniformly. Store UTC in database; convert to user timezone in presentation layer.
</rules>
<anti-pattern>
❌ Magic numbers:
```java
// Forbidden: unclear what status 1 means
if (order.getStatus() == 1) { ... }
```
❌ Undocumented public method:
```java
// Forbidden: public method missing comments
public List<User> findByDept(Long deptId) { ... }
```
</anti-pattern>
<examples>
✅ Enum definition:
```java
public enum OrderStatus {
    PENDING(0, "Pending"),
    PAID(1, "Paid"),
    CANCELLED(2, "Cancelled");
}
```
✅ Public method comment:
```java
/**
 * Find all users under the specified department.
 * @param deptId department primary key ID
 * @return list of users, empty list if none found
 */
public List<User> findByDept(Long deptId) { ... }
```
</examples>
