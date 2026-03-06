---
title: '浏览器缓存机制完全指南'
description: '深入理解浏览器缓存策略，包括强缓存、协商缓存、Service Worker 缓存和 IndexedDB'
pubDate: '2024-02-05T00:00:00Z'
tags: ['性能', '网络']
---

# 浏览器缓存机制完全指南

缓存是前端性能优化的核心手段之一。合理使用缓存可以大幅减少网络请求，提升用户体验，降低服务器负载。本文将全面介绍浏览器的各种缓存机制。

## 缓存类型概览

```
浏览器缓存
├── HTTP 缓存
│   ├── 强缓存
│   │   ├── Expires
│   │   └── Cache-Control
│   └── 协商缓存
│       ├── Last-Modified / If-Modified-Since
│       └── ETag / If-None-Match
├── 内存缓存 (Memory Cache)
├── 磁盘缓存 (Disk Cache)
├── Service Worker 缓存
│   ├── Cache API
│   └── 离线缓存
└── IndexedDB / LocalStorage / SessionStorage
```

## HTTP 缓存

### 强缓存

强缓存允许浏览器直接从本地缓存中获取资源，无需向服务器发起请求。

```javascript
// 服务器响应头示例
const responseHeaders = {
    // 方式一：Expires - 绝对时间
    'Expires': 'Wed, 21 Oct 2025 07:28:00 GMT',
    
    // 方式二：Cache-Control - 相对时间（推荐）
    'Cache-Control': 'max-age=3600, public',
    
    // 多个指令组合
    'Cache-Control': 'public, max-age=31536000, immutable'
};
```

### Cache-Control 指令详解

```javascript
// 常用指令
const cacheControlDirectives = {
    // 缓存时间
    'max-age=3600': '缓存有效期为 3600 秒',
    
    // 缓存位置
    'public': '可以被 CDN 和浏览器缓存',
    'private': '只能被浏览器缓存',
    'no-store': '不缓存任何内容',
    'no-cache': '需要协商缓存验证',
    
    // 重新验证
    'must-revalidate': '缓存过期后必须验证',
    'proxy-revalidate': '代理缓存过期后必须验证',
    
    // 特殊功能
    'immutable': '内容不会改变，无需验证',
    'stale-while-revalidate': '允许返回过期缓存同时后台更新'
};

// 实际应用
const cacheStrategies = {
    // 静态资源：长期缓存
    staticAssets: 'Cache-Control: public, max-age=31536000, immutable',
    
    // API 响应：短期或协商缓存
    apiResponse: 'Cache-Control: no-cache, max-age=0',
    
    // HTML 页面：每次验证
    htmlPage: 'Cache-Control: no-cache, must-revalidate',
    
    // 用户私有数据
    userData: 'Cache-Control: private, max-age=3600'
};
```

### 协商缓存

当强缓存过期或不存在时，浏览器会向服务器发起请求，通过协商决定是否使用缓存。

```javascript
// 第一次请求响应头
const firstResponse = {
    'Last-Modified': 'Wed, 21 Oct 2024 07:28:00 GMT',
    'ETag': 'abc123',
    'Content-Length': '1024'
};

// 后续请求 - 使用 Last-Modified
const subsequentRequest1 = {
    'If-Modified-Since': 'Wed, 21 Oct 2024 07:28:00 GMT'
};

// 后续请求 - 使用 ETag（推荐）
const subsequentRequest2 = {
    'If-None-Match': 'abc123'
};

// 服务器响应 - 304 Not Modified
const notModifiedResponse = {
    'Status': '304 Not Modified',
    'Cache-Control': 'public, max-age=3600',
    'ETag': 'abc123'
};
```

### ETag vs Last-Modified

