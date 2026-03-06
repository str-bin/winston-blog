---
title: 'CDN 原理与实践'
description: '深入理解 CDN 工作原理，学习如何配置和使用 CDN 优化前端资源加载'
pubDate: '2024-02-08T00:00:00Z'
tags: ['网络']
---

# CDN 原理与实践

内容分发网络（Content Delivery Network，CDN）是现代 Web 性能优化的重要基础设施。通过将内容分发到全球边缘节点，CDN 可以显著降低用户访问延迟，提升网站加载速度，减轻源站压力。

## CDN 基础原理

### CDN 工作流程

```
用户请求 → DNS 解析 → 智能调度 → 边缘节点
                ↓
           源站服务器 ←（可选：回源获取）
                ↓
           边缘节点返回内容
```

### 核心概念

```javascript
// CDN 关键概念
const cdnConcepts = {
    '边缘节点 (Edge Node)': '部署在各地的缓存服务器',
    '源站 (Origin)': '原始内容服务器',
    '回源 (Origin Pull)': '边缘节点从源站获取内容',
    '缓存 (Caching)': '边缘节点存储的副本',
    'TTL (Time To Live)': '缓存有效期',
    '智能调度': '根据用户位置选择最优节点'
};

// CDN 请求流程图
const requestFlow = `
1. 用户访问 cdn.example.com/logo.png
2. 本地 DNS 解析 cdn.example.com
3. DNS 请求指向 CDN 专用 DNS
4. CDN DNS 返回最优边缘节点 IP
5. 用户请求到达边缘节点
6. 边缘节点检查缓存
   ├─ 命中 → 直接返回
   └─ 未命中 → 回源获取 → 缓存 → 返回
`;
```

## CDN 架构解析

### 全局负载均衡 (GSLB)

```javascript
// GSLB 调度策略
const gslbStrategies = {
    // 1. 地理位置调度
    geoRouting: {
        description: '根据用户 IP 返回最近节点',
        example: `
            北京用户 → 北京边缘节点
            上海用户 → 上海边缘节点
        `
    },
    
    // 2. 负载均衡
    loadBalancing: {
        description: '选择负载最低的节点',
        metrics: [
            'CPU 使用率',
            '内存使用率',
            '并发连接数',
            '响应时间'
        ]
    },
    
    // 3. 动态路径优化
    dynamicRouting: {
        description: '实时选择最优网络路径',
        factors: [
            '网络延迟',
            '丢包率',
            '带宽利用率',
            'BGP/AS 路径'
        ]
    },
    
    // 4. 故障转移
    failover: {
        description: '节点故障时自动切换',
        example: '主节点不可用时切换到备用节点'
    }
};
```

### 缓存机制

```javascript
// CDN 缓存策略
const cacheMechanism = {
    // 缓存命中流程
    cacheHit: `
        请求 → 边缘节点
            ↓
        检查缓存 key
            ↓
        命中 → 返回缓存内容
    `,
    
    // 缓存未命中流程
    cacheMiss: `
        请求 → 边缘节点
            ↓
        检查缓存 key
            ↓
        未命中 → 回源请求
            ↓
        源站返回内容
            ↓
        边缘节点缓存
            ↓
        返回给用户
    `,
    
    // 缓存更新策略
    updateStrategies: {
        'TTL 过期': '到达 TTL 后自动过期',
        '主动刷新': '手动 API 刷新',
        '版本更新': 'URL 包含版本号',
        '事件触发': '源站变更时推送'
    }
};
```

## CDN 配置实战

### 缓存配置

