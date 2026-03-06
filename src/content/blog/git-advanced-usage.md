---
title: 'Git高级用法：你的提交可以更优雅'
description: 'Git高级技巧：rebase、cherry-pick、stash、submodule、hooks、生产力技巧'
pubDate: '2024-01-20'
tags: ['工程化']
---

# Git高级用法：你的提交可以更优雅

## 场景引入

早上打开电脑，你看到Git历史是这样的：

```
* c3f2a1b fix again
* a1b2c3d fix bug
* d4e5f6a Update file.js
* 9a8b7c6 update
* 1a2b3c4 update
* e5f6a7b Update README.md
* f7a8b9c initial commit
```

这种"update"、"fix again"的提交历史，连自己都看不懂。更可怕的是，代码审查时同事问你"这个提交改了什么"，你答不上来...

是时候升级你的Git技能了！本文将教你写出优雅的提交历史。

---

## 一、提交规范

### 1.1 提交信息格式

```bash
# 格式
<type>(<scope>): <subject>

# 示例
feat(auth): 添加第三方登录功能
fix(api): 修复用户查询返回空数组的bug
docs(readme): 更新安装说明
style(css): 调整按钮样式
refactor(utils): 提取通用函数
test(auth): 添加登录测试用例
chore(deps): 升级依赖版本
```

### 1.2 Type类型说明

| Type | 说明 | 场景 |
|------|------|------|
| **feat** | 新功能 | 新增功能、页面 |
| **fix** | Bug修复 | bug修复 |
| **docs** | 文档 | README、注释 |
| **style** | 格式 | 格式化、缩进 |
| **refactor** | 重构 | 优化代码结构 |
| **test** | 测试 | 添加测试用例 |
| **chore** | 维护 | 构建、依赖 |
| **perf** | 性能 | 性能优化 |

### 1.3 工具辅助

```bash
# 安装 commitizen
npm install -g commitizen

# 使用交互式提交
git cz

# 或者使用 commitlint 检查提交
npx @commitlint/cli
```

---

## 二、提交技巧

### 2.1 暂存部分文件

```bash
# 交互式暂存 - 选择要提交的代码块
git add -p

# 选项说明：
# y - 暂存此代码块
# n - 不暂存
# s - 拆分成更小块
# e - 手动编辑

# 暂存特定文件的部分修改
git add -p <filename>
```

### 2.2 修改最后一次提交

```bash
# 修改提交信息
git commit --amend -m "新的提交信息"

# 添加遗漏的文件（不修改信息）
git add forgotten_file.txt
git commit --amend --no-edit
```

### 2.3 撤销操作

```bash
# 撤销工作区修改（危险！）
git checkout -- <file>
# 或
git restore <file>

# 撤销暂存（不删除修改）
git reset HEAD <file>

# 撤销提交（保留修改）
git reset --soft HEAD~1

# 撤销提交（删除修改）
git reset --hard HEAD~1

# 创建"撤销"提交（安全）
git revert HEAD
```

---

## 三、变基Rebase

### 3.1 基础变基

```bash
# 将feature分支变基到main
git checkout feature
git rebase main

# 变基过程
# A---B---C (main)
#      \
#       D---E---F (feature)
#
# rebase后:
# A---B---C---D'---E'---F' (feature)
```

### 3.2 整理提交历史

```bash
# 交互式变基，修改最近3个提交
git rebase -i HEAD~3

# 命令说明：
# pick   - 保留提交
# reword - 修改提交信息
# edit   - 暂停以修改提交
# squash - 合并到前一个提交
# drop   - 删除提交
```

### 3.3 实际使用场景

```bash
# 场景1：合并多个小提交
pick a1b2c3d feat: 添加用户模块
squash d4e5f6a fix: 修复bug
squash f7a8b9c chore: 更新依赖

# 场景2：重新排序提交
# 在编辑器中调整pick行的顺序

# 场景3：拆分提交
# 先标记为edit，然后
git reset HEAD~
git add <部分文件>
git commit "feat: 部分1"
git add <其他文件>
git commit "feat: 部分2"
git rebase --continue
```

---

## 四、合并策略

### 4.1 Merge vs Rebase

```bash
# Merge - 保留完整历史，但有合并提交
git checkout main
git merge feature
# 结果：
# A---B---C---M (main)
#      \     /
#       D---E (feature)

# Rebase - 线性历史，无合并提交
git checkout feature
git rebase main
git checkout main
git merge feature
# 结果：
# A---B---C---D'---E' (main)
```

### 4.2 使用建议

| 场景 | 推荐方式 |
|------|----------|
| **公共分支** (main, develop) | Merge |
| **个人功能分支** | Rebase |
| **保持历史清晰** | Rebase |
| **需要追溯完整历史** | Merge |

