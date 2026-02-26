---
allowed-tools: Bash(linctl:*), Bash(gh issue:*), Bash(gh pr:*), Bash(git:*)
---

# /status - 全局开发状态

查看所有项目和任务状态。

## Usage

```
/status              # 完整状态
/status --linear     # 只看 Linear
/status --github     # 只看 GitHub
/status --worktree   # 只看 Worktree
```

## Output

```
═══════════════════════════════════════════════════════════
📊 开发状态总览

🎯 Linear (5 活跃):
   Todo       : 2 (IOS-125, IOS-126)
   In Progress: 1 (IOS-123) 👈 当前
   In Review  : 1 (IOS-124)
   Done       : 1 (IOS-122)

🌳 Worktree (3/6 使用中):
   wa 🟡 开发中: feature/IOS-123-login
   wb 🟢 已合并: fix/IOS-118-crash (可清理)
   wc 🟡 开发中: refactor/IOS-120-api
   wd ⚪ 空闲
   we ⚪ 空闲
   wf ⚪ 空闲

📦 GitHub PR (2 打开):
   #43 [IOS-123] 登录功能 (open)
   #44 [IOS-124] 修复崩溃 (open)

📈 本周统计:
   完成任务: 3
   代码提交: 12
   平均周期: 1.5天

💡 建议:
   • wb 已合并，可运行 /done 清理
   • IOS-126 高优先级，建议优先处理
═══════════════════════════════════════════════════════════
```
