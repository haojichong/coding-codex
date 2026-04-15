---
description: "前后端国际化（i18n）动态配置规范"
globs: "*.{ts,vue,jsx,py,java,json}"
---
<context>
构建多语言支持系统的强制标准。
</context>
<rules>
1. i18n key 必须采用 `模块.功能.标识` 三段式命名（如 `user.login.title`、`order.create.success`），禁止使用中文文案（如 `"请输入密码"`）或无语义编号（如 `msg001`）作为标识符。
2. 翻译文件必须按模块拆分组织（如 `locales/zh-CN/user.json`、`locales/en/order.json`），禁止将所有翻译堆在单一巨型文件中。单个翻译文件不超过 200 个 key。
3. 后端响应的固定提示消息（如操作成功/失败）必须返回 i18n message code + 默认文本（如 `{ "messageKey": "user.create.success", "message": "创建成功" }`）；业务数据中的枚举/状态标签可由前端根据枚举值维护本地 i18n 映射，无需后端逐条返回翻译。
4. 数据库动态多语言字段使用 JSON 结构 `{"zh-CN": "值", "en": "value"}` 或独立翻译表，新增语种只需添加 key，禁止修改表结构。
5. 前端所有用户可见文案（标签、占位符、提示、下拉选项）严禁硬编码，必须通过 `t('key')` 或 `$t('key')` 引用。
6. i18n key 必须遵循统一命名模式：页面标题 `{module}.title`、按钮 `{module}.{action}`、表单字段 `{module}.{fieldName}`、占位符 `{module}.{field}Placeholder`、状态枚举 `{module}.status.{value}`、成功消息 `{module}.{action}Success`、失败消息 `{module}.{action}Failed`、确认提示 `{module}.{action}Confirm`。
7. 跨模块通用文案（search/reset/confirm/cancel/save/delete/edit/create/loading/noData 等）必须统一放在 `common` 模块中复用，禁止各模块重复定义。
</rules>
<anti-pattern>
❌ 硬编码中文文案：
```tsx
<button>提交订单</button>
<input placeholder="请输入用户名" />
```
❌ 无语义 key 命名：
```json
{ "msg001": "登录成功", "msg002": "登录失败" }
```
❌ 所有翻译堆在单一文件：
```
locales/zh-CN.json  // 5000+ 行，包含所有模块翻译
```
</anti-pattern>
<examples>
✅ 三段式 key 命名与模块化文件：
```
locales/
  zh-CN/
    user.json    → { "user.login.title": "用户登录", "user.login.submit": "登录" }
    order.json   → { "order.create.success": "订单创建成功" }
  en/
    user.json    → { "user.login.title": "User Login", "user.login.submit": "Sign In" }
```
✅ 前端通过 i18n 函数引用：
```tsx
<button>{t('order.submit.confirm')}</button>
<input placeholder={t('user.login.usernamePlaceholder')} />
```
✅ 统一命名模式示例：
```json
{ "user.title": "用户管理", "user.save": "保存", "user.emailPlaceholder": "请输入邮箱", "user.status.active": "已激活", "user.createSuccess": "创建成功", "user.deleteConfirm": "确定删除？" }
```
✅ common 模块复用通用文案：
```json
{ "common.search": "搜索", "common.reset": "重置", "common.confirm": "确认", "common.cancel": "取消", "common.noData": "暂无数据" }
```
✅ 数据库多语言 JSON 字段：
```json
{ "name": { "zh-CN": "管理员", "en": "Administrator" } }
```
</examples>
