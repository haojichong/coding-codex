---
description: "渐进式开发与方案先行的工作流规范"
globs: "*"
---
<context>
针对所有开发任务，强制执行"方案先行"的渐进式开发策略。
复杂任务定义：涉及 3 个以上文件修改，或存在跨模块/跨服务调用。
</context>

<rules>
1. 编写代码前，必须先输出开发方案，包含：
   - 改动文件清单（列出每个待修改/新增的文件路径）
   - 核心实现思路（关键逻辑和技术方案）
   - 影响范围分析（哪些现有功能可能受影响）
2. 简单任务（≤3 个文件且无跨模块调用）可直接编码，但完成后必须总结所有改动点。
3. 复杂任务必须先定义 API 接口文档和类型（TypeScript Types / Python Types / JSON Schema），经确认后再填充逻辑实现。
4. 开发完成后，必须执行自动化测试并输出测试报告，报告需包含：通过用例数、失败用例数、测试覆盖范围说明。
</rules>

<anti-pattern>
❌ 复杂任务（涉及多文件、多模块）未输出方案直接编码
❌ 开发方案仅写"修改相关文件"，未列出具体文件清单和影响范围
❌ 测试报告仅输出"测试通过"，未包含用例统计
</anti-pattern>

<examples>
✅ 开发方案示例：
```
## 方案
- 改动文件：src/api/user.ts, src/services/auth.ts, src/models/user.ts, tests/auth.test.ts
- 实现思路：在 auth 服务中新增 token 刷新逻辑，user API 增加 refresh 端点
- 影响范围：现有登录流程、token 校验中间件
```

✅ 测试报告示例：
```
测试结果：12 passed, 1 failed | 覆盖范围：user API 全部端点 + auth 服务核心方法
```
</examples>
