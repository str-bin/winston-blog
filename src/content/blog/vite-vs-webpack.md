---
title: '从 Webpack 到 Vite：构建工具演进史'
description: '深入理解构建工具的演进，从 Webpack 到 Vite，掌握现代前端构建的核心原理。'
pubDate: '2024-01-30'
tags: ['工程化']
---

> "Webpack 配置太复杂了！"  
> "换 Vite 吧，快！"

Vite 真的比 Webpack 快吗？快在哪？这篇文章告诉你。

## 1. Webpack 原理

### 1.1 核心概念

```javascript
// webpack.config.js
module.exports = {
  entry: './src/index.js',  // 入口
  output: {
    filename: 'bundle.js',     // 输出
    path: __dirname + '/dist'
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        use: 'babel-loader'  // 转译
      },
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader']  // CSS 处理
      },
      {
        test: /\.(png|jpg)$/,
        type: 'asset/resource'  // 图片
      }
    ]
  },
  plugins: [
    new HtmlWebpackPlugin()  // 插件
  ]
};
```

### 1.2 构建流程

```
入口文件 → 依赖分析 → 模块解析 → 
生成 AST → 转换处理 → 代码生成 → 
chunk → bundle
```

### 1.3 HMR 原理

```javascript
// 文件变化 → Webpack 重新编译 → 
// WebSocket 通知 → 浏览器 reload 
// → 删除旧模块 → 加载新模块
```

> **我的理解**：Webpack 就像**打包机**——把所有资源（JS、CSS、图片）都扔进去，出来一个巨大的 bundle.js。

---

## 2. Webpack 的问题

### 2.1 冷启动慢

```javascript
// 1000 个模块的项目
// 每次启动都要：
// 1. 从入口开始
// 2. 递归解析所有依赖
// 3. 每个文件都过一遍 loader
// 4. 生成完整的 bundle

// 结果：启动 30 秒起步
```

### 2.2 热更新慢

```javascript
// 修改一个文件：
// 1. 重新编译整个 bundle
// 2. 重新生成完整的 chunk
// 3. 整个页面 reload
// （虽然 HMR 只更新模块，但还是慢）
```

### 2.3 配置复杂

```javascript
// Webpack 配置就是一门学问
module.exports = {
  //  entry、output、mode、devtool...
  //  module.rules、module.plugins...
  //  optimization、resolve、externals...
  //  performance、cache、stats...
  
  //  而且很多配置项互相影响
};
```

---

## 3. Vite 的革新

### 3.1 开发时不用打包

```
Webpack:  入口 → 解析所有模块 → 打包 → 提供服务

Vite:    启动开发服务器 → 浏览器请求 → 
         按需编译 → 返回模块
```

**核心思路**：开发时不打包，用 **ES Module** 直接运行！

### 3.2 生产用 Rollup

```javascript
// vite.config.js
export default defineConfig({
  build: {
    // 生产构建用 Rollup
    rollupOptions: {
      // 打包配置
    }
  }
});
```

### 3.3 HMR 基于 ESM

```javascript
// Vite 的 HMR：
// 1. 文件变化
// 2. 精准找到依赖它的模块
// 3. 只重新加载变化的部分
// 4. 不刷新页面！

// 原理：ESM 模块是有 ID 的，可以精确更新
import { hot } from 'virtual:module';
hot.accept();
```

---

## 4. 性能对比

### 4.1 启动时间

```
Webpack (1000 模块): 30s+
Vite:                    <1s
```

### 4.2 热更新时间

```
Webpack: ~500ms
Vite:   ~10ms
```

### 4.3 为什么快？

```javascript
// 1. 不打包，启动快
//    Webpack:  O(n) 全部解析
//    Vite:    O(1) 只启动服务器

// 2. 按需加载
//    只请求用到的模块

// 3. 用 esbuild 预处理
//    比 Babel 快 10-100 倍
```

---

## 5. Vite 配置

### 5.1 基础配置

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
  plugins: [vue()],
  
  server: {
    port: 3000,
    proxy: {
      '/api': 'http://localhost:8080'
    }
  },
  
  build: {
    outDir: 'dist',
    minify: 'terser'
  }
});
```

### 5.2 环境变量

```javascript
// .env
VITE_APP_TITLE=My App
VITE_API_URL=/api

// 使用
console.log(import.meta.env.VITE_APP_TITLE);
```

---

## 6. 我的几点思考

1. **Vite 是未来** — 开发体验好太多，生态也在完善

2. **Webpack 不会死** — 复杂项目、Web 应用还是Webpack 更稳

3. **配置复杂度** — Vite 配置简单很多，对新手友好

4. **生产构建** — Vite 用 Rollup，和 Webpack 差不多

5. **选型建议** — 新项目用 Vite，老项目迁移要评估成本

---

## 总结

| 特性 | Webpack | Vite |
|------|---------|------|
| 启动 | 慢（打包） | 快（不打包） |
| HMR | 较慢 | 快（ESM） |
| 配置 | 复杂 | 简单 |
| 生产 | bundle | Rollup |
| 生态 | 丰富 | 成长中 |

> 你会选 Webpack 还是 Vite？

---

有问题评论区见 👍