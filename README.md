# 💻 Coding Codx

**Coding Codx** is a "Constitution and Code of Conduct" repository built specifically for AI-assisted programming (VibeCoding).

In the era of AI programming, providing architectural and design documents is simply not enough. Without strict boundaries, coding standards, and domain constraints, AI models are prone to generating fragmented, poorly performing, and unmaintainable code. This project abstracts enterprise development paradigms into standardized, AI-readable **Skills (Rules)** to eliminate refactoring risks at the source.

[🇨🇳 切换至中文版 (Switch to Chinese)](README_zh-CN.md)

## 🎯 Design Goals
- **Granular Control**: Breaks down massive system constraints into 20 small, domain-specific skills to prevent AI from losing context.
- **Hard Boundaries**: Defines explicit `<anti-pattern>` and `<rules>` to prevent silent failures, hallucinated logic, or destructive operations.
- **Standardized Compatibility**: Uses `YAML Frontmatter + Markdown + XML Tags` format, perfectly compatible with modern AI IDEs like Cursor, Claude Code, and Windsurf.
- **Bilingual Support**: Provides complete rule libraries in both Chinese and English to suit different LLMs' parsing preferences.

## 📂 Project Structure & Skills List
The rule sets are located in the `skills/` directory.
- `01-workflow-*`: Progressive development, destructive op warnings, large file processing.
- `04-frontend-*`: UI state consistency, performance constraints (<2MB, virtual scroll), resilience.
- `07-backend-*`: Layered arch strictness, DTO/DO mappers, clean code (complexity <10), exceptions.
- `11-api-*`: API envelope standards, third-party timeout & retry policies.
- `13-robustness-*`: Idempotency, RBAC security, resource cleanup, schema validation.
- `17-database-*`: Audit fields mandate, strict prevention of N+1 queries.
- `19-i18n-standards`: Backend and Frontend Internationalization specs.
- `20-devops-infra`: Docker multi-stage builds, Nginx proxies, MinIO direct uploads.

## 🚀 How to Use (Importing to AI Tools)

### For Cursor IDE
1. Copy the desired `.md` files from the `skills/en/` (or `zh-CN`) directory into your project's `.cursor/rules/` directory as `.mdc` files.
2. Alternatively, copy the text and paste it into your project's `.cursorrules` file.

### For Claude Code / Windsurf
1. Mount the `skills/` directory into your workspace.
2. In your initial prompt, instruct the AI: *"Before writing code, please read and strictly adhere to the rules defined in `skills/en/`."*

---
*Driven by AI, Ruled for AI.*
