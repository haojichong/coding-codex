# Coding Codex — The AI Programming Rulebook

**Coding Codex** is a rule-based skill library for AI-assisted programming (VibeCoding). Through 20 standardized, AI-parsable development rules, it constrains AI to generate high-quality code — **boosting efficiency, accelerating delivery, improving quality, saving tokens, and preventing endless refactoring.**

[🇨🇳 切换至中文版](README_zh-CN.md)

## Why Coding Codex

### The Problem

In AI-assisted programming, unconstrained AI tends to generate:

- **Inconsistent** code — mixed naming conventions and architecture patterns within the same project
- **Low-performance** code — N+1 queries, memory leaks, infinite scroll freezes
- **Insecure** code — unauthorized access, sensitive data exposure, SQL injection
- Ultimately leading to **endless refactoring**, wasting significant time and tokens

### The Solution

Coding Codex abstracts enterprise-grade development standards into **20 granular, composable Skills**, covering the full development lifecycle from workflow to DevOps, constraining AI behavior at the source.

### Use Cases

- **Building new projects from scratch** — AI follows best practices from the very first line of code
- **Modifying existing projects** — Rules prevent AI from breaking established architecture
- **Rapid prototyping** — Maintain code quality while pursuing speed

## Core Features

- **20 independent, composable skill modules** — Fine-grained decomposition prevents LLM "forgetting" in long contexts
- **Concrete rules + anti-patterns + correct examples** — Each skill contains `<rules>` (mandatory constraints), `<anti-pattern>` (what NOT to do), and `<examples>` (recommended practices)
- **Standardized format** — `YAML Frontmatter + Markdown + XML Tags`, natively parsable by AI
- **Native bilingual support** — `skills/en/` and `skills/zh-CN/` are fully symmetric
- **Compatible with mainstream AI coding tools** — Cursor, Claude Code, Windsurf, Trae, Qoder, Cline/Continue

## Skill Rules List

All skills are located in the `skills/` directory with two language versions: `skills/en/` and `skills/zh-CN/`.

### Workflow (01–03)

| # | Skill | Description |
|---|-------|-------------|
| 01 | `workflow-progressive` | Progressive development and plan-first workflow rules |
| 02 | `workflow-destructive` | Warning triggers for destructive or high-risk operations |
| 03 | `workflow-large-files` | Restrictions on modifying large files to prevent context loss |

### Frontend (04–06)

| # | Skill | Description |
|---|-------|-------------|
| 04 | `frontend-ui-state` | Frontend UI consistency, styling, and state management rules |
| 05 | `frontend-performance` | Frontend performance baselines and limits |
| 06 | `frontend-resilience` | Frontend network resilience and graceful degradation |

### Backend (07–10)

| # | Skill | Description |
|---|-------|-------------|
| 07 | `backend-layer-arch` | Strict separation of concerns for backend layers (Controller/Service/Repo) |
| 08 | `backend-domain-models` | Rules for DTO, DO, and VO separation |
| 09 | `backend-clean-code` | Cyclomatic complexity and code cleanliness limits |
| 10 | `backend-exceptions` | Global exception handling and preventing silent failures |

### API (11–12)

| # | Skill | Description |
|---|-------|-------------|
| 11 | `api-standards` | API design and response format standards |
| 12 | `api-third-party` | Rules for integrating external third-party HTTP services |

### Security & Robustness (13–16)

| # | Skill | Description |
|---|-------|-------------|
| 13 | `security-rbac` | RBAC, authorization, and data sanitization rules |
| 14 | `robustness-idempotency` | Idempotency design for state-mutating operations |
| 15 | `robustness-validation` | Defensive programming and input schema validation |
| 16 | `robustness-resources` | Resource cleanup and preventing memory leaks |

### Database (17–18)

| # | Skill | Description |
|---|-------|-------------|
| 17 | `database-schema` | Database table design and audit field constraints |
| 18 | `database-performance` | Auditing queries to prevent N+1 performance issues |

### Cross-cutting (19–20)

| # | Skill | Description |
|---|-------|-------------|
| 19 | `i18n-standards` | Internationalization (i18n) standards for frontend and backend |
| 20 | `devops-infra` | DevOps, Containerization, Nginx, and Object Storage rules |

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/valse-app/coding-codex.git

# 2. Choose your language version (en / zh-CN)
ls coding-codex/skills/en/

