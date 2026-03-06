---
title: 'SSR 性能优化完全指南'
description: '掌握服务端渲染的性能优化策略，提升首屏加载速度和 SEO 效果'
pubDate: '2024-02-22T00:00:00Z'
tags: ['框架']
---

# SSR 性能优化完全指南

服务端渲染（Server-Side Rendering，SSR）可以提供更好的首屏加载性能和 SEO 效果，但也带来了额外的服务端开销。本文深入探讨 SSR 性能优化的策略和实践。

## SSR 基础与挑战

### SSR vs CSR vs SSG

```javascript
const renderingComparison = {
    // 客户端渲染 (CSR)
    csr: {
        description: '浏览器执行 JavaScript 渲染页面',
        pros: ['交互性好', '服务端压力小', '开发简单'],
        cons: ['首屏慢', 'SEO 差', 'FCP 高'],
        flow: '请求 → HTML(空) → JS 下载 → JS 执行 → 页面渲染'
    },
    
    // 服务端渲染 (SSR)
    ssr: {
        description: '服务器生成完整 HTML',
        pros: ['首屏快', 'SEO 好', 'TTFB 低'],
        cons: ['服务端压力', '交互延迟', '复杂'],
        flow: '请求 → 服务器渲染 → HTML 返回 → 页面可交互'
    },
    
    // 静态站点生成 (SSG)
    ssg: {
        description: '构建时生成静态 HTML',
        pros: ['最快', 'SEO 最好', 'CDN 可托管'],
        cons: ['构建时间长', '不适合动态内容'],
        flow: '构建时 → 生成 HTML → 请求 → CDN 返回'
    },
    
    // 渐进式 SSR (ISR)
    isr: {
        description: '增量静态再生成',
        pros: ['动态能力', 'CDN 性能', '自动更新'],
        cons: ['首次慢', '复杂度'],
        flow: '首次 → SSR → 缓存 → 定时更新'
    }
};
```

### SSR 性能指标

```javascript
// SSR 关键性能指标
const ssrMetrics = {
    TTFB: 'Time to First Byte - 服务器响应时间',
    FCP: 'First Contentful Paint - 首次内容绘制',
    TTI: 'Time to Interactive - 可交互时间',
    FMP: 'First Meaningful Paint - 首次有意义绘制',
    
    // 服务端指标
    serverMetrics: {
        renderTime: '页面渲染耗时',
        dataFetchTime: '数据获取耗时',
        bundleSize: '客户端 JS 大小',
        cacheHitRate: '缓存命中率'
    }
};
```

## Next.js SSR 优化

### 数据获取优化

```javascript
// Next.js 数据获取策略
// 1. getServerSideProps - 每次请求时执行
export async function getServerSideProps(context) {
    const data = await fetchData();
    
    return {
        props: { data },
        // 增量缓存 (秒)
        revalidate: 60
    };
}

// 2. getStaticProps - 静态生成 + ISR
export async function getStaticProps() {
    const data = await fetchData();
    
    return {
        props: { data },
        // ISR - 每 60 秒重新生成
        revalidate: 60,
        // 增量生成
        notFound: data === null
    };
}

// 3. getStaticPaths - 动态路由静态生成
export async function getStaticPaths() {
    const posts = await getAllPosts();
    
    return {
        paths: posts.map(post => ({
            params: { slug: post.slug }
        })),
        // 增量生成未预渲染的页面
        fallback: 'blocking'
    };
}

// 4. 客户端数据获取
import { useQuery } from '@tanstack/react-query';

function Post({ id }) {
    const { data, isLoading } = useQuery({
        queryKey: ['post', id],
        queryFn: () => fetch(`/api/posts/${id}`).then(res => res.json())
    });
    
    if (isLoading) return <Skeleton />;
    return <PostContent data={data} />;
}
```

### 流式 SSR

```javascript
// 流式渲染 - Suspense
import { Suspense } from 'react';
import { stream } from '@vercel/react';

function Page() {
    return (
        <div>
            <Header />
            <Suspense fallback={<ContentSkeleton />}>
                <ArticleContent />
            </Suspense>
            <Suspense fallback={<CommentsSkeleton />}>
                <Comments />
            </Suspense>
            <Footer />
        </div>
    );
}

// 流式数据
import { useStream } from '@vercel/react';

function ArticleContent() {
    const content = useStream('/api/stream/article/1');
    return <div>{content}</div>;
}

// Next.js App Router 流式
// app/page.tsx
export default async function Page() {
    return (
        <div>
            <Suspense fallback={<HeaderSkeleton />}>
                <Header />
            </Suspense>
            <Suspense fallback={<PostSkeleton />}>
                <Post id="1" />
            </Suspense>
        </div>
    );
}

// app/post/[id]/page.tsx
async function Post({ params }) {
    const post = await getPost(params.id);
    
    return (
        <article>
            <h1>{post.title}</h1>
            <div>{post.content}</div>
        </article>
    );
}
```

