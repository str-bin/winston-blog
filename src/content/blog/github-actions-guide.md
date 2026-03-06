---
title: 'CI/CD完全指南：GitHub Actions'
description: 'GitHub Actions完全指南：工作流、触发器、矩阵构建、部署'
pubDate: '2024-02-17'
tags: ['工程化']
---

# GitHub Actions完全指南

## 场景引入

"怎么自动化测试和部署？"
"PR怎么自动检查代码？"
"怎么实现多版本构建？"

**GitHub Actions** 是GitHub内置的CI/CD工具。

---

## 一、基础概念

### 1.1 术语

| 术语 | 说明 |
|------|------|
| **Workflow** | 工作流 |
| **Job** | 作业 |
| **Step** | 步骤 |
| **Action** | 动作 |

---

## 二、示例工作流

### 2.1 CI工作流

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install
        run: npm ci
      
      - name: Lint
        run: npm run lint
      
      - name: Test
        run: npm test
```

### 2.2 CD工作流

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build
        run: npm run build
      
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

---

## 三、常用Action

| Action | 用途 |
|--------|------|
| actions/checkout | 检出代码 |
| actions/setup-node | Node环境 |
| actions/setup-python | Python环境 |
| docker/build-push-action | Docker构建 |

---

## 总结

GitHub Actions让CI/CD更简单！

**有问题评论区见！点赞 👍**