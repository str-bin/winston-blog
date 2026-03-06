---
title: '前端性能优化核心指标与实战'
description: '深入理解 Core Web Vitals 核心指标，掌握 LCP、FID、CLS、TTI 等性能指标优化技巧'
pubDate: '2024-01-20T00:00:00Z'
tags: ['性能']
---

# 前端性能优化核心指标与实战

性能是用户体验的关键因素。Google 推出的 Core Web Vitals 为我们提供了量化用户体验的标准。

## Core Web Vitals 概览

| 指标 | 含义 | 良好 | 需改进 | 差 |
|------|------|------|--------|------|
| LCP | 最大内容绘制 | < 2.5s | 2.5-4s | > 4s |
| FID | 首次输入延迟 | < 100ms | 100-300ms | > 300ms |
| CLS | 累积布局偏移 | < 0.1 | 0.1-0.25 | > 0.25 |
| TTI | 可交互时间 | < 3.8s | 3.8-7.3s | > 7.3s |
| TBT | 总阻塞时间 | < 200ms | 200-600ms | > 600ms |

## LCP（Largest Contentful Paint）

### 什么是 LCP

LCP 测量视口内最大内容元素的渲染时间。通常是最大的图片、视频或大块文本。

### 优化策略

```javascript
// 1. 优化服务器响应时间
// 使用 CDN
const express = require('express');
const compression = require('compression');

const app = express();

// 启用 Gzip 压缩
app.use(compression());

// 静态资源使用 CDN
app.use('/static', express.static('public', {
  maxAge: '1y',
  etag: false
}));

// 缓存策略
app.use((req, res, next) => {
  // 静态资源长期缓存
  if (req.url.match(/\.(js|css|png|jpg|woff2)$/)) {
    res.setHeader('Cache-Control', 'public, max-age=31536000');
  }
  next();
});
```

```html
<!-- 2. 优化 CSS -->
<!-- 内联关键 CSS -->
<head>
  <style>
    /* 首屏关键样式 */
    .header { background: #fff; }
    .hero { min-height: 100vh; }
    /* ... */
  </style>
  <!-- 异步加载非关键样式 -->
  <link rel="preload" href="/styles non-critical.css" as="style" 
        onload="this.onload=null;this.rel='stylesheet'">
</head>
```

```html
<!-- 3. 优化图片 -->
<!-- 使用现代图片格式 -->
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="描述" loading="eager" width="800" height="600">
</picture>

<!-- 延迟加载图片 -->
<img src="photo.jpg" loading="lazy" alt="描述">

<!-- 预加载 LCP 图片 -->
<link rel="preload" as="image" href="hero-image.webp">
```

```css
/* 4. CSS 优化 */
.hero {
  /* 避免使用字体导致的内容闪烁 */
  font-display: swap;
  
  /* 指定宽高避免布局偏移 */
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
  
  /* 使用 GPU 加速 */
  will-change: transform;
}

/* 使用 content-visibility 跳过离屏内容 */
.card {
  content-visibility: auto;
  contain-intrinsic-size: 200px;
}
```

```javascript
// 5. JavaScript 优化
// 减少 JS 阻塞

// 使用 defer 或 async
// <script src="app.js" defer></script>

// 代码分割
const { merge } = require('webpack-merge');

module.exports = {
  // 动态导入
  output: {
    chunkFilename: '[name].[contenthash].js'
  },
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all'
        },
        common: {
          minChunks: 2,
          priority: -10,
          reuseExistingChunk: true
        }
      }
    }
  }
};
```

## FID（First Input Delay）

### 什么是 FID

FID 测量从用户首次交互（点击、输入）到浏览器能够响应该交互的时间。

### 优化策略

```javascript
// 1. 分解长任务
function processLargeTask() {
  // 原始代码 - 可能阻塞主线程
  const data = fetchData();
  processData(data);
  updateUI(data);
  
  // 优化后 - 使用 requestIdleCallback
  function doWork(deadline) {
    while (workQueue.length > 0) {
      if (deadline.timeRemaining() < 1) {
        // 时间不足，暂停并安排下一帧
        requestIdleCallback(doWork);
        return;
      }
      const item = workQueue.shift();
      processItem(item);
    }
  }
  
  requestIdleCallback(doWork);
}

// 2. 使用 Web Worker 处理计算密集任务
const workerCode = `
  self.onmessage = function(e) {
    const result = heavyComputation(e.data);
    self.postMessage(result);
  };
  
  function heavyComputation(data) {
    // 耗时计算
    return data.map(item => item * 2);
  }
`;

const blob = new Blob([workerCode], { type: 'application/javascript' });
const worker = new Worker(URL.createObjectURL(blob));

worker.postMessage(largeArray);
worker.onmessage = (e) => {
  console.log('Result:', e.data);
};
```

```javascript
// 3. 延迟非关键 JS
// React 中的延迟加载
import { lazy, Suspense } from 'react';

const HeavyComponent = lazy(() => import('./HeavyComponent'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <HeavyComponent />
    </Suspense>
  );
}

// Vue 中的异步组件
const AsyncComponent = () => import('./AsyncComponent.vue');
```