```javascript
// 对比
const comparison = {
    etag: {
        advantages: [
            '精确到秒级，无法识别秒级以下的变化',
            '分布式系统中更可靠',
            '可以自定义 ETag 值',
            '支持强验证和弱验证'
        ],
        example: 'ETag: "abc123" 或 ETag: W/"abc123"'
    },
    lastModified: {
        advantages: [
            '简单易用',
            'HTTP 1.0 就支持',
            '有时区概念'
        ],
        disadvantages: [
            '只精确到秒',
            '时间可能被修改'
        ]
    }
};

// Node.js 服务器实现
const express = require('express');
const fs = require('fs');
const crypto = require('crypto');

app.get('/resource', (req, res) => {
    const filePath = './public/resource.js';
    const stat = fs.statSync(filePath);
    
    // 生成 ETag
    const etag = crypto
        .createHash('md5')
        .update(stat.mtime.getTime() + ')
        .digest('hex');
    
    // 检查 If-None-Match
    if (req.headers['if-none-match'] === etag) {
        return res.status(304).end();
    }
    
    // 检查 If-Modified-Since
    const ifModifiedSince = req.headers['if-modified-since'];
    if (ifModifiedSince) {
        const sinceDate = new Date(ifModifiedSince);
        if (stat.mtime <= sinceDate) {
            return res.status(304).end();
        }
    }
    
    // 返回完整内容
    res.set({
        'ETag': etag,
        'Last-Modified': stat.mtime.toUTCString(),
        'Cache-Control': 'public, max-age=3600'
    });
    
    res.send(fs.readFileSync(filePath));
});
```

## 浏览器缓存流程

### 完整缓存决策流程

```javascript
// 缓存决策流程
const cacheFlowchart = `
请求 → 检查缓存
      ↓
  有缓存？
  ├─ 否 → 发起网络请求
  │
  └─ 是 → 检查是否过期
           ├─ 已过期 → 发起协商请求
           │           ├─ 304 → 使用缓存，更新缓存时间
           │           └─ 200 → 下载新内容，更新缓存
           │
           └─ 未过期 → 直接使用缓存
`;

// JavaScript 实现缓存检查
async function getResource(url) {
    // 1. 检查内存缓存
    let cached = memoryCache.get(url);
    if (cached) {
        console.log('From memory cache');
        return cached;
    }
    
    // 2. 检查磁盘缓存
    cached = await cacheStorage.match(url);
    if (cached) {
        console.log('From disk cache');
        // 检查是否过期
        const response = cached.clone();
        const cacheControl = response.headers.get('Cache-Control');
        if (isFresh(cacheControl)) {
            return cached;
        }
    }
    
    // 3. 发起网络请求
    const networkResponse = await fetch(url);
    
    // 4. 根据缓存策略处理
    if (shouldCache(networkResponse)) {
        const cache = await caches.open('my-cache');
        cache.put(url, networkResponse.clone());
    }
    
    return networkResponse;
}
```

## Service Worker 缓存

### Cache API 使用

```javascript
// service-worker.js

// 安装阶段 - 预缓存
self.addEventListener('install', (event) => {
    event.waitUntil(
        caches.open('static-v1').then((cache) => {
            return cache.addAll([
                '/',
                '/index.html',
                '/styles.css',
                '/app.js',
                '/offline.html'
            ]);
        })
    );
});

// 拦截请求
self.addEventListener('fetch', (event) => {
    const { request } = event;
    const url = new URL(request.url);
    
    // API 请求 - 网络优先
    if (url.pathname.startsWith('/api/')) {
        event.respondWith(networkFirst(request));
        return;
    }
    
    // 静态资源 - 缓存优先
    if (request.destination === 'script' ||
        request.destination === 'style' ||
        request.destination === 'image') {
        event.respondWith(cacheFirst(request));
        return;
    }
    
    // 默认策略
    event.respondWith(staleWhileRevalidate(request));
});

// 缓存优先策略
async function cacheFirst(request) {
    const cached = await caches.match(request);
    if (cached) {
        return cached;
    }
    
    const response = await fetch(request);
    const cache = await caches.open('dynamic-v1');
    cache.put(request, response.clone());
    return response;
}

// 网络优先策略
async function networkFirst(request) {
    try {
        const response = await fetch(request);
        const cache = await caches.open('api-v1');
        cache.put(request, response.clone());
        return response;
    } catch (error) {
        const cached = await caches.match(request);
        return cached || new Response('Offline', { status: 503 });
    }
}

// Stale-While-Revalidate 策略
async function staleWhileRevalidate(request) {
    const cached = await caches.match(request);
    
    const fetchPromise = fetch(request).then((response) => {
        const cache = await caches.open('static-v1');
        cache.put(request, response.clone());
        return response;
    });
    
    return cached || fetchPromise;
});
```

