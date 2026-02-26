---
allowed-tools: Bash(linctl:*), Bash(gh issue:*), Bash(gh pr:*), Bash(git:*), Grep, Read, Write
---

# /work - 从 Linear Issue 开始开发

从 Linear Issue 启动完整的开发工作流。

## Usage

```
/work IOS-123              # 使用 Linear Issue ID
/work --plan-only IOS-123  # 只生成计划，不分配 worktree
```

## Workflow

### Step 1: 获取 Linear Issue
```bash
linctl issue view IOS-123 --json
```

提取信息：
- 标题、描述
- 状态、优先级
- Labels（用于确定分支前缀）

### Step 2: 创建 GitHub Issue（如果不存在）
```bash
# 检查是否已关联 GitHub Issue
grep -i "github" issue_description || \
gh issue create \
  --title "[Linear IOS-123] $TITLE" \
  --body "$DESCRIPTION\n\n---\nLinear: https://linear.app/issue/IOS-123" \
  --label "linear-sync,$(get_label_from_type)"
```

### Step 3: 分析代码库
1. 根据 Issue 内容识别相关模块
2. 使用 Grep 查找相关代码
3. 阅读关键文件理解现有实现

### Step 4: 生成开发计划
创建 `PLAN.md`：
```markdown
# IOS-123 开发计划

## 概述
...

## 改动文件
- [ ] File1: 变更内容
- [ ] File2: 变更内容

## 测试策略
- [ ] 单元测试
- [ ] 集成测试

## 风险点
...
```

### Step 5: 分配 Worktree
```bash
# 生成分支名
PREFIX=$(get_prefix_from_labels)  # feature/fix/refactor
BRANCH="${PREFIX}/IOS-123-$(slugify $TITLE)"

# 调用 worktree 技能
@worktree allocate $BRANCH
```

### Step 6: 更新 Linear 状态
```bash
linctl issue update IOS-123 --state "In Progress"
```

## Output Format

```
═══════════════════════════════════════════════════════════
📋 /work IOS-123: $TITLE

🔗 关联:
   Linear: https://linear.app/issue/IOS-123
   GitHub: #42 (已创建/已关联)

📊 代码分析:
   - 相关模块: ModuleA, ModuleB
   - 影响文件: 3 个
   - 预估工作量: 2-3 小时

🌳 分支: $BRANCH

🚀 Worktree: wa
   路径: ~/worktrees/DsaioApp/wa

📝 开发计划:
   PLAN.md 已生成

✅ Linear 状态: In Progress

💡 下一步:
   cd wa && 开始编码
═══════════════════════════════════════════════════════════
```