### 缓存策略

```javascript
// Next.js 缓存配置
// 1. Router 级别缓存
// next.config.js
module.exports = {
    experimental: {
        // 增量缓存
        isrMemoryCacheSize: 0,
    },
    
    // HTTP 缓存
    async headers() {
        return [
            {
                source: '/api/:path*',
                headers: [
                    {
                        key: 'Cache-Control',
                        value: 's-maxage=60, stale-while-revalidate=300'
                    }
                ]
            }
        ];
    }
};

// 2. 数据缓存
const dataCacheConfig = {
    // Redis 缓存
    redis: {
        host: 'localhost',
        port: 6379,
        ttl: 60 // 60 秒
    },
    
    // 内存缓存
    memory: new Map()
};

// 3. API 缓存中间件
const cacheMiddleware = (req, res, next) => {
    const key = req.url;
    const cached = cache.get(key);
    
    if (cached && Date.now() - cached.timestamp < 60000) {
        return res.json(cached.data);
    }
    
    // 拦截响应
    const originalSend = res.send;
    res.send = function(data) {
        cache.set(key, {
            data: JSON.parse(data),
            timestamp: Date.now()
        });
        return originalSend.call(this, data);
    };
    
    next();
};
```

## 服务端优化

### 数据获取优化

```javascript
// 1. 并行数据获取
async function getPageData() {
    const [user, posts, comments, notifications] = await Promise.all([
        fetchUser(userId),
        fetchPosts(userId),
        fetchComments(userId),
        fetchNotifications(userId)
    ]);
    
    return { user, posts, comments, notifications };
}

// 2. 串行优化 - 仅关键数据
async function getCriticalData() {
    // 首屏关键数据 - 串行
    const user = await fetchUser(userId);
    const featuredPost = await fetchPost(user.featuredPostId);
    
    return { user, featuredPost };
}

// 3. 延迟加载非关键数据
function Page({ user, featuredPost }) {
    // 客户端加载非关键数据
    const { data: recentPosts } = useSWR('/api/posts', fetchPosts);
    
    return (
        <div>
            <UserProfile user={user} />
            <FeaturedPost post={featuredPost} />
            <RecentPosts posts={recentPosts} />
        </div>
    );
}

// 4. 数据分页和虚拟化
async function getPaginatedPosts(page = 1, limit = 10) {
    return db.posts.findMany({
        skip: (page - 1) * limit,
        take: limit,
        orderBy: { createdAt: 'desc' }
    });
}
```

### 数据库优化

```javascript
// 1. 查询优化
const dbOptimizations = {
    // 索引
    indexes: `
        CREATE INDEX idx_posts_user ON posts(user_id);
        CREATE INDEX idx_posts_date ON posts(created_at DESC);
    `,
    
    // 预加载
    eagerLoading: `
        const posts = await db.post.findMany({
            include: {
                author: true,
                tags: true,
                _count: { select: { comments: true } }
            }
        });
    `,
    
    // 只查询需要的字段
    select: `
        const posts = await db.post.findMany({
            select: {
                id: true,
                title: true,
                excerpt: true
            }
        });
    `
};

// 2. N+1 问题解决
const solveNPlusOne = async (posts) => {
    // 错误方式 - N+1
    // posts.forEach(post => console.log(post.author.name));
    
    // 正确方式 - 批量获取
    const authorIds = [...new Set(posts.map(p => p.authorId))];
    const authors = await db.user.findMany({
        where: { id: { in: authorIds } }
    });
    const authorMap = new Map(authors.map(a => [a.id, a]));
    
    return posts.map(p => ({
        ...p,
        author: authorMap.get(p.authorId)
    }));
};

// 3. 缓存查询结果
const cachedQuery = async (key, fetcher, ttl = 60000) => {
    const cached = await redis.get(key);
    if (cached) return JSON.parse(cached);
    
    const data = await fetcher();
    await redis.setex(key, ttl, JSON.stringify(data));
    return data;
};
```

## 客户端优化

### 减少 hydration

```javascript
// 1. 静态内容不 hydration
import { noSSR } from 'next/dynamic';

// 动态导入组件禁用 SSR
const DynamicHeavyComponent = noSSR(() => import('./HeavyComponent'));

// 2. 使用 clientOnly
// app/components/ClientOnly.tsx
'use client';

import { useEffect, useState } from 'react';

export function ClientOnly({ children, fallback = null }) {
    const [mounted, setMounted] = useState(false);
    
    useEffect(() => {
        setMounted(true);
    }, []);
    
    return mounted ? children : fallback;
}

// 使用
function Page() {
    return (
        <div>
            <StaticContent /> {/* 不需要 hydration */}
            <ClientOnly>
                <DynamicContent />
            </ClientOnly>
        </div>
    );
}

// 3. selective hydration
import { hydrate, dehydrate } from '@tanstack/react-query';

function SelectiveHydration() {
    const queryClient = new QueryClient();
    
    // 服务端预取
    await queryClient.prefetchQuery(['posts'], fetchPosts);
    
    return (
        <HydrationBoundary state={dehydrate(queryClient)}>
            <PostList />
        </HydrationBoundary>
    );
}
```

