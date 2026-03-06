---
title: 'PWA完全指南：让Web像App'
description: 'PWA完全指南：Service Worker、Manifest、离线体验、推送通知'
pubDate: '2024-02-11'
tags: ['框架']
---

# PWA完全指南

## 场景引入

"Web应用能像App一样吗？"
"能离线使用吗？"
"能发送推送通知吗？"

**PWA (Progressive Web App)** 让Web应用拥有原生App体验。

---

## 一、核心特性

| 特性 | 说明 |
|------|------|
| **可安装** | 可添加到主屏幕 |
| **离线可用** | Service Worker缓存 |
| **推送通知** | 消息推送 |
| **快速加载** | 缓存优先 |

---

## 二、Service Worker

### 2.1 注册

```javascript
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js')
    .then(reg => console.log('SW registered'))
    .catch(err => console.log('SW failed'));
}
```

### 2.2 缓存策略

```javascript
// 缓存优先
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request)
      .then(response => response || fetch(event.request))
  );
});
```

---

## 三、Web App Manifest

```json
{
  "name": "我的应用",
  "short_name": "应用",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#000000",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    }
  ]
}
```

---

## 总结

PWA让Web更强大！

**有问题评论区见！点赞 👍**