# Coding Codex — AI 编程法典

**Coding Codex** 是面向 AI 辅助编程（VibeCoding）的规则型技能库。通过 20 个标准化、AI 可解析的开发规则，约束 AI 生成高质量代码——**提高效率、加快速度、提升质量、节省 Token、避免反复重构。**

[🇺🇸 Switch to English](README.md)

## 为什么需要 Coding Codex

### 问题

在 AI 辅助编程中，没有规范约束的 AI 极易生成：

- **风格割裂**的代码——同一项目中出现多种命名风格、架构模式混用
- **性能低下**的代码——N+1 查询、内存泄漏、无限滚动卡死
- **安全隐患**的代码——越权访问、敏感信息泄露、SQL 注入
- 最终导致**无休止的重构**，浪费大量时间和 Token

### 解决方案

Coding Codex 将企业级开发规范抽象为 **20 个细粒度、可组合的技能（Skills）**，覆盖从工作流到 DevOps 的全开发链路，从源头约束 AI 行为。

### 适用场景

- **从 0 搭建新项目**——AI 从第一行代码就遵循规范
- **中途接手修改项目**——规则防止 AI 破坏已有架构
- **快速原型开发**——在追求速度的同时保持代码质量

## 核心特性

- **20 个独立可组合的技能模块**——细粒度拆分，避免大模型长上下文"遗忘"
- **具体规则 + 反模式 + 正确示例**——每个技能含 `<rules>` 强制规范、`<anti-pattern>` 反面教材和 `<examples>` 正确示例
- **标准化格式**——`YAML Frontmatter + Markdown + XML Tags`，AI 原生可解析
- **原生中英文双语支持**——`skills/zh-CN/` 与 `skills/en/` 结构完全对称
- **兼容主流 AI 编程工具**——Claude Code、Qoder、Cursor 等

## 技能规则清单

所有技能文件存放在 `skills/` 目录下，分为 `skills/zh-CN/` 和 `skills/en/` 两个语言版本。

### 工作流（01–03）

| 编号 | 技能 | 说明 |
|------|------|------|
| 01 | `workflow-progressive` | 渐进式开发与方案先行的工作流规范 |
| 02 | `workflow-destructive` | 执行破坏性或高危操作前的强制警告机制 |
| 03 | `workflow-large-files` | 修改大文件时的上下文读取与防重写限制 |

### 前端（04–06）

| 编号 | 技能 | 说明 |
|------|------|------|
| 04 | `frontend-ui-state` | 前端 UI 风格一致性与状态管理规范 |
| 05 | `frontend-performance` | 前端性能基准与虚拟滚动要求 |
| 06 | `frontend-resilience` | 前端断网、超时控制与优雅降级机制 |

### 后端（07–10）

| 编号 | 技能 | 说明 |
|------|------|------|
| 07 | `backend-layer-arch` | 后端分层架构（Controller/Service/Repo）的严格隔离限制 |
| 08 | `backend-domain-models` | DTO/DO/VO 模型分离与转换规范 |
| 09 | `backend-clean-code` | 代码整洁度、圈复杂度与函数长度限制 |
| 10 | `backend-exceptions` | 全局异常处理与防止静默失败 |

### 接口（11–12）

| 编号 | 技能 | 说明 |
|------|------|------|
| 11 | `api-standards` | RESTful API 接口命名与固定响应规范 |
| 12 | `api-third-party` | 调用第三方外部服务时的超时与重试策略 |

### 安全与健壮性（13–16）

| 编号 | 技能 | 说明 |
|------|------|------|
| 13 | `security-rbac` | RBAC 权限校验、越权防范与数据脱敏 |
| 14 | `robustness-idempotency` | 核心业务的防重与幂等性控制设计 |
| 15 | `robustness-validation` | 防御性编程与输入数据的强制校验 |
| 16 | `robustness-resources` | 防止内存溢出的资源释放闭环规范 |

### 数据库（17–18）

| 编号 | 技能 | 说明 |
|------|------|------|
| 17 | `database-schema` | 数据库表结构设计与审计字段强制要求 |
| 18 | `database-performance` | 防 N+1 查询与数据库性能优化规范 |

### 横切关注点（19–20）

| 编号 | 技能 | 说明 |
|------|------|------|
| 19 | `i18n-standards` | 前后端国际化（i18n）动态配置规范 |
| 20 | `devops-infra` | 容器化、Nginx 反代与对象存储等 DevOps 规范 |

## 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/haojichong/coding-codex.git

# 2. 查看技能规则（选择中文 zh-CN 或英文 en）
ls coding-codex/skills/zh-CN/