```javascript
// CDN 缓存配置示例（以 CloudFlare 为例）
const cloudflareCacheConfig = {
    // Page Rules 配置
    pageRules: [
        {
            pattern: '*.example.com/static/*',
            settings: {
                'Cache Level': 'Cache Everything',
                'Edge Cache TTL': '1 month',
                'Browser Cache TTL': '1 month',
                'Origin Cache Control': 'On'
            }
        },
        {
            pattern: '*.example.com/api/*',
            settings: {
                'Cache Level': 'Bypass',
                'Browser Cache TTL': '0'
            }
        },
        {
            pattern: '*.example.com/*.html',
            settings: {
                'Cache Level': 'Cache Everything',
                'Edge Cache TTL': '1 hour',
                'Browser Cache TTL': '1 hour'
            }
        }
    ]
};

// 自定义缓存 Key
const customCacheKey = `
默认: URL
自定义: URL + Query String + Cookie + Header
`;

// 缓存键配置示例
const cacheKeyExample = {
    '默认缓存键': 'https://cdn.example.com/app.js',
    '含查询参数': 'https://cdn.example.com/app.js?v=1.0.0',
    '自定义键': 'URL + User-Agent + Accept-Encoding'
};
```

### 源站配置

```javascript
// 源站健康检查
const originHealthCheck = {
    // 被动健康检查
    passive: {
        description: '根据请求结果判断',
        conditions: {
            '5xx 错误': '连续 3 次认为故障',
            '超时': '连续 5 次超时',
            '404': '连续 10 次可考虑移除'
        },
        action: '自动切换备用源站'
    },
    
    // 主动健康检查
    active: {
        description: '定期探测源站',
        interval: '每 5-60 秒',
        timeout: '3-5 秒',
        path: '/health-check.html',
        action: '故障时自动屏蔽'
    }
};

// 源站配置示例
const originConfig = {
    primary: {
        host: 'origin.example.com',
        backup: 'backup.example.com',
        weight: 80
    },
    secondary: {
        host: 'backup.example.com',
        weight: 20
    },
    protocol: 'https',
    port: 443,
    timeout: 30
};
```

### 常见 CDN 供应商配置

```javascript
// CloudFlare Worker 配置示例
addEventListener('fetch', event => {
    event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
    const url = new URL(request.url);
    
    // 自定义缓存逻辑
    if (url.pathname.startsWith('/api/')) {
        // API 不缓存
        return fetch(request);
    }
    
    // 自定义响应
    const response = await fetch(request);
    
    // 添加自定义头
    const newResponse = new Response(response.body, response);
    newResponse.headers.set('X-Custom-CDN', 'CloudFlare');
    newResponse.headers.set('Cache-Control', 'public, max-age=3600');
    
    return newResponse;
}

// AWS CloudFront 配置
const cloudFrontConfig = {
    defaultCacheBehavior: {
        ViewerProtocolPolicy: 'redirect-to-https',
        Compress: true,
        AllowedMethods: ['GET', 'HEAD', 'OPTIONS'],
        CachedMethods: ['GET', 'HEAD'],
        TargetOriginId: 'my-origin',
        ForwardedValues: {
            QueryString: false,
            Cookies: { Forward: 'none' },
            Headers: ['Origin']
        },
        DefaultTTL: 86400,
        MaxTTL: 31536000,
        MinTTL: 1
    }
};
```

## 前端资源优化

### 静态资源 CDN 化

```javascript
// Webpack 配置 - 输出到 CDN
const webpackCdnConfig = {
    output: {
        publicPath: 'https://cdn.example.com/',
        assetModuleFilename: 'assets/[name].[hash][ext]'
    },
    // 分离第三方库
    optimization: {
        splitChunks: {
            cacheGroups: {
                vendor: {
                    test: /[\\/]node_modules[\\/]/,
                    name: 'vendors',
                    chunks: 'all'
                }
            }
        }
    }
};

// 完整示例
// vite.config.js
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
    plugins: [vue()],
    base: 'https://cdn.example.com/',
    build: {
        assetsDir: 'static',
        rollupOptions: {
            output: {
                entryFileNames: 'js/[name].[hash].js',
                chunkFileNames: 'js/[name].[hash].js',
                assetFileNames: (assetInfo) => {
                    if (/\.css$/.test(assetInfo.name)) {
                        return 'css/[name].[hash][ext]';
                    }
                    return 'media/[name].[hash][ext]';
                }
            }
        }
    }
});
```

