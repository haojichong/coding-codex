---
description: "RESTful API 接口命名与固定响应规范"
globs: "*.{py,java,go,ts}"
---
<context>
前后端接口交互的标准化定义规范。
</context>
<rules>
1. URL 路径使用 kebab-case（如 `/api/user-roles`），JSON 请求/响应字段使用 camelCase（如 `userName`），禁止 snake_case 或混合命名。
2. 所有 API 响应必须采用统一包体结构：`{ "code": 0, "message": "success", "data": {} }`。`code=0` 表示成功，非 0 表示业务错误，`message` 携带可读描述，`data` 承载业务数据。
3. 分页接口响应的 `data` 字段必须包含：`{ "total": 100, "page": 1, "size": 20, "items": [] }`，字段名固定不可自定义。
4. HTTP 状态码严格映射：200（成功）、400（参数错误/校验失败）、401（未认证）、403（无权限）、404（资源不存在）、500（服务器内部错误）。禁止所有接口统一返回 200 再通过 body 区分成功/失败。
5. 枚举类型字段推荐在响应中同时返回枚举值和可读名称（如 `"status": "ACTIVE", "statusName": "已激活"`）；也可由前端根据枚举值维护本地 i18n 映射。禁止只返回无语义的数字编码（如 `"status": 1`）。
6. 空值响应规范：空数组必须返回 `[]` 而非 `null`；可选对象字段无数据时返回 `null` 而非省略字段，确保前端无需判断字段是否存在。
7. 文件上传接口必须使用 `multipart/form-data`；文件下载响应的 `Content-Disposition` 中文件名需 UTF-8 编码（`filename*=UTF-8''...`）。
</rules>
<anti-pattern>
❌ 字段命名不一致，使用 snake_case：
```json
{ "user_name": "tom", "created_at": "2024-01-01" }
```
❌ 响应结构不统一，缺少包体：
```json
{ "users": [...] }
```
❌ 所有接口返回 200，错误靠 body 区分：
```json
HTTP 200
{ "success": false, "error": "not found" }
```
❌ 枚举字段只返回无语义数字编码，前端无法直接展示：
```json
{ "status": 1 }
```
❌ 空列表返回 null，前端需额外判空：
```json
{ "code": 0, "data": { "items": null } }
```
</anti-pattern>
<examples>
✅ 标准成功响应：
```json
{
  "code": 0,
  "message": "success",
  "data": { "userId": 1, "userName": "tom" }
}
```
✅ 标准分页响应：
```json
{
  "code": 0,
  "message": "success",
  "data": { "total": 58, "page": 1, "size": 20, "items": [{ "userId": 1 }] }
}
```
✅ 标准错误响应（HTTP 400）：
```json
{
  "code": 40001,
  "message": "邮箱格式不正确",
  "data": null
}
```
✅ 枚举字段推荐返回值和可读名称（或由前端维护 i18n 映射）：
```json
{ "status": "ACTIVE", "statusName": "已激活" }
```
</examples>
