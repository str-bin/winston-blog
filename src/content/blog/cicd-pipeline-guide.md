---
title: 'CI/CD完全指南：构建高效发布流水线'
description: '持续集成/持续部署完整指南，涵盖流水线设计、工具选型、最佳实践'
pubDate: '2024-01-17'
tags: ['工程化']
---

# CI/CD完全指南：构建高效发布流水线

## 场景引入

周五下午5点，你准备提交代码准时下班。测试通过了，部署到生产吧！

```bash
git push origin main
# 然后...手动打包、登录服务器、scp上传、重启服务、检查日志
```

结果部署脚本报错，服务器SSH连不上，凌晨2点还在排查...经历过吗？

**CI/CD** 就是来解决这个问题的——让代码从"提交"到"上线"全程自动化。

---

## 一、CI/CD核心概念

### 1.1 什么是持续集成/持续部署？

```
┌─────────────────────────────────────────────────────────────────┐
│                    CI/CD Pipeline                                │
│                                                                  │
│  ┌───────┐    ┌───────┐    ┌───────┐    ┌───────┐    ┌───────┐ │
│  │ Code  │───▶│ Build │───▶│ Test  │───▶│ Deploy│───▶│ Monitor│ │
│  │ Commit│    │       │    │       │    │       │    │       │ │
│  └───────┘    └───────┘    └───────┘    └───────┘    └───────┘ │
│                                                                  │
│  CI: 每次提交自动构建、测试                                       │
│  CD: 自动部署到各环境                                             │
│  CI/CD: 完整的自动化发布流程                                       │
└─────────────────────────────────────────────────────────────────┘
```

| 阶段 | 说明 | 常用工具 |
|------|------|----------|
| **CI** | 持续集成 - 代码提交自动构建测试 | Jenkins, GitHub Actions, GitLab CI |
| **CD** | 持续部署 - 自动部署到环境 | ArgoCD, Spinnaker |
| **CT** | 持续测试 - 自动化测试 | Jest, pytest, Selenium |

---

## 二、流水线设计

### 2.1 典型流水线阶段

```yaml
# 典型的CI/CD流水线
stages:
  - build      # 构建
  - test       # 测试
  - security   # 安全扫描
  - staging    # 部署到预发布
  - production # 部署到生产

# 构建阶段
build:
  stage: build
  script:
    - npm install
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 hour

# 测试阶段
test:unit:
  stage: test
  script:
    - npm run test:unit
    - npm run test:coverage
  coverage: /Coverage: \d+\.\d+%/
  artifacts:
    reports:
      junit: junit.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

# 安全扫描
security-scan:
  stage: security
  script:
    - npm audit --audit-level=high
    - snyk test
  allow_failure: false  # 必须通过

# 部署预发布
deploy:staging:
  stage: staging
  script:
    - ./scripts/deploy.sh staging
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - main

# 部署生产（需要手动审批）
deploy:production:
  stage: production
  script:
    - ./scripts/deploy.sh production
  environment:
    name: production
    url: https://example.com
  when: manual  # 手动触发
  only:
    - main
  needs:
    - deploy:staging
```

### 2.2 分支策略

```
┌─────────────────────────────────────────────────────────┐
│                  Git Flow + CI/CD                        │
│                                                          │
│  main ──────────────────────────────────────────────▶   │
│   │                                                         │
│   │    ┌───▶ feature/xxx ──▶ PR ────▶ merge             │
│   │    │                                                 │
│   │    └──▶ hotfix/xxx ───▶ PR ────▶ merge ──▶ tag      │
│   │                                                      │
│   └──▶ release/v1.0 ──▶ tag ──▶ deploy                  │
│                                                          │
│  每次合并到main触发: 构建 → 测试 → 自动部署staging        │
│  每次打tag触发: 部署生产                                   │
└─────────────────────────────────────────────────────────┘
```

---

## 三、GitHub Actions实战