### 预加载和预连接

```html
<!-- 预连接 CDN 域名 -->
<link rel="preconnect" href="https://cdn.example.com">

<!-- DNS 预解析 -->
<link rel="dns-prefetch" href="https://cdn.example.com">

<!-- 预加载关键资源 -->
<link rel="preload" href="https://cdn.example.com/app.js" as="script">
<link rel="preload" href="https://cdn.example.com/fonts/font.woff2" as="font" crossorigin>

<!-- 预加载关键 CSS -->
<link rel="preload" href="https://cdn.example.com/styles.css" as="style">
```

### 资源加载优化

```javascript
// 动态加载非关键资源
const loadDeferredScripts = () => {
    // 延迟加载脚本
    const script = document.createElement('script');
    script.src = 'https://cdn.example.com/analytics.js';
    script.async = true;
    document.head.appendChild(script);
};

// 图片懒加载
const lazyLoadImages = () => {
    const images = document.querySelectorAll('img[data-src]');
    
    const imageObserver = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                const img = entry.target;
                img.src = img.dataset.src;
                img.removeAttribute('data-src');
                imageObserver.unobserve(img);
            }
        });
    });
    
    images.forEach(img => imageObserver.observe(img));
};

// 字体优化
const fontOptimization = `
<!-- 使用 font-display 控制加载行为 -->
<style>
    @font-face {
        font-family: 'CustomFont';
        src: url('https://cdn.example.com/font.woff2') format('woff2');
        font-display: swap;
    }
</style>
`;
```

## CDN 安全配置

### DDoS 防护

```javascript
// CDN 安全配置
const cdnSecurityConfig = {
    // DDoS 防护
    ddosProtection: {
        description: '流量清洗',
        features: [
            '流量限速',
            'IP 信誉系统',
            '挑战页面 (CAPTCHA)',
            'JS 挑战'
        ]
    },
    
    // WAF (Web 应用防火墙)
    waf: {
        rules: [
            'SQL 注入防护',
            'XSS 防护',
            'CSRF 防护',
            '自定义规则'
        ]
    },
    
    // HTTPS 配置
    https: {
        '免费 HTTPS': 'Let's Encrypt',
        'HSTS': '强制 HTTPS',
        'TLS 版本': '1.2 / 1.3',
        '证书': '自定义 / 共享'
    }
};
```

### 防盗链配置

```javascript
// Referer 防盗链
const refererProtection = `
# Nginx 配置
location /protected/ {
    valid_referers none blocked example.com *.example.com;
    
    if ($invalid_referer) {
        return 403;
    }
}
`;

// Token 防盗链
const tokenProtection = {
    // 生成签名 URL
    generateSignedUrl: (url, key, expires) => {
        const expiresAt = Math.floor(Date.now() / 1000) + expires;
        const signature = md5(`${url}${key}${expiresAt}`);
        return `${url}?expires=${expiresAt}&signature=${signature}`;
    },
    
    // 验证签名
    verifySignature: (url, key, expires, signature) => {
        const expected = md5(`${url}${key}${expires}`);
        return signature === expected && parseInt(expires) > Date.now() / 1000;
    }
};

// IP 黑白名单
const ipAccessControl = `
# CloudFlare IP 访问规则
allow 192.168.1.0/24
allow 10.0.0.0/8
deny all
`;
```

## CDN 性能优化

### 边缘计算

```javascript
// CloudFlare Workers 边缘计算示例
// 处理图片请求
addEventListener('fetch', event => {
    event.respondWith(handleImageRequest(event.request));
});

async function handleImageRequest(request) {
    const url = new URL(request.url);
    
    // 根据设备返回不同尺寸
    const accept = request.headers.get('Accept');
    let width = 800;
    
    if (accept && accept.includes('image/webp')) {
        url.searchParams.set('format', 'webp');
    }
    
    if (url.searchParams.has('w')) {
        width = parseInt(url.searchParams.get('w'));
    }
    
    // 在边缘节点处理
    const imageUrl = `https://origin.example.com/image${url.pathname}?w=${width}`;
    return fetch(imageUrl);
}

