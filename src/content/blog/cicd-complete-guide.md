---
title: '前端工程化完全指南：从 CI/CD 到自动化部署'
description: '深入理解前端工程化体系，掌握 CI/CD 流程与自动化部署的最佳实践。'
pubDate: '2024-01-26'
tags: ['工程化']
---

> "每次发布都要手动打包、上传、部署？"  
> "代码改完还要等人去部署？"

是时候建立前端工程化了。

## 1. 什么是前端工程化？

### 1.1 核心目标

```javascript
// 工程化要解决的问题：
// 1. 代码质量 - ESLint、Prettier
// 2. 测试 - Jest、Cypress
// 3. 构建 - Webpack、Vite
// 4. 部署 - CI/CD
// 5. 监控 - Sentry
```

> **我的理解**：工程化就是**让前端像后端一样专业**——有流程、有规范、可自动化。

---

## 2. CI/CD 流程

### 2.1 完整流程图

```
开发 → Git Push → CI 自动构建 → 测试 → 
CD 自动部署 → 生产环境
  │         │         │        │
  │         │         │        └─────── 自动
  │         │         └────────────── 自动
  │         └───────────────────── 自动
  └──────────────────────────────── Git
```

### 2.2 GitHub Actions 示例

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install Dependencies
        run: npm ci
      
      - name: Lint
        run: npm run lint
      
      - name: Test
        run: npm run test
      
      - name: Build
        run: npm run build
```

### 2.3 自动部署

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build
        run: npm run build
      
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
```

---

## 3. 质量保障

### 3.1 ESLint + Prettier

```javascript
// .eslintrc.js
module.exports = {
  extends: [
    'eslint:recommended',
    'plugin:vue/vue3-recommended',
    'prettier'
  ],
  rules: {
    'no-console': 'warn',
    'vue/multi-word-component-names': 'off'
  }
};
```

```json
// .prettierrc
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "es5",
  "printWidth": 100
}
```

### 3.2 Git Hooks

```javascript
// package.json
{
  "husky": {
    "hooks": {
      "pre-commit": "npm run lint",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
    }
  }
}
```

---

## 4. 自动化测试

### 4.1 单元测试

```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  collectCoverageFrom: [
    'src/**/*.{js,vue}',
    '!src/main.js'
  ],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1'
  }
};
```

```javascript
// example.test.js
test('adds 1 + 2 to equal 3', () => {
  expect(1 + 2).toBe(3);
});
```

### 4.2 E2E 测试

```javascript
// cypress/integration/login.spec.js
describe('Login', () => {
  it('should login successfully', () => {
    cy.visit('/login');
    cy.get('[data-testid=email]').type('test@example.com');
    cy.get('[data-testid=password]').type('password');
    cy.get('[data-testid=submit]').click();
    cy.url().should('include', '/dashboard');
  });
});
```

---

## 5. 部署平台

### 5.1 Vercel

```bash
# 安装
npm i -g vercel

# 部署
vercel

# 生产部署
vercel --prod
```

### 5.2 Netlify

```yaml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

---

## 6. 我的几点思考

1. **从小做起** — 刚开始可以只加 ESLint + Prettier，逐步增加

2. **CI 比 CD 重要** — 先保证代码质量，再谈自动化部署

3. **测试覆盖率不是越高越好** — 80% 够用了，重点测核心逻辑

4. **部署频率** — 小的、快的部署比大的、慢的部署更安全

5. **回滚机制** — 每次部署都要能快速回滚

---

## 总结

1. **CI/CD** — 自动化构建、测试、部署
2. **质量保障** — ESLint、Prettier、测试
3. **Git Hooks** — 自动化流程
4. **部署平台** — Vercel、Netlify

> 工程化就是让重复的事情自动化，专业的事情流程化。

---

有问题评论区见 👍