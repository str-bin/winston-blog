---
title: '前端代码分割完全指南'
description: '掌握代码分割策略，优化首屏加载性能，实现按需加载和并行下载'
pubDate: '2024-02-20T00:00:00Z'
tags: ['工程化']
---

# 前端代码分割完全指南

代码分割（Code Splitting）是现代前端构建的核心优化技术，通过将代码拆分成多个小块，实现按需加载，减少首屏加载时间。本文全面介绍代码分割的策略和实现方法。

## 代码分割基础

### 为什么需要代码分割

```javascript
// 未分割的缺点
const withoutSplitting = {
    largeBundle: `
        假设一个 SPA 应用
        - React + ReactDOM: 120KB
        - Redux: 30KB
        - Router: 20KB
        - 业务代码: 200KB
        总计: ~400KB 首屏加载
    `,
    
    problems: [
        '首屏加载时间长',
        '并行能力受限',
        '缓存效率低',
        '用户等待体验差'
    ]
};

// 代码分割后的优势
const withSplitting = {
    initial: `
        - React + ReactDOM: 120KB (首屏必需)
        - 关键业务代码: 50KB
        首屏总计: ~170KB
    `,
    
    benefits: [
        '减少首屏加载',
        '按需加载',
        '更好的缓存',
        '并行下载'
    ]
};
```

### 分割策略分类

```javascript
const splittingStrategies = {
    // 1. 路由分割
    routeBased: `
        / → 首页 (首屏)
        /about → 关于页
        /dashboard → 仪表盘
        每个路由独立 chunk
    `,
    
    // 2. 组件分割
    componentBased: `
        公共组件 → vendor
        大组件 → 独立 chunk
        低频组件 → 懒加载
    `,
    
    // 3. 第三方库分割
    vendorSplitting: `
        React → vendor-react
        Vue → vendor-vue
        其他库 → vendor-common
    `,
    
    // 4. 动态导入
    dynamicImport: `
        import('./module').then()
        按需加载任意模块
    `
};
```

## Webpack 代码分割

### 基本配置

```javascript
// webpack.config.js
module.exports = {
    optimization: {
        // 代码分割配置
        splitChunks: {
            chunks: 'all', // 分割所有 chunk
            minSize: 20000, // 最小块大小
            maxSize: 244000, // 最大块大小
            minChunks: 1, // 最小使用次数
            maxAsyncRequests: 30, // 最大异步请求数
            maxInitialRequests: 30, // 最大初始请求数
            cacheGroups: {
                // 第三方库
                vendors: {
                    test: /[\\/]node_modules[\\/]/,
                    name: 'vendors',
                    priority: -10,
                    reuseExistingChunk: true
                },
                
                // 公共组件
                common: {
                    minChunks: 2,
                    priority: -20,
                    reuseExistingChunk: true
                }
            }
        },
        
        // 运行时代码
        runtimeChunk: 'single',
        
        // 模块 ID 优化
        moduleIds: 'deterministic'
    }
};
```

### 分割策略配置

```javascript
// 详细分割配置
const splitChunksConfig = {
    // 基础配置
    chunks: 'all',
    minSize: 30000,
    
    // 缓存组
    cacheGroups: {
        // React 生态
        react: {
            test: /[\\/]node_modules[\\/](react|react-dom|react-router)[\\/]/,
            name: 'react',
            chunks: 'all',
            priority: 20
        },
        
        // Vue 生态
        vue: {
            test: /[\\/]node_modules[\\/](vue|vue-router|vuex)[\\/]/,
            name: 'vue',
            chunks: 'all',
            priority: 20
        },
        
        // 其他第三方库
        vendors: {
            test: /[\\/]node_modules[\\/]/,
            name: 'vendors',
            chunks: 'all',
            priority: 10
        },
        
        // 公共组件
        common: {
            minChunks: 2,
            priority: 5,
            reuseExistingChunk: true
        },
        
        // 大组件单独打包
        largeComponents: {
            test: /[\\/]components[\\/](Chart|Editor|Video)[\\/]/,
            name: 'large-components',
            chunks: 'all',
            priority: 15
        }
    }
};

// 使用
module.exports = {
    optimization: {
        splitChunks: splitChunksConfig
    }
};
```

## Vite 代码分割

### Vite 配置

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
    plugins: [react()],
    
    build: {
        // 代码分割
        rollupOptions: {
            output: {
                // 手动指定分割
                manualChunks: {
                    'react-vendor': [
                        'react',
                        'react-dom',
                        'react-router-dom'
                    ],
                    'vendor': [
                        'lodash',
                        'axios',
                        'dayjs'
                    ]
                },
                
                // 文件名哈希
                entryFileNames: 'js/[name].[hash].js',
                chunkFileNames: 'js/[name].[hash].js',
                assetFileNames: 'assets/[name].[hash].[ext]'
            }
        },
        
        // 分块大小警告
        chunkSizeWarningLimit: 500,
        
        // 压缩
        minify: 'terser',
        terserOptions: {
            compress: {
                drop_console: true
            }
        }
    }
});
```

### React 路由分割

```javascript
// React.lazy + Suspense
import React, { Suspense, lazy } from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Loading from './components/Loading';

