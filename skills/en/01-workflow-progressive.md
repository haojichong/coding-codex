---
description: "Progressive development and plan-first workflow rules"
globs: "*"
---
<context>
For all development tasks, enforce a plan-first progressive development strategy.
Complex task definition: involves more than 3 file changes, or cross-module/cross-service calls.
</context>

<rules>
1. Before writing code, output a development plan that includes:
   - Change file list (every file path to be modified/created)
   - Core implementation approach (key logic and technical decisions)
   - Impact analysis (which existing features may be affected)
2. Simple tasks (≤3 files, no cross-module calls) may be coded directly, but all changes must be summarized afterward.
3. Complex tasks must define API interface docs and types (TypeScript Types / Python Types / JSON Schema) first; wait for confirmation before implementing logic.
4. After development, run automated tests and output a test report including: number of passed/failed cases and test coverage scope.
</rules>

<anti-pattern>
❌ Coding a complex task (multi-file, multi-module) without outputting a plan first
❌ Plan only says "modify related files" without listing specific file paths and impact scope
❌ Test report only says "tests passed" without case statistics
</anti-pattern>

<examples>
✅ Development plan example:
```
## Plan
- Files: src/api/user.ts, src/services/auth.ts, src/models/user.ts, tests/auth.test.ts
- Approach: Add token refresh logic in auth service, add refresh endpoint in user API
- Impact: Existing login flow, token validation middleware
```

✅ Test report example:
```
Results: 12 passed, 1 failed | Coverage: all user API endpoints + auth service core methods
```
</examples>
