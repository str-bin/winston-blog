---
title: 'Vite完全指南：下一代构建工具'
description: 'Vite完全指南：快速启动、热更新、生产构建、插件'
pubDate: '2024-02-16'
tags: ['工程化']
---

# Vite完全指南

## 场景引入

"Webpack启动怎么这么慢！"
"热更新怎么卡卡的？"
"有没有更快的构建工具？"

**Vite** 就是答案！

---

## 一、Vite vs Webpack

| 特性 | Vite | Webpack |
|------|------|---------|
| 开发启动 | <1s | 30s+ |
| 热更新 | 即时 | 慢 |
| 打包 | ESM | CommonJS |
| 配置 | 简单 | 复杂 |

---

## 二、快速开始

```bash
# 创建项目
npm create vite@latest my-app -- --template react

# 安装依赖
cd my-app
npm install

# 启动开发
npm run dev

# 生产构建
npm run build
```

---

## 三、配置示例

### 3.1 vite.config.js

```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    proxy: {
      '/api': 'http://localhost:8080'
    }
  },
  build: {
    outDir: 'dist',
    sourcemap: true
  }
});
```

---

## 四、特性

- **ESM** - 原生ES模块
- **HMR** - 热模块替换
- **CSS** - 原生CSS支持
- **预构建** - 自动依赖优化

---

## 总结

Vite让开发更快！

**有问题评论区见！点赞 👍**