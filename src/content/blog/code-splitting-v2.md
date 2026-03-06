---
title: '前端代码分割完全指南：提升首屏性能'
description: '深入理解代码分割策略，掌握按需加载与性能优化。'
pubDate: '2024-02-20'
tags: ['工程化']
---

> "首屏加载太慢了！"  
> "试试代码分割？

这篇文章，帮你优化首屏性能。

## 1. 什么是代码分割？

### 1.1 整体打包 vs 代码分割

```
整体打包:
index.js (1MB)
├── Vue
├── React
├── Lodash
└── 业务代码

代码分割:
index.js (100KB)  ← 首屏只用这些
vue.js (80KB)  ← 按需加载
react.js (90KB) ← 按需加载
lodash.js (70KB) ← 按需加载
业务代码.js (200KB)
```

---

## 2. 代码分割策略

### 2.1 路由分割

```javascript
// React + React Router
const Home = lazy(() => import('./pages/Home'));
const About = lazy(() => import('./pages/About'));
const User = lazy(() => import('./pages/User'));

function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
      <Route path="/user/:id" element={<User />} />
    </Routes>
  );
}
```

### 2.2 组件分割

```javascript
// Vue
const HeavyChart = defineAsyncComponent(() => 
  import('./components/HeavyChart.vue')
);

// 或者
<template>
  <HeavyChart v-if="showChart" />
</template>

<script setup>
const showChart = ref(false);
</script>
```

---

## 3. 动态导入

### 3.1 import()

```javascript
// ❌ 静态导入 - 全部打包
import _ from 'lodash';

// ✅ 动态导入 - 按需加载
const _ = await import('lodash');
```

### 3.2 实际应用

```javascript
// 用户点击后再加载
button.addEventListener('click', async () => {
  const { format } = await import('date-fns');
  console.log(format(new Date(), 'yyyy-MM-dd'));
});

// 条件加载
if (isMobile) {
  const { MobileMenu } = await import('./MobileMenu.js');
}
```

---

## 4. 配置示例

### 4.1 Webpack

```javascript
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          priority: 10
        },
        common: {
          name: 'common',
          minChunks: 2,
          priority: 5
        }
      }
    }
  }
};
```

### 4.2 Vite

```javascript
// vite.config.js
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'vue-vendor': ['vue', 'vue-router'],
          'ui-vendor': ['element-plus']
        }
      }
    }
  }
});
```

---

## 5. 我的几点思考

1. **首屏要快** — 只加载首屏需要的代码

2. **合理分割** — 路由分割 + 公共库分割

3. **避免重复** — 用 webpack/vite 的自动分割

4. **Loading 体验** — 分割后要加 loading

5. **测试很重要** — 用 Lighthouse 看效果

---

## 总结

1. **代码分割** — 按需加载
2. **路由分割** — 路由懒加载
3. **组件分割** — 异步组件
4. **动态 import** — 条件加载

> 首屏性能决定用户留存。

---

有问题评论区见 👍