### 脚本优化

```javascript
// Next.js Script 组件
import Script from 'next/script';

function Page() {
    return (
        <div>
            {/* 阻塞渲染 */}
            <Script src="/critical.js" strategy="beforeInteractive" />
            
            {/* 首屏后加载 */}
            <Script 
                src="/analytics.js" 
                strategy="afterInteractive" 
                onLoad={() => console.log('Loaded')}
            />
            
            {/* 空闲时加载 */}
            <Script 
                src="/chat-widget.js" 
                strategy="lazyOnload" 
            />
            
            {/* 服务端不加载 */}
            <Script 
                src="/browser-only.js" 
                strategy="afterInteractive"
                dangerouslySetInnerHTML={{
                    __html: `console.log('Browser only')`
                }}
            />
        </div>
    );
}

// 第三方脚本优化
function ThirdPartyScripts() {
    return (
        <>
            {/* Google Analytics */}
            <Script 
                src="https://www.googletagmanager.com/gtag/js?id=GA_ID"
                strategy="afterInteractive"
            />
            <Script id="ga-config" strategy="afterInteractive">
                {`
                    window.dataLayer = window.dataLayer || [];
                    function gtag(){dataLayer.push(arguments);}
                    gtag('js', new Date());
                    gtag('config', 'GA_ID');
                `}
            </Script>
        </>
    );
}
```

## CDN 优化

### 边缘缓存

```javascript
// 1. Vercel Edge Functions
export const runtime = 'edge';

export default async function handler(request) {
    const url = new URL(request.url);
    const country = request.geo?.country || 'US';
    
    // 边缘缓存响应
    return new Response(JSON.stringify({ country }), {
        headers: {
            'Cache-Control': 'public, s-maxage=3600, stale-while-revalidate=86400'
        }
    });
}

// 2. 响应头优化
const responseHeaders = {
    // 静态资源
    staticAssets: {
        'Cache-Control': 'public, max-age=31536000, immutable'
    },
    
    // SSR 页面
    ssrPages: {
        'Cache-Control': 's-maxage=60, stale-while-revalidate=300'
    },
    
    // API
    api: {
        'Cache-Control': 'public, s-maxage=10, stale-while-revalidate=60'
    }
};

// 3. 压缩优化
const compressionConfig = `
# Vercel vercel.json
{
    "headers": [
        {
            "source": "/(.*)",
            "headers": [
                {
                    "key": "Content-Encoding",
                    "value": "gzip"
                },
                {
                    "key": "Vary",
                    "value": "Accept-Encoding"
                }
            ]
        }
    ]
}
`;
```

## 监控与诊断

### 性能监控

```javascript
// 1. Core Web Vitals 监控
import { webVitals } from 'web-vitals';

function sendToAnalytics({ name, delta, id }) {
    console.log(`${name}: ${delta} (id: ${id})`);
}

// LCP
webVitals.getLCP(sendToAnalytics);

// FID
webVitals.getFID(sendToAnalytics);

// CLS
webVitals.getCLS(sendToAnalytics);

// 2. SSR 性能监控
const ssrMonitoring = {
    // 记录渲染时间
    trackRenderTime: (startTime, endTime) => {
        const duration = endTime - startTime;
        metrics.record('ssr.renderTime', duration);
    },
    
    // 记录数据获取时间
    trackDataFetchTime: async (fetcher) => {
        const start = Date.now();
        const result = await fetcher();
        const duration = Date.now() - start;
        
        metrics.record('ssr.dataFetchTime', duration);
        return result;
    },
    
    // 记录 bundle 大小
    trackBundleSize: (stats) => {
        const { assets } = stats;
        const jsSize = assets
            .filter(a => a.name.endsWith('.js'))
            .reduce((sum, a) => sum + a.size, 0);
        
        metrics.record('ssr.bundleSize', jsSize);
    }
};

// 3. 错误边界
class ErrorBoundary extends React.Component {
    componentDidCatch(error, errorInfo) {
        // 报告错误
        errorReporter.capture(error, { extra: errorInfo });
    }
    
    render() {
        return this.props.children;
    }
}
```

## 最佳实践总结

1. **选择合适的渲染模式**：SSR / SSG / ISR 根据内容特性选择
2. **最小化服务端数据获取**：只获取首屏必需数据
3. **并行获取数据**：Promise.all 并行请求
4. **使用流式渲染**：TTI 更早
5. **选择性 hydration**：静态内容不 hydration
6. **优化第三方脚本**：使用 next/script
7. **合理设置缓存**：CDN + 浏览器缓存
8. **持续监控性能**：Core Web Vitals

通过系统性的 SSR 优化，可以实现更快的首屏加载和更好的用户体验。