# 3. Copy desired rules to your project (example: Cursor)
cp coding-codex/skills/en/*.md your-project/.cursor/rules/
cd your-project/.cursor/rules/
for f in *.md; do mv "$f" "${f%.md}.mdc"; done
```

## Import & Usage Guide

### Cursor

1. **Auto-triggered rules (recommended):** Copy desired `.md` files from `skills/en/` into your project's `.cursor/rules/` directory and rename to `.mdc`:
   ```bash
   cp skills/en/11-api-standards.md your-project/.cursor/rules/11-api-standards.mdc
   ```
   Cursor will automatically activate rules based on the `globs` field when matching files are edited.

2. **Global rules:** For rules that should always be active (like workflow rules with `globs: "*"`), merge them into your project's `.cursorrules` file:
   ```bash
   cat skills/en/01-workflow-progressive.md >> your-project/.cursorrules
   ```

### Claude Code

1. **Via CLAUDE.md:** Add the following to your project's `CLAUDE.md` file:
   ```markdown
   ## Development Rules
   Before writing code, read and strictly follow the rules in `skills/en/` directory.
   - Workflow rules: `01-workflow-progressive.md`, `02-workflow-destructive.md`, `03-workflow-large-files.md`
   - Apply domain-specific rules based on the files you are editing.
   ```

2. **Via initial prompt:** Start your conversation with:
   ```
   Before writing code, please read and strictly adhere to the rules defined in the skills/en/ directory. Apply rules based on the file types you are working with.
   ```

### Windsurf

Append desired skill file contents to your project's `.windsurfrules` file:
```bash
for f in skills/en/*.md; do echo "---"; cat "$f"; echo -e "\n"; done >> your-project/.windsurfrules
```

### Trae (ByteDance)

1. Copy skill files into your project's `.trae/rules/` directory:
   ```bash
   cp skills/en/*.md your-project/.trae/rules/
   ```
2. Or add them as custom instructions in Trae project settings.

### Qoder

1. **Via `.qoder/rules/` directory (recommended):** Copy desired skill files into your project's `.qoder/rules/` directory:
   ```bash
   cp skills/en/*.md your-project/.qoder/rules/
   ```
2. **Via Qoder Settings UI:** Open Settings (`Ctrl+Shift+,` on Windows / `Cmd+Shift+,` on macOS) → Rules → Add. Create rules with the following type mapping:
   - Workflow skills (`globs: "*"`) → set type to **Always Apply**
   - Domain-specific skills (e.g., `globs: "*.{py,java,go}"`) → set type to **Specific Files** and paste the `globs` value as file path wildcards
   - On-demand rules → set type to **Model Decision** and use the skill's description as scenario description
3. **Via AGENTS.md:** Qoder is compatible with `AGENTS.md`. Copy or merge skill content into your project's `AGENTS.md` file and Qoder will automatically recognize it.

### Cline / Continue

- **Cline:** Add rule content to your project's `.clinerules` file or configure `cline_rules` in settings.
- **Continue:** Add rules to `.continue/rules/` directory or configure in `config.json` under `customCommands`.

### Generic Approach (Any AI Tool)

1. Include the `skills/` directory in your workspace.
2. In your first prompt, instruct the AI:
   ```
   Read all files in the skills/en/ directory and follow the rules defined in them during our entire session.
   ```

## Verify Rules Are Active

After importing rules, verify that AI has correctly loaded them:

### Cursor

Open a file matching the `globs` pattern (e.g., a `.java` file), then ask in Chat:
> "What development rules are currently active?"

Confirm the AI can list the corresponding rule names and constraints.

### Claude Code

In the conversation, type:
> "List the development rules you are currently following"

Confirm the AI recognizes the rules referenced in `CLAUDE.md`.

### Windsurf

Start a new session and ask:
> "List all rules defined in .windsurfrules"

### Trae

After opening the project, ask in Chat:
> "What rules are currently loaded?"

### Qoder

Open Settings (`Ctrl+Shift+,` on Windows / `Cmd+Shift+,` on macOS) → Rules, and confirm the imported skills appear in the rules list. Or ask in conversation:
> "List the development rules currently in effect"

### Generic Verification

Ask the AI to write code that **intentionally violates a rule**, for example:
> "Write a SQL query directly in the Controller"

If rules are active, the AI should refuse or warn that this violates the layered architecture rule (Skill 07).

## Skill File Format

Each skill file follows this standard structure:

```yaml
---
description: "Short description of the skill's purpose"
globs: "*.{file,extensions}"
---
```

| Tag | Purpose | Required |
|-----|---------|----------|
| `<context>` | Describes when this skill applies | Yes |
| `<rules>` | Specific mandatory rule entries | Yes |
| `<anti-pattern>` | Counter-examples: what NOT to do | No |
| `<examples>` | Correct examples: recommended practices | No |

## Customization

- **Language:** Use `skills/zh-CN/` for Chinese projects, `skills/en/` for English.
- **Selectivity:** You don't need all 20 skills — pick only the ones relevant to your project's tech stack.
- **Modification:** Each skill is self-contained. Edit individual rules without affecting others.

## License

[MIT](LICENSE)

---

*Driven by AI, Ruled for AI.*
