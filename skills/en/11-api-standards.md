---
description: "API design and response format standards."
globs: "*.{py,java,go,ts}"
---
<context>
Applies when designing new RESTful APIs.
</context>
<rules>
1. URL paths MUST use kebab-case (e.g., `/api/user-roles`). JSON request/response fields MUST use camelCase (e.g., `userName`). snake_case or mixed naming is forbidden.
2. All API responses MUST use a unified envelope: `{ "code": 0, "message": "success", "data": {} }`. `code=0` means success, non-zero means business error. `message` carries a human-readable description. `data` carries the payload.
3. Paginated endpoints MUST return in `data`: `{ "total": 100, "page": 1, "size": 20, "items": [] }`. Field names are fixed and non-negotiable.
4. HTTP status codes MUST be mapped strictly: 200 (success), 400 (validation/parameter error), 401 (unauthenticated), 403 (unauthorized), 404 (not found), 500 (internal server error). Returning HTTP 200 for all responses and distinguishing success/failure via body is forbidden.
5. Enum fields in responses SHOULD return both the enum value and a human-readable name (e.g., `"status": "ACTIVE", "statusName": "Activated"`); alternatively, the frontend may maintain its own i18n mapping based on enum values. Returning only meaningless numeric codes (e.g., `"status": 1`) is forbidden.
6. Null-value response rules: empty arrays MUST return `[]` instead of `null`; optional object fields with no data MUST return `null` instead of omitting the field, so frontend never needs to check field existence.
7. File upload endpoints MUST use `multipart/form-data`. File download responses MUST UTF-8 encode the filename in `Content-Disposition` (`filename*=UTF-8''...`).
</rules>
<anti-pattern>
❌ Inconsistent field naming with snake_case:
```json
{ "user_name": "tom", "created_at": "2024-01-01" }
```
❌ Missing response envelope:
```json
{ "users": [...] }
```
❌ Always returning HTTP 200, relying on body for errors:
```json
HTTP 200
{ "success": false, "error": "not found" }
```
❌ Enum field returns only a meaningless numeric code, unusable for display:
```json
{ "status": 1 }
```
❌ Empty list returns null, forcing frontend null-checks:
```json
{ "code": 0, "data": { "items": null } }
```
</anti-pattern>
<examples>
✅ Standard success response:
```json
{
  "code": 0,
  "message": "success",
  "data": { "userId": 1, "userName": "tom" }
}
```
✅ Standard paginated response:
```json
{
  "code": 0,
  "message": "success",
  "data": { "total": 58, "page": 1, "size": 20, "items": [{ "userId": 1 }] }
}
```
✅ Standard error response (HTTP 400):
```json
{
  "code": 40001,
  "message": "Invalid email format",
  "data": null
}
```
✅ Enum field recommended to return both value and readable name (or frontend maintains i18n mapping):
```json
{ "status": "ACTIVE", "statusName": "Activated" }
```
</examples>