### 4.3 解决冲突

```bash
# 冲突时查看状态
git status

# 手动解决后
git add <解决后的文件>
git rebase --continue

# 如果想放弃变基
git rebase --abort

# 使用 theirs/ours 策略（慎用）
git checkout --theirs <file>
git add <file>
git rebase --continue
```

---

## 五、Stash 暂存

### 5.1 基础用法

```bash
# 暂存当前修改
git stash

# 带描述的暂存
git stash save "未完成的功能"

# 查看暂存列表
git stash list

# 恢复暂存（保留暂存）
git stash apply

# 恢复指定暂存
git stash apply stash@{2}

# 恢复并删除暂存
git stash pop

# 删除暂存
git stash drop stash@{0}

# 清空所有暂存
git stash clear
```

### 5.2 高级用法

```bash
# 暂存未跟踪文件
git stash -u

# 暂存包括忽略的文件
git stash -a

# 创建分支并应用暂存
git stash branch new-branch-name

# 交互式暂存
git stash -p
```

---

## 六、Cherry-Pick

### 6.1 基础用法

```bash
# 复制单个提交到当前分支
git cherry-pick <commit-hash>

# 复制多个提交
git cherry-pick <commit1> <commit2> <commit3>

# 复制范围提交
git cherry-pick <commit1>..<commit3>  # 不包含commit1
git cherry-pick <commit1>^..<commit3} # 包含commit1
```

### 6.2 实际场景

```bash
# 场景1：热修复
# 在main分支修复bug
git checkout -b hotfix
git commit -m "fix: 修复登录bug"
git checkout main
git merge hotfix

# 把修复也合到develop
git checkout develop
git cherry-pick <fix-commit>

# 场景2：恢复误删的提交
git cherry-pick <deleted-commit>
```

---

## 七、Git Hooks

### 7.1 常用Hooks

```bash
# .git/hooks/ 目录下

# pre-commit: 提交前检查
#!/bin/sh
npm run lint
npm run test

# commit-msg: 提交信息验证
#!/bin/sh
commit_msg=$(cat $1)
if ! echo "$commit_msg" | grep -qE '^(feat|fix|docs|chore)'; then
  echo "提交信息格式不正确"
  exit 1
fi

# pre-push: 推送前检查
#!/bin/sh
npm run test
```

### 7.2 Husky配置

```bash
# 安装husky
npm install husky --save-dev

# 初始化
npx husky install

# 添加hook
npx husky add .husky/pre-commit "npm run lint"
npx husky add .husky/commit-msg 'npx commitlint --edit $1'
```

---

## 八、生产力技巧

### 8.1 Alias配置

```bash
# ~/.gitconfig
[alias]
  # 状态
  s = status
  ss = status -sb
  
  # 日志
  l = log --oneline -10
  lg = log --oneline --graph --all
  
  # 分支
  b = branch
  co = checkout
  cb = checkout -b
  
  # 提交
  c = commit
  ca = commit --amend
  cm = commit -m
  
  # 暂存
  ss = stash save
  sp = stash pop
  
  # 差异
  d = diff
  dc = diff --cached
```

### 8.2 工作流示例

```bash
# 1. 开始新功能
git checkout -b feature/new-login

# 2. 开发并提交（使用交互式暂存）
git add -p
git commit

# 3. 同步主分支
git fetch origin
git rebase origin/main

# 4. 整理提交历史
git rebase -i origin/main

# 5. 推送
git push -u origin feature/new-login

# 6. 合并后删除分支
git checkout main
git pull
git branch -d feature/new-login
```

---

## 总结

| 技能 | 用途 |
|------|------|
| **提交规范** | 清晰的提交历史 |
| **git add -p** | 精细控制提交内容 |
| **git rebase** | 整理线性历史 |
| **git stash** | 临时保存修改 |
| **git cherry-pick** | 选择性合并 |
| **Git hooks** | 自动化检查 |
| **alias** | 提升效率 |

**我的思考：**

很多人觉得Git历史无所谓，"能跑就行"。但我强烈建议重视提交历史，因为：

1. **代码审查** - 清晰的提交让reviewer更容易理解
2. **问题定位** - `git blame` 能找到每行代码的来源
3. **回滚操作** - 细粒度的提交更容易精确回滚
4. **团队协作** - 规范的提交是专业素养的体现

记住：**提交是代码的一部分，代码要写得漂亮，提交也要写得漂亮。**

---

## 扩展阅读

- [Git完全指南](/blog/git-advanced)
- [CI/CD流水线设计](/blog/cicd-pipeline-guide)
- [代码审查最佳实践](/blog/code-review-best-practices)

---

**有问题评论区见！点赞 👍 支持**