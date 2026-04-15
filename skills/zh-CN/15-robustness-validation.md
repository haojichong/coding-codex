---
description: "防御性编程与输入数据的强制校验"
globs: "*.{py,java,ts,tsx}"
---
<context>
处理外部输入数据防崩溃的规范。适用于所有接收用户输入、外部 API 返回数据、配置文件解析的场景。
</context>
<rules>
1. 对外部接口返回的数据、用户输入的 JSON，必须先进行 Schema 校验（如前端的 Zod，后端的 Pydantic/JSON Schema），校验失败必须返回明确的错误信息。
2. 严禁在未做空值判断或结构校验的情况下，直接通过索引（Index）访问深层嵌套的字典/对象属性。
3. **分层校验**：Controller 层校验请求参数格式和必填项（如类型、长度、必填）；Service 层校验业务规则（如金额 >0、状态流转合法性、数据存在性）；外部 API 返回数据必须做容错解析，字段缺失时使用安全默认值或抛出明确异常。
4. **安全访问嵌套属性**：前端使用可选链（`data?.user?.name`）；后端使用安全工具方法或中间变量逐层取值，禁止一行链式直取深层属性。
</rules>
<anti-pattern>
❌ 直接访问深层属性：`data["user"]["address"]["city"]` — 任一层为 null 即崩溃
❌ 无校验直接使用外部数据：`price = response["data"]["price"] * quantity`
❌ Controller 和 Service 校验职责混淆：在 Controller 中判断业务状态合法性
</anti-pattern>
<examples>
✅ 前端安全访问：`const city = data?.user?.address?.city ?? 'N/A'`
✅ 后端逐层取值：
```python
user = data.get("user", {})
address = user.get("address", {})
city = address.get("city", "unknown")
```
✅ 分层校验：Controller 用 `@Valid` 校验格式 → Service 校验 `amount > 0 && status in VALID_STATES`
</examples>
