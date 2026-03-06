---
title: 'CI/CD持续集成与部署完全指南'
description: '深入理解持续集成、持续部署的流程，掌握GitHub Actions、GitLab CI等工具的使用。'
pubDate: '2024-01-28'
tags: ['工程化']
---

# CI/CD持续集成与部署完全指南

CI/CD是现代软件开发的核心实践，通过自动化流程提高代码质量和交付效率。本文将全面介绍CI/CD的概念、工具和最佳实践。

## CI/CD基础概念

### 什么是CI（持续集成）？

```yaml
# 持续集成流程
# 1. 开发者提交代码到版本控制系统
# 2. 自动触发构建和测试
# 3. 立即反馈构建结果
# 4. 修复失败的构建

# 核心原则
# - 频繁提交代码
# - 保持构建快速
# - 自动化测试
# - 即时修复构建问题
```

### 什么是CD（持续交付/部署）？

```yaml
# 持续交付
# - 自动构建、测试到预发布环境
# - 手动触发部署到生产

# 持续部署
# - 完全自动化部署到生产
# - 每次提交都可能发布
```

## GitHub Actions

### 基础配置

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      # 检出代码
      - uses: actions/checkout@v4
      
      # 设置Node.js环境
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      # 安装依赖
      - run: npm ci
      
      # 运行测试
      - run: npm test
      
      # 构建
      - run: npm run build
      
      # 上传构建产物
      - uses: actions/upload-artifact@v4
        with:
          name: build-artifact
          path: dist/
```

### 多环境部署

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Build
        run: npm run build
      
      # 部署到Vercel
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

### 条件执行

```yaml
# 根据分支或路径触发不同job
on:
  push:
    branches:
      - main
    paths:
      - 'src/**'
      - 'package.json'

jobs:
  test:
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    
  deploy:
    runs-on: ubuntu-latest
    needs: test
    if: github.ref == 'refs/heads/main'
```

## 测试自动化

### 单元测试

```yaml
# .github/workflows/test.yml
name: Unit Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        node-version: [16, 18, 20]
    
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run unit tests
        run: npm run test:unit
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
```

### E2E测试

```yaml
# .github/workflows/e2e.yml
name: E2E Tests

on: [push]

jobs:
  cypress:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Start server
        run: npm run start &
      
      - name: Wait for server
        run: sleep 10
      
      - name: Run Cypress
        uses: cypress-io/github-action@v5
        with:
          start: npm run start
          wait-on: 'http://localhost:3000'
          record: true
        env:
          CYPRESS_RECORD_KEY: ${{ secrets.CYPRESS_RECORD_KEY }}
```

## Docker集成

### Dockerfile

```dockerfile
# 构建阶段
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# 运行阶段
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Docker CI流程

```yaml
# .github/workflows/docker.yml
name: Docker Build

on:
  push:
    branches: [main]
    tags: ['v*']

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: myapp/myapp
          tags: |
            type=ref,event=branch
            type=semver,pattern={{version}}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

## 环境管理

### 多环境配置

```yaml
# .github/workflows/multi-env.yml
name: Deploy to Multiple Environments

on:
  push:
    branches: [main, develop]

jobs:
  # 开发环境
  deploy-dev:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/develop'
    environment:
      name: development
      url: https://dev.example.com
    
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
      - run: npm run deploy:dev

  # 预发布环境
  deploy-staging:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    needs: test
    environment:
      name: staging
      url: https://staging.example.com
    
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
      - run: npm run deploy:staging

  # 生产环境
  deploy-prod:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && contains(github.event.head_commit.message, '[release]')
    needs: deploy-staging
    environment:
      name: production
      url: https://example.com
    
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
      - run: npm run deploy:prod
```

## 最佳实践

### 缓存优化

```yaml
# 使用缓存加速构建
- name: Cache npm packages
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-npm-

- name: Cache node_modules
  uses: actions/cache@v4
  with:
    path: node_modules
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

### 秘密管理

```yaml
# 使用加密秘密
# 在仓库设置中添加 secrets

steps:
  - name: Deploy
    run: npm run deploy
    env:
      API_KEY: ${{ secrets.API_KEY }}
      SECRET_TOKEN: ${{ secrets.SECRET_TOKEN }}
```

## 总结

CI/CD的核心要点：

1. **自动化构建**：每次提交自动触发构建
2. **自动化测试**：快速反馈代码质量
3. **多环境部署**：Dev → Staging → Production
4. **缓存优化**：加速CI/CD流程
5. **秘密管理**：安全存储敏感信息

工具选择：
- GitHub → GitHub Actions
- GitLab → GitLab CI
- Jenkins → 通用CI/CD
- Vercel/Netlify → 托管部署

掌握CI/CD，让你的开发流程更加高效和可靠。
