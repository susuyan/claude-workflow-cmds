# Claude Code 开发工作流指令集

Linear + GitHub + Claude Code 完整集成方案。

## 指令清单

| 指令 | 用途 | 文档 |
|------|------|------|
| `/work` | 从 Linear 启动开发 | [work.md](work.md) |
| `/pr` | 创建 PR | [pr.md](pr.md) |
| `/done` | 完成闭环 | [done.md](done.md) |
| `/status` | 查看状态 | [status.md](status.md) |

## 安装

```bash
# 克隆到项目
cd ~/.claude/commands
cp /path/to/this/repo/*.md .
```

## 配置

编辑 `~/.claude/settings.json` 添加权限：

```json
{
  "permissions": {
    "allow": [
      "Bash(linctl:*)",
      "Bash(gh issue:*)",
      "Bash(gh pr:*)",
      "Bash(git:*)",
      "Bash(@worktree:*)"
    ]
  }
}
```

## 工作流示例

```
/work IOS-123      → 启动任务
  ↓
[编码开发]
  ↓
/pr                → 创建 PR
  ↓
[代码审查]
  ↓
/done              → 合并清理
```

## 要求

- `linctl` - Linear CLI
- `gh` - GitHub CLI
- `@worktree` - Worktree 管理技能