### 3.1 工作流配置

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: '18'
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # 代码质量检查
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run type check
        run: npm run type-check

  # 构建和测试
  build-test:
    runs-on: ubuntu-latest
    needs: lint
    strategy:
      matrix:
        node-version: [16, 18, 20]
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm run test:ci
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json

  # 构建Docker镜像
  build-image:
    runs-on: ubuntu-latest
    needs: build-test
    if: github.ref == 'refs/heads/main'
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}
    steps:
      - uses: actions/checkout@v4
      
      - name: Login to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=sha,prefix=
            type=raw,value=latest,enable={{is_default_branch}}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=registry,ref=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
          cache-to: type=inline

  # 部署到Staging
  deploy-staging:
    runs-on: ubuntu-latest
    needs: build-image
    if: github.ref == 'refs/heads/main'
    environment:
      name: staging
      url: https://staging.example.com
    steps:
      - name: Deploy to Staging
        run: |
          echo "Deploying ${{ needs.build-image.outputs.image-tag }} to staging"
          # 使用kubectl部署到K8s
          kubectl set image deployment/myapp myapp=${{ needs.build-image.outputs.image-tag }}
      
      - name: Wait for deployment
        run: |
          kubectl rollout status deployment/myapp --timeout=300s

  # 部署到Production（手动触发）
  deploy-production:
    runs-on: ubuntu-latest
    needs: deploy-staging
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    environment:
      name: production
      url: https://example.com
    steps:
      - name: Deploy to Production
        run: |
          echo "Deploying to production..."
```

---

## 四、Docker镜像优化

### 4.1 多阶段构建

```dockerfile
# 构建阶段
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# 运行阶段
FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./
USER node
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

### 4.2 构建缓存

```yaml
# GitHub Actions 构建缓存
- uses: actions/cache@v3
  with:
    path: |
      ~/.npm
      ~/.cache
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-npm-
```

---

## 五、部署策略

### 5.1 蓝绿部署

```
┌─────────────────────────────────────────────────────────┐
│                    蓝绿部署                               │
│                                                          │
│   Load Balancer                                         │
│        │                                                │
│        ▼                                                │
│   ┌─────────┐     ┌─────────┐                           │
│   │ Blue v1 │ ←── │ Green v2│  (新版本)                 │
│   │  100%   │     │   0%    │                           │
│   └─────────┘     └─────────┘                           │
│                                                          │
│   切换后:                                               │
│   ┌─────────┐     ┌─────────┐                           │
│   │ Blue v1 │     │ Green v2│  (新版本)                │
│   │   0%    │ ←── │  100%   │                           │
│   └─────────┘     └─────────┘                           │
└─────────────────────────────────────────────────────────┘
```

### 5.2 金丝雀发布

```yaml
# Kubernetes金丝雀部署
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-v1
spec:
  replicas: 10
  selector:
    matchLabels:
      app: myapp
      version: v1
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-v2
spec:
  replicas: 2  # 金丝雀：20%流量
  selector:
    matchLabels:
      app: myapp
      version: v2
```

---

## 六、工具对比

| 工具 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| **Jenkins** | 高度可定制、开源免费 | 配置复杂、维护成本高 | 大型企业、自定义流程 |
| **GitHub Actions** | 与GitHub深度集成、易用 | 只能用于GitHub | 开源项目、GitHub用户 |
| **GitLab CI** | 集成在GitLab中、易配置 | 与GitLab绑定 | 使用GitLab的团队 |
| **ArgoCD** | GitOps原生支持、K8s集成 | 学习曲线陡峭 | 云原生应用 |

---

## 总结

CI/CD的核心价值：

1. **快速迭代** - 从几天到几分钟的部署周期
2. **质量保障** - 自动化测试、安全扫描
3. **可追溯** - 每次部署都有记录
4. **回滚快速** - 一键回滚到任意版本

**我的思考：**

很多团队做CI/CD容易陷入几个误区：

1. **过度工程** - 还没开始敏捷就搞一堆审批流程
2. **忽视测试** - 只有构建没有测试的CI是假的CI
3. **没有监控** - 部署成功不等于运行正常

我的建议：**从小处做起，先自动化构建和测试，再逐步完善部署流程**。

---

## 扩展阅读

- [GitOps实践-ArgoCD](/blog/argocd-gitops)
- [Docker完全指南](/blog/docker-complete-guide)
- [Kubernetes生产部署](/blog/kubernetes-complete-guide)

---

**有问题评论区见，点赞 👍 支持一下！**