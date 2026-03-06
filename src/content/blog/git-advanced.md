---
title: 'Git 进阶指南：掌握这些技巧让你的工作效率翻倍'
description: '深入理解 Git 高级技巧，包括分支管理、Rebase、Cherry-pick 等实用操作。'
pubDate: '2024-01-25'
tags: ['工程化']
---

> 你的 Git 水平停留在 `git add . && git commit -m "fix"` ？
> 人家用 Git 效率是你的 10 倍。

这篇文章，帮你提升 Git 水平。

## 1. 分支管理策略

### 1.1 Git Flow

```bash
# 分支结构
main ───●────●────●────●────●────●────►
        │              │
        │    release/1.0
        │         │
        └─●──●──●─┘
                 │
         hotfix/1.0.1
                  │
feature/user-login ──●────●────●──►
                     │
```

```bash
# 常用命令
git flow feature start user-login
git flow feature finish user-login
git flow release start 1.0.0
git flow hotfix start 1.0.1
```

### 1.2 GitHub Flow（更简单）

```bash
# 只有 main + feature 分支
# 每次从 main 创建 feature
git checkout -b feature/new-feature

# 完成后合并到 main
git checkout main
git merge feature/new-feature

# 部署！
git push origin main
```

---

## 2. 高级命令

### 2.1 Rebase（变基）

```bash
# ❌ 合并会让历史很乱
git checkout main
git merge feature/login
# 结果: *   Merge branch 'feature/login'

# ✅ 用 rebase 保持线性历史
git checkout feature/login
git rebase main
# 结果: *   login 功能
#       *   main 最新代码

# 然后快进合并
git checkout main
git merge feature/login
```

> **我的理解**：Rebase 就是"重新找基准"——把分支的起点从旧的 commit 移到最新的 commit。

### 2.2 Cherry-pick（拣选）

```bash
# 把某个 commit 应用到当前分支
git cherry-pick abc1234

# 拣选多个
git cherry-pick abc1234 def5678

#拣选范围
git cherry-pick abc1234..def5678
```

**实用场景**：
- 紧急修复需要应用到多个分支
- 想用某个功能但不想合并整个分支

### 2.3 Stash（暂存）

```bash
# 暂存当前修改
git stash

# 给暂存取名
git stash save "WIP: user login"

# 查看暂存列表
git stash list

# 恢复暂存
git stash pop

# 删除暂存
git stash drop
```

---

## 3. 实用技巧

### 3.1 修改最近 commit

```bash
# 修改最后一条 commit 的 message
git commit --amend -m "新的提交信息"

# 修改最后一条 commit 的内容
git add forgotten_file.js
git commit --amend --no-edit
```

### 3.2 撤销操作

```bash
# 撤销工作区的修改
git checkout -- file.js
git restore file.js  # 新写法

# 撤销暂存
git reset HEAD file.js
git restore --staged file.js  # 新写法

# 撤销 commit（保留修改）
git reset --soft HEAD~1

# 撤销 commit（不保留修改）
git reset --hard HEAD~1  # 危险！
```

### 3.3 查看历史

```bash
# 简洁日志
git log --oneline

# 图形化
git log --graph --oneline --all

#只看某个文件的修改
git log -p filename.js
```

---

## 4. 团队协作

### 4.1 Pull Request 最佳实践

```bash
# 1. 保持小而美的 commit
git commit -m "feat: add user login"
git commit -m "fix: resolve validation error"

# 2. 写好 PR 描述
# - 解决了什么问题
# - 用了什么方案
# - 需要谁 review

# 3. 保持分支更新
git fetch origin
git rebase origin/main
```

### 4.2 处理冲突

```bash
# 1. 拉取最新代码
git fetch origin
git rebase origin/main

# 2. 解决冲突后
git add .
git rebase --continue

# 3. 如果想放弃
git rebase --abort
```

---

## 5. 我的几点思考

1. **永远不要用 `git push -f` 在公共分支** — 这是团队协作的铁律

2. **Rebase vs Merge 的选择** — 个人分支用 rebase，保持线性历史；公共分支用 merge，保证安全

3. **Commit message 很重要** — 好的 commit message = 好的文档

4. **多用交互式命令** — `git add -p`、`git rebase -i` 能提升效率

5. **GUI 工具是辅助** — 理解原理比会用工具更重要

---

## 总结

1. **分支策略** — Git Flow 或 GitHub Flow
2. **高级命令** — Rebase、Cherry-pick、Stash
3. **撤销操作** — reset、revert、checkout
4. **团队协作** — PR 规范、冲突处理

> 现在你的 Git 水平超过 90% 的开发者了。

---

有问题评论区见 👍