### 前端调用 Service Worker

```javascript
// 注册 Service Worker
if ('serviceWorker' in navigator) {
    window.addEventListener('load', async () => {
        try {
            const registration = await navigator.serviceWorker.register('/sw.js');
            console.log('SW registered:', registration.scope);
        } catch (error) {
            console.error('SW registration failed:', error);
        }
    });
}

// 检查更新
navigator.serviceWorker.addEventListener('updatefound', () => {
    const newWorker = registration.installing;
    newWorker.addEventListener('statechange', () => {
        if (newWorker.state === 'installed' && navigator.serviceWorker.controller) {
            // 有新版本可用
            showUpdateNotification();
        }
    });
});

// 立即更新
async function updateSW() {
    const registration = await navigator.serviceWorker.getRegistration();
    if (registration) {
        await registration.update();
    }
}
```

## IndexedDB 本地存储

### 基本操作

```javascript
// 打开数据库
const request = indexedDB.open('MyAppDB', 1);

request.onerror = (event) => {
    console.error('Database error:', event.target.error);
};

request.onupgradeneeded = (event) => {
    const db = event.target.result;
    
    // 创建对象仓库
    if (!db.objectStoreNames.contains('users')) {
        const store = db.createObjectStore('users', { 
            keyPath: 'id', 
            autoIncrement: true 
        });
        
        // 创建索引
        store.createIndex('email', 'email', { unique: true });
        store.createIndex('name', 'name', { unique: false });
    }
};

// 增删改查
class UserStore {
    constructor() {
        this.db = null;
    }
    
    async init() {
        return new Promise((resolve, reject) => {
            const request = indexedDB.open('MyAppDB', 1);
            request.onsuccess = (e) => {
                this.db = e.target.result;
                resolve();
            };
            request.onerror = (e) => reject(e);
        });
    }
    
    async add(user) {
        return new Promise((resolve, reject) => {
            const tx = this.db.transaction('users', 'readwrite');
            const store = tx.objectStore('users');
            const request = store.add(user);
            request.onsuccess = () => resolve(request.result);
            request.onerror = () => reject(request.error);
        });
    }
    
    async get(id) {
        return new Promise((resolve, reject) => {
            const tx = this.db.transaction('users', 'readonly');
            const store = tx.objectStore('users');
            const request = store.get(id);
            request.onsuccess = () => resolve(request.result);
            request.onerror = () => reject(request.error);
        });
    }
    
    async getAll() {
        return new Promise((resolve, reject) => {
            const tx = this.db.transaction('users', 'readonly');
            const store = tx.objectStore('users');
            const request = store.getAll();
            request.onsuccess = () => resolve(request.result);
            request.onerror = () => reject(request.error);
        });
    }
    
    async update(user) {
        return new Promise((resolve, reject) => {
            const tx = this.db.transaction('users', 'readwrite');
            const store = tx.objectStore('users');
            const request = store.put(user);
            request.onsuccess = () => resolve(request.result);
            request.onerror = () => reject(request.error);
        });
    }
    
    async delete(id) {
        return new Promise((resolve, reject) => {
            const tx = this.db.transaction('users', 'readwrite');
            const store = tx.objectStore('users');
            const request = store.delete(id);
            request.onsuccess = () => resolve();
            request.onerror = () => reject(request.error);
        });
    }
}

// 使用示例
const userStore = new UserStore();
await userStore.init();

await userStore.add({ name: '张三', email: 'zhangsan@example.com' });
const users = await userStore.getAll();
```

## 缓存策略选择

### 不同资源的缓存策略

