---
title: 'CDN 原理与前端资源优化'
description: '深入理解 CDN 工作原理，学习如何利用 CDN 加速前端资源加载和优化性能'
pubDate: '2024-02-04T00:00:00Z'
tags: ['网络']
---

# CDN 原理与前端资源优化

CDN（Content Delivery Network）是提升前端性能的重要手段。

## CDN 原理

```javascript
// CDN 工作原理
// 1. 用户请求资源
// 2. DNS 解析到最近的 CDN 节点
// 3. CDN 节点检查缓存
// 4. 命中返回缓存，否则回源获取
// 5. 返回内容并缓存

// CDN 请求流程
const requestFlow = {
  1: '用户发起请求',
  2: '本地 DNS 解析',
  3: 'CNAME 到 CDN 智能 DNS',
  4: 'DNS 返回最近节点 IP',
  5: '请求到达 CDN 节点',
  6: '检查缓存 - 命中返回',
  7: '回源站获取资源',
  8: '缓存资源并返回'
};
```

## 静态资源优化

```javascript
// 1. 版本化文件名（hash）
// webpack 配置
{
  output: {
    filename: '[name].[contenthash].js',
    chunkFilename: '[name].[contenthash].chunk.js'
  }
}

// 2. 资源预加载
// HTML 中
<link rel="preload" href="/styles/main.css" as="style">
<link rel="preload" href="/js/app.js" as="script">
<link rel="preload" href="/fonts/font.woff2" as="font" crossorigin>

// 3. 预连接
<link rel="preconnect" href="https://cdn.example.com">
<link rel="dns-prefetch" href="https://cdn.example.com">
```

## 缓存策略

```javascript
// Cache-Control 配置
// 静态资源 - 长期缓存
Cache-Control: public, max-age=31536000, immutable

// API 响应 - 协商缓存
Cache-Control: no-cache

// 用户相关 - 不缓存
Cache-Control: no-store, must-revalidate

// 版本化资源
const version = 'v1.2.3';
const resourceUrl = `https://cdn.example.com/${version}/app.js`;

// Service Worker 缓存
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request)
      .then(response => {
        // 命中缓存
        if (response) {
          return response;
        }
        
        // 请求网络
        return fetch(event.request).then(response => {
          // 缓存新资源
          if (response.ok) {
            const clone = response.clone();
            caches.open('v1').then(cache => {
              cache.put(event.request, clone);
            });
          }
          return response;
        });
      })
  );
});
```