```css
/* 4. CSS 动画优化 */
/* 使用 transform 和 opacity */
.optimized-animation {
  /* 触发 GPU 加速 */
  transform: translateZ(0);
  will-change: transform, opacity;
  
  /* 避免更改影响布局的属性 */
  /* ❌ 避免: width, height, margin, top, left */
  /* ✅ 使用: transform, opacity */
}

/* 动画优化示例 */
@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.slide-in {
  animation: slideIn 0.3s ease-out;
}
```

## CLS（Cumulative Layout Shift）

### 什么是 CLS

CLS 测量页面视觉稳定性，计算视口内可见元素的布局偏移量。

### 优化策略

```html
<!-- 1. 为图片和视频指定尺寸 -->
<img 
  src="photo.jpg" 
  width="800" 
  height="600" 
  alt="描述"
>

<!-- 或使用 aspect-ratio -->
.responsive-image {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
}

<!-- 2. 预留广告位 -->
.ad-slot {
  min-height: 250px;
  background: #f0f0f0;
}

<!-- 3. 字体加载优化 -->
<style>
  @font-face {
    font-family: 'CustomFont';
    src: url('/fonts/custom.woff2') format('woff2');
    font-display: swap; /* 切换字体 */
  }
  
  /* 或使用 font-display: optional */
  @font-face {
    font-family: 'OptionalFont';
    src: url('/fonts/optional.woff2') format('woff2');
    font-display: optional; /* 立即显示或不使用 */
  }
</style>

<!-- 预加载字体 -->
<link rel="preload" href="/fonts/custom.woff2" as="font" type="font/woff2" crossorigin>
```

```css
/* 4. 避免插入内容导致布局偏移 */
/* ❌ 避免 */
.ad-container {
  /* 没有指定高度 */
}

.container::before {
  content: attr(data-count);
  /* 内容动态添加 */
}

/* ✅ 使用 */
.ad-container {
  min-height: 250px;
  /* 或固定高度 */
  height: 250px;
}

.container::before {
  content: "0"; /* 默认值 */
  display: inline-block;
  min-width: 1ch;
}
```

```javascript
// 5. 动态内容加载时预留空间
// 聊天消息
function addMessage(message) {
  const container = document.getElementById('messages');
  
  // 方案1: 创建占位元素
  const placeholder = document.createElement('div');
  placeholder.className = 'message-skeleton';
  placeholder.style.height = '80px'; // 预估高度
  container.appendChild(placeholder);
  
  // 方案2: 使用 CSS contain
  .message {
    contain: content;
  }
  
  // 异步加载内容后替换
  fetchMessageContent(message.id).then(content => {
    placeholder.outerHTML = renderMessage(content);
  });
}
```

## 性能监控

### 使用 Performance API

```javascript
// 1. 测量 LCP
function measureLCP() {
  return new Promise((resolve) => {
    new PerformanceObserver((entryList) => {
      const entries = entryList.getEntries();
      const lastEntry = entries[entries.length - 1];
      resolve(lastEntry.renderTime || lastEntry.loadTime);
    }).observe({ type: 'largest-contentful-paint', buffered: true });
  });
}

// 2. 测量 FID
function measureFID() {
  return new Promise((resolve) => {
    new PerformanceObserver((entryList) => {
      const firstEntry = entryList.getEntries()[0];
      resolve(firstEntry.processingStart - firstEntry.startTime);
    }).observe({ type: 'first-input', buffered: true });
  });
}

// 3. 测量 CLS
function measureCLS() {
  let clsValue = 0;
  
  new PerformanceObserver((entryList) => {
    for (const entry of entryList.getEntries()) {
      if (!entry.hadRecentInput) {
        clsValue += entry.value;
      }
    }
  }).observe({ type: 'layout-shift', buffered: true });
  
  return clsValue;
}

// 4. 综合报告
async function reportWebVitals() {
  const [lcp, fid, cls] = await Promise.all([
    measureLCP(),
    measureFID(),
    measureCLS()
  ]);
  
  console.log('Web Vitals:', { lcp, fid, cls });
  
  // 发送到分析服务
  sendToAnalytics({ lcp, fid, cls });
}
```

### 使用 Lighthouse

```bash
# 命令行运行 Lighthouse
npm install -g lighthouse

lighthouse https://example.com \
  --preset=desktop \
  --output=json \
  --output-path=./lighthouse-report.json
```

```javascript
// 集成到 CI/CD
const lighthouse = require('lighthouse');
const { chromeLauncher } = require('lighthouse/lighthouse-cli');

async function runLighthouse(url) {
  const chrome = await chromeLauncher.launch();
  const options = {
    logLevel: 'info',
    output: 'json',
    chromeFlags: ['--headless']
  };
  
  const runnerResult = await lighthouse(url, options, options);
  const { lhr } = runnerResult;
  
  console.log('Performance:', lhr.categories.performance.score);
  console.log('LCP:', lhr.audits['largest-contentful-paint'].displayValue);
  console.log('CLS:', lhr.audits['cumulative-layout-shift'].displayValue);
  
  await chrome.kill();
  
  return lhr;
}
```

## 总结

性能优化是一个持续的过程：

1. **LCP 优化**：减少服务器响应时间、优化 CSS、压缩图片、代码分割
2. **FID 优化**：分解长任务、使用 Web Worker、延迟非关键 JS
3. **CLS 优化**：预留空间、指定图片尺寸、优化字体加载

通过持续监控和优化，可以显著提升用户体验和 SEO 排名。
