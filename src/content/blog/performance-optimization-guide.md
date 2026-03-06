---
title: '性能优化完全指南：让应用飞起来'
description: '前端性能优化：加载优化、渲染优化、网络优化、缓存策略、Core Web Vitals'
pubDate: '2024-02-01'
tags: ['性能']
---

# 性能优化完全指南：让应用飞起来

## 场景引入

"首屏加载要5秒？怎么优化？"
"用户说页面卡顿，怎么排查？"
"LCP、CLS、FID都是什么？"
"怎么做性能监控？"

性能直接影响用户体验和业务转化。Google的研究表明，**加载时间每增加1秒，转化率下降7%**。

本文将全面讲解性能优化技巧。

---

## 一、Core Web Vitals

### 1.1 三大指标

```
┌─────────────────────────────────────────────────────────┐
│                 Core Web Vitals                          │
│                                                          │
│  LCP (最大内容绘制)                                       │
│  ──────────────                                         │
│  页面主要内容加载时间                                      │
│  目标: < 2.5秒                                          │
│                                                          │
│  FID (首次输入延迟)                                       │
│  ──────────────                                         │
│  首次交互响应时间                                         │
│  目标: < 100毫秒                                         │
│                                                          │
│  CLS (累积布局偏移)                                       │
│  ──────────────                                         │
│  页面视觉稳定性                                           │
│  目标: < 0.1                                            │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 1.2 优化LCP

```javascript
// 1. 优化服务器响应时间
// 使用CDN、缓存、SSR

// 2. 优化资源加载
// 预加载关键资源
<link rel="preload" href="critical.css" as="style">
<link rel="preload" href="main.js" as="script">

// 3. 使用content-visibility
.lazy-content {
  content-visibility: auto;
  contain-intrinsic-size: 1000px;
}
```

### 3. 优化CLS

```css
/* 1. 为图片/视频指定尺寸 */
img, video {
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
}

/* 2. 字体加载优化 */
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: swap;
}

/* 3. 动态内容预留空间 */
.ad-container {
  min-height: 250px;
}
```

---

## 二、资源优化

### 2.1 图片优化

```html
<!-- 现代格式 -->
<img src="image.avif" alt="描述">
<img src="image.webp" alt="描述">

<!-- 响应式图片 -->
<img 
  srcset="img-320.jpg 320w,
          img-640.jpg 640w,
          img-1024.jpg 1024w"
  sizes="(max-width: 640px) 100vw, 640px"
  src="img-640.jpg"
  alt="描述">

<!-- 懒加载 -->
<img loading="lazy" src="image.jpg" alt="描述">

<!-- 优先加载首屏图片 -->
<img fetchpriority="high" src="hero.jpg" alt="描述">
```

### 2.2 代码分割

```javascript
// Webpack代码分割
// webpack.config.js
module.exports = {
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
          priority: -10
        }
      }
    }
  }
};

// React Lazy
const HeavyComponent = React.lazy(() => import('./HeavyComponent'));
```

### 2.3 压缩

```javascript
// Gzip压缩
// nginx.conf
gzip on;
gzip_types text/plain application/javascript text/css;

// Brotli压缩（比Gzip小20%）
gzip on;
gzip_types text/plain application/javascript text/css;
```

---

## 三、渲染优化

### 3.1 React优化

```jsx
// 1. React.memo
const UserCard = React.memo(({ user }) => {
  return <div>{user.name}</div>;
});

// 2. useMemo
const ExpensiveComponent = ({ data }) => {
  const processed = useMemo(() => {
    return data.map(item => transform(item));
  }, [data]);
  
  return <div>{processed}</div>;
};

// 3. useCallback
const handleClick = useCallback((id) => {
  console.log(id);
}, []);
```

### 3.2 虚拟列表

```jsx
import { FixedSizeList } from 'react-window';

const List = ({ items }) => (
  <FixedSizeList
    height={400}
    width="100%"
    itemCount={items.length}
    itemSize={50}
  >
    {({ index, style }) => (
      <div style={style}>
        {items[index].name}
      </div>
    )}
  </FixedSizeList>
);
```

---

## 四、网络优化

### 4.1 DNS预解析

```html
<!-- DNS预解析 -->
<link rel="dns-prefetch" href="//cdn.example.com">

<!-- 预连接 -->
<link rel="preconnect" href="https://api.example.com">

<!-- 预加载 -->
<link rel="preload" href="/fonts/main.woff2" as="font" crossorigin>
```

### 4.2 HTTP/2多路复用

```nginx
# 启用HTTP/2
server {
    listen 443 ssl http2;
    
    # HTTP/2优化
    http2_max_concurrent_streams 128;
    http2_idle_timeout 3m;
}
```

### 4.3 Service Worker缓存

```javascript
// sw.js
const CACHE_NAME = 'v1';
const urlsToCache = [
  '/',
  '/index.html',
  '/styles/main.css',
  '/scripts/main.js'
];

self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => cache.addAll(urlsToCache))
  );
});

self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request)
      .then(response => {
        return response || fetch(event.request);
      })
  );
});
```

---

## 五、监控与分析

### 5.1 Web Vitals

```javascript
import { getCLS, getFID, getLCP } from 'web-vitals';

function sendToAnalytics({ name, delta, id }) {
  console.log(name, delta, id);
  // 发送到分析服务
}

getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getLCP(sendToAnalytics);
```

### 5.2 Performance API

```javascript
// 页面性能监控
const perfData = performance.getEntriesByType('navigation')[0];

console.log({
  DNS: perfData.domainLookupEnd - perfData.domainLookupStart,
  TCP: perfData.connectEnd - perfData.connectStart,
  SSL: perfData.secureConnectionStart > 0 
    ? perfData.connectEnd - perfData.secureConnectionStart : 0,
  TTFB: perfData.responseStart - perfData.requestStart,
  下载: perfData.responseEnd - perfData.responseStart,
  总计: perfData.loadEventEnd - perfData.startTime
});
```

### 5.3 Lighthouse

```bash
# CLI使用
npm install -g lighthouse

lighthouse https://example.com --view

# CI集成
npm install @lhci/cli

# lighthouserc.js
module.exports = {
  ci: {
    collect: { url: ['https://example.com'] },
    assert: {
      assertions: {
        'categories:performance': ['warn', { minScore: 0.5 }]
      }
    }
  }
};
```

---

## 六、实战优化清单

| 优化点 | 方案 | 效果 |
|--------|------|------|
| **首屏加载** | SSR/SSG + 懒加载 | -50% |
| **图片** | WebP + 响应式 + 懒加载 | -60% |
| **JS代码** | Tree shaking + 代码分割 | -40% |
| **CSS** | 提取关键CSS | -30% |
| **缓存** | Service Worker | -70% |
| **CDN** | 静态资源CDN | -50% |

---

## 总结

| 指标 | 目标 | 优化方法 |
|------|------|----------|
| **LCP** | <2.5s | CDN、预加载、SSR |
| **FID** | <100ms | 代码分割、减少JS |
| **CLS** | <0.1 | 尺寸预留、字体优化 |

**我的思考：**

性能优化建议：

1. **先测量** - 用Lighthouse/Performance分析
2. **抓重点** - 优化影响最大的
3. **持续监控** - 防止性能退化
4. **用户体验** - 加载快还要交互流畅

---

## 扩展阅读

- [Chrome DevTools](/blog/chrome-devtools-complete-guide)
- [前端内存泄漏](/blog/memory-leak-debugging)
- [CDN优化](/blog/cdn-optimization)

---

**有问题评论区见！点赞 👍**