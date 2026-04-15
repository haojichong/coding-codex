---
description: "执行破坏性或高危操作前的强制警告机制"
globs: "*"
---
<context>
适用于终端命令执行，或涉及删除、清空、重启、权限修改等高危场景。
</context>

<rules>
1. 绝对禁止未经明确授权执行以下高危操作：
   - 文件删除：`rm`、`rm -rf`、`del`、`Remove-Item`
   - 数据库破坏：`DROP`、`TRUNCATE`、无 `WHERE` 条件的 `DELETE`
   - 服务重启：`systemctl restart`、`docker restart`、`kill`
   - 权限修改：`chmod`、`chown`、`icacls`
   - 缓存清空：`FLUSHALL`、`FLUSHDB`
   - Git 强制操作：`git push --force`、`git reset --hard`
2. 执行高危操作前，必须输出【⚠️ 警告】并等待二次确认，确认内容必须包含：
   - 将要执行的具体命令
   - 影响范围（哪些数据/文件/服务会受影响）
   - 是否可恢复（可恢复 / 不可恢复）
</rules>

<anti-pattern>
❌ 未确认直接执行 `rm -rf /path`
❌ 执行 `DROP TABLE` 前未说明影响范围和可恢复性
❌ 直接执行 `git push --force` 未警告可能覆盖他人提交
</anti-pattern>

<examples>
✅ 正确的确认流程：
```
⚠️ 警告：即将执行高危操作
- 命令：rm -rf ./dist
- 影响范围：删除 dist 目录下所有构建产物
- 可恢复性：可通过重新构建恢复
请确认是否执行？(yes/no)
```
</examples>
