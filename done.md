---
allowed-tools: Bash(gh pr:*), Bash(linctl:*), Bash(git:*), Bash(@worktree:*), Read
---

# /done - 完成开发闭环

PR 合并后清理工作流。

## Usage

```
/done              # 自动检测当前分支
/done --force      # 强制清理（未合并也清）
```

## Workflow

### Step 1: 检查 PR 状态
```bash
BRANCH=$(git branch --show-current)
PR_STATE=$(gh pr view --json state -q '.state')

if [ "$PR_STATE" != "MERGED" ] && [ "$FORCE" != true ]; then
  echo "⚠️ PR 未合并，使用 --force 强制清理"
  exit 1
fi
```

### Step 2: 提取 Issue ID
```bash
ISSUE_ID=$(echo $BRANCH | grep -oE 'IOS-[0-9]+')
GITHUB_ISSUE=$(gh pr view --json body -q '.body' | grep -oE '#[0-9]+' | head -1)
```

### Step 3: 更新 Linear
```bash
if [ -n "$ISSUE_ID" ]; then
  linctl issue update $ISSUE_ID --state "Done"
  echo "✅ Linear $ISSUE_ID -> Done"
fi
```

### Step 4: 关闭 GitHub Issue
```bash
if [ -n "$GITHUB_ISSUE" ]; then
  gh issue close ${GITHUB_ISSUE/#/}
  echo "✅ GitHub $GITHUB_ISSUE 已关闭"
fi
```

### Step 5: 清理 Worktree
```bash
# 获取当前 worktree 名称
WORKTREE=$(basename $(pwd))

# 清理分支
@worktree clean $WORKTREE

echo "✅ Worktree $WORKTREE 已清理"
```

## Output Format

```
═══════════════════════════════════════════════════════════
✅ /done: 开发完成

🌳 分支: feature/IOS-123-login
   状态: 已合并到 main

🔗 关联已更新:
   Linear IOS-123: Done ✅
   GitHub #42: Closed ✅

🧹 Worktree 清理:
   wa: 分支已删除，目录保留

📊 统计:
   开发时长: 2小时30分
   提交数: 5
   改动行数: +234 -56

🎉 任务完成！可以开始下一个 /work
═══════════════════════════════════════════════════════════
```
