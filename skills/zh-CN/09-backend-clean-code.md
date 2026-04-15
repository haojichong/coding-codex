---
description: "代码整洁度、圈复杂度与函数长度限制"
globs: "*.{py,java,go,ts}"
---
<context>
保证代码可读性和可维护性的强制指标。
</context>
<rules>
1. **函数长度**：业务逻辑函数长度不得超过 50 行；纯算法或数据转换函数可放宽至 100 行。超过则必须拆分。
2. **圈复杂度**：函数圈复杂度（Cyclomatic Complexity）不得超过 10。
3. **注释规范**：所有公共方法（public/exported）必须有注释，说明方法用途、参数含义和返回值。注释语言统一使用中文或英文（项目内保持一致，推荐中文）。复杂业务逻辑块前必须加注释说明意图。
4. **枚举约束**：所有状态字段、类型字段必须使用枚举类（Enum）定义，禁止使用魔法数字（如 `status = 1`）或魔法字符串（如 `type = "normal"`）。
5. **日期时间**：统一使用 ISO 8601 格式（`yyyy-MM-dd'T'HH:mm:ss`），数据库存储 UTC 时间，展示层根据用户时区转换显示。
</rules>
<anti-pattern>
❌ 魔法数字：
```java
// 禁止：无法理解 1 代表什么状态
if (order.getStatus() == 1) { ... }
```
❌ 无注释公共方法：
```java
// 禁止：公共方法缺少注释
public List<User> findByDept(Long deptId) { ... }
```
</anti-pattern>
<examples>
✅ 枚举定义：
```java
public enum OrderStatus {
    PENDING(0, "待支付"),
    PAID(1, "已支付"),
    CANCELLED(2, "已取消");
}
```
✅ 公共方法注释：
```java
/**
 * 根据部门 ID 查询该部门下所有用户
 * @param deptId 部门主键 ID
 * @return 用户列表，无结果返回空集合
 */
public List<User> findByDept(Long deptId) { ... }
```
</examples>
