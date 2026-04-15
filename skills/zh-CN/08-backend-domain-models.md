---
description: "DTO/DO/VO 模型分离与转换规范"
globs: "*.{py,java,go}"
---
<context>
防止数据库实体直接暴露给前端的对象转换规范。
</context>
<rules>
1. DO（数据对象）、DTO（传输对象）、VO（视图对象）必须严格分离。
2. 绝对禁止将数据库实体（DO）直接序列化后返回给前端。
3. DTO 与 DO 之间的转换必须使用 Mapper 工具（如 Java 的 MapStruct，Python 的 Pydantic）。禁止使用易遗漏字段的手动 set/get 赋值。
</rules>