// 懒加载路由组件
const Home = lazy(() => import('./pages/Home'));
const About = lazy(() => import('./pages/About'));
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings = lazy(() => import('./pages/Settings'));
const Profile = lazy(() => import('./pages/Profile'));

// 错误边界
class ErrorBoundary extends React.Component {
    state = { hasError: false };
    
    static getDerivedStateFromError() {
        return { hasError: true };
    }
    
    render() {
        if (this.state.hasError) {
            return <div>Error loading page</div>;
        }
        return this.props.children;
    }
}

function App() {
    return (
        <ErrorBoundary>
            <BrowserRouter>
                <Suspense fallback={<Loading />}>
                    <Routes>
                        <Route path="/" element={<Home />} />
                        <Route path="/about" element={<About />} />
                        <Route path="/dashboard" element={<Dashboard />} />
                        <Route path="/settings" element={<Settings />} />
                        <Route path="/profile" element={<Profile />} />
                    </Routes>
                </Suspense>
            </BrowserRouter>
        </ErrorBoundary>
    );
}

export default App;
```

### Vue 路由分割

```javascript
// Vue Router 分割
import { createRouter, createWebHistory } from 'vue-router';

const routes = [
    {
        path: '/',
        name: 'Home',
        component: () => import('../views/Home.vue')
    },
    {
        path: '/about',
        name: 'About',
        component: () => import('../views/About.vue')
    },
    {
        path: '/dashboard',
        name: 'Dashboard',
        component: () => import('../views/Dashboard.vue'),
        meta: { requiresAuth: true }
    }
];

const router = createRouter({
    history: createWebHistory(),
    routes
});

export default router;
```

## 动态导入

### 预加载和预取

```javascript
// 基本动态导入
const loadModule = async () => {
    const module = await import('./heavyModule');
    return module.default;
};

// 点击时加载
button.addEventListener('click', async () => {
    const { showModal } = await import('./Modal');
    showModal();
});

// 预加载 - 提前加载
function preload(route) {
    import(/* webpackPrefetch: true */ `./pages/${route}`);
}

// 预取 - 空闲时加载
function prefetch(route) {
    import(/* webpackPrefetch: true */ `./pages/${route}`);
}

// Webpack magic comments
const comments = {
    // 命名 chunk
    named: `import(/* webpackChunkName: "my-module" */ './module')`,
    
    // 预加载
    prefetch: `import(/* webpackPrefetch: true */ './module')`,
    
    // 预取
    preload: `import(/* webpackPreload: true */ './module')`,
    
    // 条件加载
    conditional: `
        if (condition) {
            import(/* webpackChunkName: "module-a" */ './moduleA')
        } else {
            import(/* webpackChunkName: "module-b" */ './moduleB')
        }
    `
};
```

### 按需加载组件

```javascript
// 高频/低频组件分离
const HighFrequency = React.lazy(() => import('./HighFrequency'));
const LowFrequency = React.lazy(() => import('./LowFrequency'));

// 大组件分割
class Editor extends React.Component {
    render() {
        return (
            <div>
                <Toolbar />
                <MainContent />
                <Footer />
            </div>
        );
    }
}

// 改进：分离底部组件
import { Footer } from './Footer';

// 大数据列表虚拟滚动
import { FixedSizeList } from 'react-window';

// Chart 组件延迟加载
const Chart = lazy(() => import(/* webpackChunkName: "chart" */ './Chart'));

function Dashboard() {
    return (
        <div>
            <SummaryCards />
            <Suspense fallback={<ChartSkeleton />}>
                <Chart type="sales" />
            </Suspense>
        </div>
    );
}
```

## 分割效果优化

### 分析工具

```javascript
// Webpack bundle analyzer
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer')
    .BundleAnalyzerPlugin;

module.exports = {
    plugins: [
        new BundleAnalyzerPlugin({
            analyzerMode: 'static',
            reportFilename: 'bundle-report.html',
            openAnalyzer: false
        })
    ]
};

// CLI 使用
// npx webpack --profile --json > stats.json
// npx webpack-bundle-analyzer stats.json
```

### 预加载关键模块

```javascript
// 预加载关键路由
const preloadCriticalRoutes = () => {
    // 首屏加载后预取其他路由
    const routes = ['/dashboard', '/settings', '/profile'];
    
    if ('requestIdleCallback' in window) {
        requestIdleCallback(() => {
            routes.forEach(route => {
                const Link = document.createElement('link');
                Link.rel = 'prefetch';
                Link.href = `/routes${route}.js`;
                document.head.appendChild(Link);
            });
        });
    }
};