// 边缘渲染
const edgeRendering = `
用户请求 → 边缘节点
    ↓
检查缓存
    ↓
未命中 → 边缘执行渲染
    ↓
返回 HTML
    ↓
缓存结果
`;
```

### HTTP/2 和 HTTP/3

```javascript
// CDN HTTP/2 优势
const http2Benefits = `
✓ 多路复用 - 单连接并行请求
✓ 头部压缩 - HPACK 算法
✓ 服务器推送 - 主动推送资源
✓ 流优先级 - 资源优先级控制
`;

// HTTP/3 QUIC 优势
const http3Benefits = `
✓ 0-RTT 快速连接
✓ 无队头阻塞
✓ 连接迁移
✓ 内置 TLS 1.3
`;

// 启用 HTTP/2 Push
const http2Push = `
# Nginx 配置
server {
    http2 on;
    
    # 预加载推送资源
    location / {
        http2_push /style.css;
        http2_push /app.js;
        http2_push /font.woff2;
    }
}
`;
```

## 监控与调试

### CDN 性能指标

```javascript
// 关键性能指标
const cdnMetrics = {
    // 缓存命中率
    cacheHitRate: {
        good: '> 95%',
        acceptable: '90-95%',
        poor: '< 90%'
    },
    
    // 响应时间
    responseTime: {
        good: '< 50ms',
        acceptable: '50-100ms',
        poor: '> 100ms'
    },
    
    // 可用性
    availability: {
        good: '> 99.99%',
        acceptable: '99.9-99.99%',
        poor: '< 99.9%'
    },
    
    // 回源率
    originPullRate: {
        good: '< 5%',
        acceptable: '5-10%',
        poor: '> 10%'
    }
};
```

### 调试工具

```javascript
// 使用 curl 检查 CDN 响应
const curlExamples = {
    // 检查缓存状态
    checkCache: `
curl -I https://cdn.example.com/app.js
# 查看响应头:
# X-Cache: HIT/MISS
# X-Cache-Lookup: HIT/MISS
# Cache-Control: max-age=3600
# CF-Cache-Status: HIT/MISS
    `,
    
    // 模拟不同地区
    checkGeo: `
curl -I \\
  --resolve cdn.example.com:443:203.0.113.1 \\
  https://cdn.example.com/app.js
    `,
    
    // 清除缓存
    purgeCache: `
# CloudFlare API
curl -X DELETE "https://api.cloudflare.com/client/v4/zones/{zone_id}/purge_cache" \\
  -H "Authorization: Bearer {token}" \\
  -H "Content-Type: application/json" \\
  --data '{"files":["https://cdn.example.com/app.js"]}'
    `
};

// Chrome DevTools 分析
const devtoolsAnalysis = `
1. Network 面板查看响应头
   - X-Cache: HIT/MISS
   - X-Cache-Lookup: HIT/MISS from
   - Age: 缓存时间
   
2. Performance 面板
   - DNS 解析时间
   - TCP 连接时间
   - SSL 握手时间
   
3. Coverage 面板
   - JS/CSS 使用率
`;
```

## 最佳实践总结

1. **合理设置缓存时间**：静态资源长缓存，动态资源短缓存
2. **使用版本化 URL**：文件名包含哈希，便于缓存更新
3. **启用压缩**：Gzip 或 Brotli 压缩文本资源
4. **使用 HTTP/2**：利用多路复用提升性能
5. **配置防盗链**：保护资源不被盗用
6. **设置容错机制**：配置备用源站
7. **监控缓存命中率**：持续优化缓存策略
8. **启用 QUIC/HTTP/3**：获得更好的移动网络性能

CDN 是前端性能优化的重要一环，正确配置和使用 CDN 可以显著提升用户体验，同时降低服务器负载和带宽成本。
