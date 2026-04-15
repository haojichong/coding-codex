---
description: "RESTful API 接口命名与固定响应规范"
globs: "*.{py,java,go,ts}"
---
<context>
前后端接口交互的标准化定义规范。
</context>
<rules>
1. 接口 JSON 字段强制使用驼峰命名法（camelCase）。
2. 所有 API 接口必须采用固定的响应包体结构（如 `{code, message, data}`）。
3. 分页接口必须拥有固定的响应字段（如 `{total, page, size, items}`）。
</rules>
