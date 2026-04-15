---
description: "代码整洁度、圈复杂度与函数长度限制"
globs: "*.{py,java,go,ts}"
---
<context>
保证代码可读性和可维护性的强制指标。
</context>
<rules>
1. 单个函数长度绝对不得超过 50 行，一旦超过必须进行逻辑拆分。
2. 函数的圈复杂度（Cyclomatic Complexity）绝对不得超过 10。
3. 复杂业务逻辑必须提供清晰的中文注释。
4. 强制使用枚举值（Enum）约束状态字段，并统一日期时间处理规范。
</rules>
