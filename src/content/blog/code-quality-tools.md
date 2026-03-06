---
title: '前端代码质量指南：ESLint + Prettier + Husky'
description: '代码质量工具：ESLint配置、Prettier格式化、Git Hooks自动化'
pubDate: '2024-02-05'
tags: ['工程化']
---

# 前端代码质量指南

## 场景引入

"这个代码格式怎么这么乱！"
"提交前又要检查一遍！"
"团队代码风格不统一！"

用好工具，让这些问题不再是问题。

---

## 一、ESLint配置

### 1.1 安装

```bash
npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

### 1.2 .eslintrc.js

```javascript
module.exports = {
  root: true,
  env: {
    browser: true,
    es2021: true,
    node: true
  },
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended'
  ],
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaVersion: 'latest',
    sourceType: 'module'
  },
  rules: {
    '@typescript-eslint/no-unused-vars': 'error',
    '@typescript-eslint/no-explicit-any': 'warn',
    'no-console': 'warn'
  }
};
```

---

## 二、Prettier配置

### 2.1 安装

```bash
npm install -D prettier eslint-config-prettier eslint-plugin-prettier
```

### 2.2 .prettierrc

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 80
}
```

---

## 三、Husky Git Hooks

### 3.1 安装

```bash
npm install -D husky lint-staged
npx husky install
```

### 3.2 配置

```json
// package.json
{
  "lint-staged": {
    "*.{js,ts,tsx}": ["eslint --fix", "prettier --write"]
  }
}
```

```bash
# 添加pre-commit hook
npx husky add .husky/pre-commit "npx lint-staged"
```

---

## 总结

工具配置好，代码质量有保障！

**有问题评论区见！点赞 👍**