# 3. 将 skills 目录复制到你的项目中，配合 AI 编程工具使用
cp -r coding-codex/skills/ 你的项目/skills/
```

> 💡 复制后，根据你使用的 AI 工具参考下方「导入与使用指南」进行配置。

## 导入与使用指南

### ① Claude Code

通过 `CLAUDE.md` 和 `.claude/settings.local.json` 配置规则。

**方式一（推荐）：将 skills 目录包含在项目中，通过 CLAUDE.md 引用规则**

将 `skills/` 目录复制到项目中，然后在项目根目录的 `CLAUDE.md` 文件中添加：

```markdown
## 开发规则

在开始编码之前，请阅读并严格遵守 `skills/zh-CN/` 目录下定义的开发规则。

- 工作流规则（始终生效）：`01-workflow-progressive.md`、`02-workflow-destructive.md`、`03-workflow-large-files.md`
- 根据你正在编辑的文件类型，应用对应的领域规则（前端/后端/API/安全/数据库等）。
```

**方式二：在对话开始时通过提示词指示 AI 读取规则**

```
在开始编码之前，请先阅读并严格遵守 skills/zh-CN/ 目录下定义的对应开发规则。
根据你正在处理的文件类型选择适用的规则。
```

---

### ② Qoder

通过 `.qoder/rules/` 目录或设置界面配置规则。

**方式一（推荐）：复制到 `.qoder/rules/` 目录**

```bash
cp skills/zh-CN/*.md 你的项目/.qoder/rules/
```

Qoder 会自动识别并根据 `globs` 字段匹配触发规则。

**方式二：通过设置界面添加规则**

打开设置（Windows `Ctrl+Shift+,` / macOS `Cmd+Shift+,`）→ **Rules** → **Add**，创建规则时按以下方式选择类型：

| 技能类型 | 规则类型 | 说明 |
|---------|---------|------|
| 工作流类（`globs: "*"`） | **Always Apply** | 始终生效 |
| 领域特定类（如 `globs: "*.{py,java,go}"`） | **Specific Files** | 填入对应的 `globs` 值 |
| 按需触发类 | **Model Decision** | 将技能描述作为场景说明 |

---

### ③ Cursor

通过 `.cursor/rules/` 目录配置规则。

**方式一（推荐）：复制到 `.cursor/rules/` 目录，改后缀为 `.mdc`**

```bash
cp skills/zh-CN/*.md 你的项目/.cursor/rules/
cd 你的项目/.cursor/rules/
for f in *.md; do mv "$f" "${f%.md}.mdc"; done
```

Cursor 会根据 `globs` 字段自动匹配触发规则。

**方式二：全局规则合并到 `.cursorrules` 文件**

对于需要始终生效的规则（如 `globs: "*"` 的工作流规则），可合并到项目的 `.cursorrules` 文件中：

```bash
cat skills/zh-CN/01-workflow-progressive.md >> 你的项目/.cursorrules
```

## 验证规则是否生效

导入规则后，建议通过以下方式确认 AI 已正确加载规则：

### Claude Code

在对话中输入：
> "请列出你当前遵守的开发规则"

确认 AI 能识别 `CLAUDE.md` 中引用的规则。

### Qoder

打开设置（Windows `Ctrl+Shift+,` / macOS `Cmd+Shift+,`）→ Rules，确认规则列表中显示已导入的技能；或在对话中询问：
> "请列出当前生效的开发规则"

### Cursor

打开一个匹配 `globs` 的文件（如 `.java` 文件），在 Chat 中询问：
> "当前有哪些开发规则生效？"

确认 AI 能列出对应的规则名称和约束内容。

### 通用验证

让 AI 写一段**故意违反规则的代码**，例如：
> "在 Controller 中直接写 SQL 查询"

如果规则生效，AI 应当主动拒绝或提醒这违反了分层架构规则（技能 07）。

## 技能文件格式说明

每个技能文件遵循以下标准结构：

```yaml
---
description: "技能用途的简短描述"
globs: "*.{文件,扩展名}"
---
```

| 标签 | 用途 | 是否必须 |
|------|------|----------|
| `<context>` | 技能适用的场景说明 | 是 |
| `<rules>` | 具体的强制性规则条目 | 是 |
| `<anti-pattern>` | 反面示例：展示不应采取的做法 | 否 |
| `<examples>` | 正确示例：展示推荐的做法 | 否 |

## 自定义

- **语言选择：** 中文项目使用 `skills/zh-CN/`，英文项目使用 `skills/en/`。
- **按需选用：** 不需要全部 20 个技能——只选与你项目技术栈相关的即可。
- **灵活修改：** 每个技能都是独立的，修改单个规则不会影响其他技能。

## 许可证

[Apache 2.0](LICENSE)

---

*由 AI 驱动，为 AI 立规。*
