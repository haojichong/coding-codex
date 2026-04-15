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
- **兼容主流 AI 编程工具**——Cursor、Claude Code、Windsurf、Trae、Qoder、Cline/Continue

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
git clone https://github.com/valse-app/coding-codex.git

# 2. 选择语言版本（中文 zh-CN / 英文 en）
ls coding-codex/skills/zh-CN/

# 3. 复制所需规则到你的项目（以 Cursor 为例）
cp coding-codex/skills/zh-CN/*.md 你的项目/.cursor/rules/
cd 你的项目/.cursor/rules/
for f in *.md; do mv "$f" "${f%.md}.mdc"; done
```

## 导入与使用指南

### Cursor

1. **自动触发规则（推荐）：** 将 `skills/zh-CN/`（或 `en/`）中需要的 `.md` 文件复制到项目的 `.cursor/rules/` 目录，并改后缀为 `.mdc`：
   ```bash
   cp skills/zh-CN/11-api-standards.md 你的项目/.cursor/rules/11-api-standards.mdc
   ```
   Cursor 会根据 `globs` 字段自动匹配触发规则。

2. **全局规则：** 对于需要始终生效的规则（如 `globs: "*"` 的工作流规则），可合并到项目的 `.cursorrules` 文件中：
   ```bash
   cat skills/zh-CN/01-workflow-progressive.md >> 你的项目/.cursorrules
   ```

### Claude Code

1. **通过 CLAUDE.md：** 在项目的 `CLAUDE.md` 文件中添加：
   ```markdown
   ## 开发规则
   在开始编码之前，请阅读并严格遵守 `skills/zh-CN/` 目录下定义的开发规则。
   - 工作流规则：`01-workflow-progressive.md`、`02-workflow-destructive.md`、`03-workflow-large-files.md`
   - 根据编辑的文件类型应用对应的领域规则。
   ```

2. **通过初始提示词：** 在对话开始时发送：
   ```
   在开始编码之前，请先阅读并严格遵守 skills/zh-CN/ 目录下定义的对应开发规则。根据你正在处理的文件类型选择适用的规则。
   ```

### Windsurf

将所需技能文件的内容追加到项目的 `.windsurfrules` 文件中：
```bash
for f in skills/zh-CN/*.md; do echo "---"; cat "$f"; echo -e "\n"; done >> 你的项目/.windsurfrules
```

### Trae（字节跳动）

1. 将技能文件复制到项目的 `.trae/rules/` 目录中：
   ```bash
   cp skills/zh-CN/*.md 你的项目/.trae/rules/
   ```
2. 或在 Trae 的项目设置中添加为自定义指令。

### Qoder

1. **通过 `.qoder/rules/` 目录（推荐）：** 将所需技能文件复制到项目的 `.qoder/rules/` 目录中：
   ```bash
   cp skills/zh-CN/*.md 你的项目/.qoder/rules/
   ```
2. **通过 Qoder 设置界面：** 打开设置（Windows `Ctrl+Shift+,` / macOS `Cmd+Shift+,`）→ Rules → Add。创建规则时按以下方式选择类型：
   - 工作流类技能（`globs: "*"`）→ 选择 **Always Apply**（始终生效）
   - 领域特定技能（如 `globs: "*.{py,java,go}"`）→ 选择 **Specific Files**，并将 `globs` 值粘贴为文件路径通配符
   - 按需触发的规则 → 选择 **Model Decision**，将技能描述作为场景说明
3. **通过 AGENTS.md：** Qoder 兼容 `AGENTS.md` 格式。将技能内容合并到项目的 `AGENTS.md` 文件中，Qoder 会自动识别并应用。

### Cline / Continue

- **Cline：** 将规则内容添加到项目的 `.clinerules` 文件，或在设置中配置 `cline_rules`。
- **Continue：** 将规则添加到 `.continue/rules/` 目录，或在 `config.json` 的 `customCommands` 中配置。

### 通用方式（适用于任何 AI 工具）

1. 将 `skills/` 目录包含在工作区中。
2. 在首次对话时指示 AI：
   ```
   请阅读 skills/zh-CN/ 目录下的所有文件，并在整个会话期间严格遵守其中定义的规则。
   ```

## 验证规则是否生效

导入规则后，建议通过以下方式确认 AI 已正确加载规则：

### Cursor

打开一个匹配 `globs` 的文件（如 `.java` 文件），在 Chat 中询问：
> "当前有哪些开发规则生效？"

确认 AI 能列出对应的规则名称和约束内容。

### Claude Code

在对话中输入：
> "请列出你当前遵守的开发规则"

确认 AI 能识别 `CLAUDE.md` 中引用的规则。

### Windsurf

新建一个会话，询问：
> "列出 .windsurfrules 中定义的所有规则"

### Trae

打开项目后，在 Chat 中询问：
> "你当前加载了哪些 rules？"

### Qoder

打开设置（Windows `Ctrl+Shift+,` / macOS `Cmd+Shift+,`）→ Rules，确认规则列表中显示已导入的技能；或在对话中询问：
> "请列出当前生效的开发规则"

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

[MIT](LICENSE)

---

*由 AI 驱动，为 AI 立规。*
