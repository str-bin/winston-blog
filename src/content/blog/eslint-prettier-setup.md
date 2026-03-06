---
title: '前端代码质量：ESLint 与 Prettier 集成'
description: '学习如何配置 ESLint 和 Prettier，建立统一的代码规范和自动修复机制'
pubDate: '2024-02-02T00:00:00Z'
tags: ['工程化']
---

# 前端代码质量：ESLint 与 Prettier 集成

代码质量工具是现代前端项目的必备配置。

## 安装配置

```bash
# 安装 ESLint
npm init @eslint/config

# 安装 Prettier
npm install -D prettier eslint-config-prettier eslint-plugin-prettier

# 或使用
npx eslint --init
```

```javascript
// .eslintrc.js
module.exports = {
    browser: true  env: {
,
    es2021: true,
    node: true
  },
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'plugin:@typescript-eslint/recommended',
    'prettier'
  ],
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaFeatures: {
      jsx: true
    },
    ecmaVersion: 'latest',
    sourceType: 'module'
  },
  plugins: [
    'react',
    '@typescript-eslint',
    'prettier'
  ],
  rules: {
    'prettier/prettier': 'error',
    'no-console': 'warn',
    'no-unused-vars': 'off',
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }]
  }
};
```

```json
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 80,
  "bracketSpacing": true,
  "arrowParens": "avoid",
  "endOfLine": "lf"
}
```

## Git Hooks 集成

```bash
# 安装 husky
npm install -D husky

# 初始化
npx husky install

# 添加 pre-commit hook
npx husky add .husky/pre-commit "npm run lint"
```

```json
// package.json
{
  "scripts": {
    "lint": "eslint src --fix",
    "format": "prettier --write src"
  }
}
```

## VS Code 配置

```json
// .vscode/settings.json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.tabSize": 2,
  "files.autoSave": "afterDelay",
  "files.eol": "\n"
}
```