// Service Worker 预缓存
const swCode = `
self.addEventListener('install', event => {
    event.waitUntil(
        caches.open('static-v1').then(cache => {
            return cache.addAll([
                '/',
                '/index.html',
                '/static/app.js',
                '/static/styles.css'
            ]);
        })
    );
});

self.addEventListener('fetch', event => {
    if (event.request.destination === 'script') {
        event.respondWith(
            caches.match(event.request).then(response => {
                return response || fetch(event.request);
            })
        );
    }
});
`;
```

### 动态导入条件

```javascript
// 基于设备类型的分割
const loadForDevice = async () => {
    const isMobile = /iPhone|iPad|Android/i.test(navigator.userAgent);
    
    if (isMobile) {
        const { MobileEditor } = await import('./MobileEditor');
        return MobileEditor;
    } else {
        const { DesktopEditor } = await import('./DesktopEditor');
        return DesktopEditor;
    }
};

// 基于网络状况的分割
const loadByNetwork = async () => {
    const connection = navigator.connection || 
                       navigator.mozConnection || 
                       navigator.webkitConnection;
    
    const effectiveType = connection?.effectiveType;
    
    if (effectiveType === '4g') {
        const { FullFeature } = await import('./FullFeature');
        return FullFeature;
    } else {
        const { LightFeature } = await import('./LightFeature');
        return LightFeature;
    }
};

// 基于功能的分割
const loadByFeature = async () => {
    if ('wakeLock' in navigator) {
        const { WakeLock } = await import('./WakeLock');
        return WakeLock;
    }
};
```

## 缓存优化

### 长期缓存策略

```javascript
// 使用内容哈希
const cacheConfig = {
    output: {
        filename: '[name].[contenthash].js',
        chunkFilename: '[name].[contenthash].chunk.js'
    }
};

// 第三方库长期缓存
const vendorConfig = {
    splitChunks: {
        cacheGroups: {
            vendor: {
                test: /[\\/]node_modules[\\/]/,
                name: 'vendors.[hash]',
                chunks: 'all'
            }
        }
    }
};

// 模块 ID 稳定化
const stableIds = {
    optimization: {
        moduleIds: 'deterministic',
        chunkIds: 'deterministic'
    }
};
```

### 运行时更新

```javascript
// 变更时更新缓存
const updateStrategy = {
    // 1. 哈希变化时更新
    hashChange: `
        app.abc123.js
        ↓ 内容变化
        app.def456.js
    `,
    
    // 2. 清理缓存
    clearCache: `
        Service Worker
        或
        CDN 清除
    `,
    
    // 3. 版本号管理
    version: `
        /js/app.v1.js
        /js/app.v2.js
    `
};
```

## 性能指标

### 分割效果监控

```javascript
// 使用 Performance API
const analyzePerformance = () => {
    const entries = performance.getEntriesByType('navigation')[0];
    
    console.log({
        // DNS 解析
        dns: entries.domainLookupEnd - entries.domainLookupStart,
        // TCP 连接
        tcp: entries.connectEnd - entries.connectStart,
        // SSL 握手
        ssl: entries.secureConnectionStart ? 
             entries.connectEnd - entries.secureConnectionStart : 0,
        // TTFB
        ttfb: entries.responseStart - entries.requestStart,
        // 内容下载
        download: entries.responseEnd - entries.responseStart,
        // 总时间
        total: entries.loadEventEnd - entries.startTime
    });
};

// 监控首屏加载
const measureFCP = () => {
    new PerformanceObserver((entryList) => {
        for (const entry of entryList.getEntriesByType('first-contentful-paint')) {
            console.log('FCP:', entry.startTime);
        }
    }).observe({ entryTypes: ['paint'] });
};

// 监控长任务
const measureLongTasks = () => {
    new PerformanceObserver((entryList) => {
        for (const entry of entryList.getEntries()) {
            if (entry.duration > 50) {
                console.warn('Long task:', entry.duration);
            }
        }
    }).observe({ entryTypes: ['longtask'] });
};
```

## 最佳实践总结

1. **路由级别分割**：每个路由独立 chunk
2. **公共库分割**：React/Vue 等库独立缓存
3. **按需加载**：非首屏组件懒加载
4. **预加载**：预取可能访问的模块
5. **内容哈希**：文件名包含哈希值
6. **分析工具**：使用 Bundle Analyzer
7. **监控指标**：追踪分割效果

合理的代码分割可以显著提升首屏加载性能和用户体验。