```javascript
// 推荐策略
const cacheStrategyGuide = {
    html: {
        strategy: 'no-cache / 协商缓存',
        reason: '需要及时更新',
        headers: 'Cache-Control: no-cache',
        example: '/index.html, /about.html'
    },
    
    static_js_css: {
        strategy: '长期缓存 + 哈希',
        reason: '代码改变时 URL 变化',
        headers: 'Cache-Control: public, max-age=31536000, immutable',
        example: '/static/app.abc123.js'
    },
    
    images: {
        strategy: '长期缓存',
        reason: '图片通常不经常变化',
        headers: 'Cache-Control: public, max-age=2592000',
        example: '/images/logo.png'
    },
    
    api: {
        strategy: '协商缓存 / 短缓存',
        reason: '数据可能经常变化',
        headers: 'Cache-Control: no-cache 或 max-age=60',
        example: '/api/users'
    },
    
    user_specific: {
        strategy: '私有缓存',
        reason: '用户私有数据',
        headers: 'Cache-Control: private, max-age=600',
        example: '/api/user/profile'
    }
};
```

### 实际应用示例

```javascript
// React 应用缓存配置示例
// vite.config.js
export default defineConfig({
    plugins: [
        new HtmlPlugin({
            minify: 'terser'
        })
    ],
    build: {
        rollupOptions: {
            output: {
                // 使用内容哈希作为文件名
                entryFileNames: 'assets/[name].[hash].js',
                chunkFileNames: 'assets/[name].[hash].js',
                assetFileNames: 'assets/[name].[hash].[ext]'
            }
        }
    }
});

// index.html 添加缓存控制
// <meta http-equiv="Cache-Control" content="no-cache">
```

## 缓存问题排查

### 常见缓存问题

```javascript
// 问题及解决方案
const cacheTroubleshooting = {
    '缓存未更新': {
        symptoms: '用户看到旧版本',
        solutions: [
            '使用内容哈希作为文件名',
            '添加版本号参数',
            '设置 Cache-Control: no-cache',
            '使用 Service Worker 更新'
        ]
    },
    
    '304 请求过多': {
        symptoms: '频繁的协商请求',
        solutions: [
            '增加 max-age 时间',
            '使用强缓存而非协商缓存',
            '使用 ETag 而非 Last-Modified'
        ]
    },
    
    '缓存太大': {
        symptoms: '磁盘空间不足',
        solutions: [
            '使用 Cache-API 设置存储配额',
            '定期清理过期缓存',
            '使用 stale-while-revalidate 策略'
        ]
    },
    
    '移动端缓存问题': {
        symptoms: 'iOS/Android 行为不同',
        solutions: [
            '明确设置所有 Cache-Control',
            'Service Worker 中处理不同平台',
            '测试不同设备的缓存行为'
        ]
    }
};
```

### 调试缓存

```javascript
// Chrome DevTools 调试
const devtoolsCacheDebug = {
    // Network 面板
    network: {
        'Size 列': '显示 from memory cache / from disk cache',
        'Timing 列': '显示各阶段时间',
        'Disable cache': '禁用缓存（仅 DevTools 打开时）'
    },
    
    // Application 面板
    application: {
        'Cache Storage': '查看 Service Worker 缓存',
        'Storage': '查看 IndexedDB / LocalStorage',
        'Clear storage': '清理所有缓存'
    },
    
    // Console
    console: {
        // 打印缓存状态
        checkCache: async () => {
            const cache = await caches.open('my-cache');
            const keys = await cache.keys();
            console.log('Cached items:', keys.length);
        }
    }
};

// 强制刷新
const forceRefresh = {
    'Cmd/Ctrl + Shift + R': '普通刷新',
    'Cmd/Ctrl + Shift + Delete': '打开清除缓存对话框',
    'DevTools > Network > Disable cache': '禁用缓存'
};
```

## 最佳实践总结

1. **静态资源使用长期缓存**：文件名包含哈希值
2. **HTML 使用协商缓存**：确保及时更新
3. **API 使用适当的缓存策略**：根据数据特性选择
4. **Service Worker 实现离线能力**：提升用户体验
5. **IndexedDB 存储大量数据**：替代 LocalStorage
6. **注意隐私数据**：敏感信息使用 private 缓存
7. **测试各种设备**：不同平台行为可能不同
8. **监控缓存使用**：避免超出存储配额

合理的缓存策略可以显著提升应用性能，减少服务器负载，同时提供更好的离线体验。
