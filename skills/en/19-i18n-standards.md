---
description: "Internationalization (i18n) standards for frontend and backend."
globs: "*.{ts,vue,jsx,py,java,json}"
---
<context>
Rules for maintaining multi-language support.
</context>
<rules>
1. i18n keys MUST follow a three-segment naming pattern: `module.feature.identifier` (e.g., `user.login.title`, `order.create.success`). Using raw text (e.g., `"Enter password"`) or meaningless codes (e.g., `msg001`) as identifiers is forbidden.
2. Translation files MUST be organized by module (e.g., `locales/zh-CN/user.json`, `locales/en/order.json`). Dumping all translations into a single monolithic file is forbidden. Each translation file MUST NOT exceed 200 keys.
3. Backend response messages for fixed prompts (e.g., operation success/failure) MUST return an i18n message code + default text (e.g., `{ "messageKey": "user.create.success", "message": "Created successfully" }`). Enum/status labels in business data may be mapped on the frontend via local i18n mapping based on enum values, without requiring backend to return translations for each entry.
4. Database multilingual fields MUST use a JSON structure `{"zh-CN": "值", "en": "value"}` or a separate translation table. Adding a new language MUST only require adding a key, never altering the table schema.
5. All user-visible text in the frontend (labels, placeholders, tooltips, dropdown options) MUST NOT be hardcoded. Always reference via `t('key')` or `$t('key')`.
6. i18n keys MUST follow unified naming patterns: page title `{module}.title`, button `{module}.{action}`, form field `{module}.{fieldName}`, placeholder `{module}.{field}Placeholder`, status enum `{module}.status.{value}`, success message `{module}.{action}Success`, failure message `{module}.{action}Failed`, confirmation prompt `{module}.{action}Confirm`.
7. Cross-module common text (search/reset/confirm/cancel/save/delete/edit/create/loading/noData, etc.) MUST be placed in a `common` module for reuse. Duplicating these translations across modules is forbidden.
</rules>
<anti-pattern>
❌ Hardcoded display text:
```tsx
<button>Submit Order</button>
<input placeholder="Enter username" />
```
❌ Meaningless key naming:
```json
{ "msg001": "Login successful", "msg002": "Login failed" }
```
❌ All translations in a single file:
```
locales/en.json  // 5000+ lines, all modules combined
```
</anti-pattern>
<examples>
✅ Three-segment key naming with modular files:
```
locales/
  zh-CN/
    user.json    → { "user.login.title": "用户登录", "user.login.submit": "登录" }
    order.json   → { "order.create.success": "订单创建成功" }
  en/
    user.json    → { "user.login.title": "User Login", "user.login.submit": "Sign In" }
```
✅ Frontend references via i18n function:
```tsx
<button>{t('order.submit.confirm')}</button>
<input placeholder={t('user.login.usernamePlaceholder')} />
```
✅ Unified naming pattern example:
```json
{ "user.title": "User Management", "user.save": "Save", "user.emailPlaceholder": "Enter email", "user.status.active": "Active", "user.createSuccess": "Created successfully", "user.deleteConfirm": "Confirm deletion?" }
```
✅ Reuse common text via common module:
```json
{ "common.search": "Search", "common.reset": "Reset", "common.confirm": "Confirm", "common.cancel": "Cancel", "common.noData": "No data" }
```
✅ Database multilingual JSON field:
```json
{ "name": { "zh-CN": "管理员", "en": "Administrator" } }
```
</examples>
