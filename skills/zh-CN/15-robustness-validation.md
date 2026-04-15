---
description: "防御性编程与输入数据的强制校验"
globs: "*.{py,java,ts,tsx}"
---
<context>
处理外部输入数据防崩溃的规范。
</context>
<rules>
1. 对外部接口返回的数据、用户输入的 JSON，必须先进行 Schema 校验（如前端的 Zod，后端的 Pydantic/JSON Schema）。
2. 严禁在未做空值判断或结构校验的情况下，直接通过索引（Index）访问深层嵌套的字典/对象属性。
</rules>
