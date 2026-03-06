---
title: 'SSR服务端渲染：Next.js与Nuxt.js全解析'
description: '深入理解服务端渲染的原理，对比SSR、CSR、SSG、ISR等渲染模式，掌握Next.js和Nuxt.js的使用。'
pubDate: '2024-01-24'
tags: ['框架']
---

# SSR服务端渲染：Next.js与Nuxt.js全解析

服务端渲染（Server-Side Rendering，SSR）是现代前端架构中的重要技术，它能够显著提升首屏加载性能、改善SEO，并提供更好的用户体验。本文将全面介绍SSR的核心概念和主流框架。

## 渲染模式对比

### 客户端渲染（CSR）

```javascript
// 传统的React客户端渲染
// 1. 浏览器请求HTML
// 2. 服务器返回空HTML + JS引用
// 3. 浏览器下载并执行JS
// 4. JS渲染内容并注入DOM

// 缺点：首屏慢，无SEO
const App = () => (
  <div>内容需要JS执行后才能显示</div>
);
```

### 服务端渲染（SSR）

```javascript
// Next.js服务端渲染
// 1. 浏览器请求HTML
// 2. 服务器执行React组件，生成完整HTML
// 3. 返回完整HTML给浏览器
// 4. 浏览器直接显示内容

// 优点：首屏快，支持SEO
export async function getServerSideProps() {
  const data = await fetchData();
  return { props: { data } };
}

function Page({ data }) {
  return <div>{data.content}</div>;
}
```

### 静态站点生成（SSG）

```javascript
// 编译时生成静态HTML
// 适合内容不经常变化的页面

// Next.js
export async function getStaticProps() {
  const data = await fetchData();
  return { props: { data } };
}

// 构建时生成HTML，部署后可直接使用CDN
```

### 增量静态再生成（ISR）

```javascript
// 定期重新生成静态页面
// 兼顾性能和动态性

export async function getStaticProps() {
  const data = await fetchData();
  return {
    props: { data },
    revalidate: 60 // 每60秒重新生成
  };
}
```

## Next.js深度解析

### 目录结构

```
my-next-app/
├── pages/
│   ├── _app.js          # 应用入口
│   ├── _document.js     # HTML文档结构
│   ├── index.js         # 首页 /
│   ├── about.js         # 关于页 /about
│   ├── blog/
│   │   ├── index.js     # /blog
│   │   └── [slug].js    # 动态路由 /blog/:slug
│   └── api/
│       └── users.js     # API路由 /api/users
├── components/          # React组件
├── styles/              # 样式文件
└── public/              # 静态资源
```

### 页面渲染模式

```javascript
// 1. 静态页面 (getStaticProps)
export async function getStaticProps() {
  const posts = await db.getPosts();
  
  return {
    props: { posts },
    revalidate: 60 // ISR: 60秒后重新生成
  };
}

// 2. 动态 SSR (getServerSideProps)
export async function getServerSideProps(context) {
  const { req, res, params, query } = context;
  
  const user = await getUser(query.id);
  
  if (!user) {
    return { notFound: true };
  }
  
  return { props: { user } };
}

// 3. 客户端数据获取
import { useState, useEffect } from 'react';

function UserProfile({ initialUser }) {
  const [user, setUser] = useState(initialUser);
  
  useEffect(() => {
    fetch(`/api/user/${userId}`)
      .then(res => res.json())
      .then(setUser);
  }, [userId]);
  
  return <div>{user.name}</div>;
}

// 4. 服务端 props (getServerSideProps + 客户端)
export async function getServerSideProps() {
  return { props: { initialData } };
}

function Page({ initialData }) {
  // 结合客户端获取最新数据
  const [data, setData] = useState(initialData);
  // ...
}
```

### App Router (Next.js 13+)

```javascript
// app/page.tsx - 默认Server Component
async function getData() {
  const res = await fetch('https://api.example.com/data');
  return res.json();
}

export default async function Page() {
  const data = await getData();
  
  return (
    <main>
      <h1>{data.title}</h1>
      <p>{data.content}</p>
    </main>
  );
}

// app/blog/[slug]/page.tsx - 动态路由
export async function generateStaticParams() {
  const posts = await getPosts();
  
  return posts.map((post) => ({
    slug: post.slug
  }));
}

export default async function BlogPost({ params }) {
  const post = await getPost(params.slug);
  
  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>
    </article>
  );
}

// app/page.tsx - 客户端组件
'use client';

import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <button onClick={() => setCount(c => c + 1)}>
      Count: {count}
    </button>
  );
}
```

### API路由

```javascript
// pages/api/users.js
export default async function handler(req, res) {
  const { method } = req;
  
  switch (method) {
    case 'GET':
      const users = await getUsers();
      res.status(200).json(users);
      break;
      
    case 'POST':
      const newUser = await createUser(req.body);
      res.status(201).json(newUser);
      break;
      
    default:
      res.setHeader('Allow', ['GET', 'POST']);
      res.status(405).end(`Method ${method} Not Allowed`);
  }
}

// 动态API路由
// pages/api/posts/[id].js
export default async function handler(req, res) {
  const { query: { id } } = req;
  
  const post = await getPost(id);
  
  if (!post) {
    return res.status(404).json({ error: 'Post not found' });
  }
  
  res.status(200).json(post);
}
```

### 路由处理

```javascript
// pages/api/revalidate.js
export default async function handler(req, res) {
  // 检查密钥
  if (req.query.secret !== process.env.MY_SECRET_TOKEN) {
    return res.status(401).json({ message: 'Invalid token' });
  }
  
  try {
    // 重新验证
    await res.revalidate('/blog/post-1');
    return res.json({ revalidated: true });
  } catch (err) {
    return res.status(500).json({ message: 'Error revalidating' });
  }
}
```

## Nuxt.js深度解析

### 目录结构

```
nuxt-app/
├── pages/
│   ├── index.vue        # 首页 /
│   ├── about.vue        # 关于页 /about
│   └── blog/
│       ├── index.vue    # /blog
│       └── _slug.vue    # 动态路由 /blog/:slug
├── components/          # 组件
├── composables/         # 组合式函数
├── layouts/
│   ├── default.vue      # 默认布局
│   └── custom.vue       # 自定义布局
├── middleware/          # 中间件
├── plugins/            # 插件
├── server/
│   └── api/
│       └── users.ts     # API路由
└── nuxt.config.ts       # 配置文件
```

### 页面与数据获取

```vue
<!-- pages/index.vue -->
<script setup>
// useAsyncData - SSR安全的数据获取
const { data: posts, pending } = await useAsyncData(
  'posts',
  () => $fetch('/api/posts')
)

// useFetch - 简化的获取
const { data: user } = await useFetch('/api/user/1', {
  key: 'user-1'
})

// 懒加载
const { data } = await useAsyncData(
  'lazy-data',
  () => $fetch('/api/data'),
  { lazy: true }
)
</script>

<template>
  <div>
    <h1>博客文章</h1>
    <div v-if="pending">加载中...</div>
    <ul v-else>
      <li v-for="post in posts" :key="post.id">
        {{ post.title }}
      </li>
    </ul>
  </div>
</template>
```

### 动态路由

```vue
<!-- pages/blog/[slug].vue -->
<script setup>
const route = useRoute()
const slug = route.params.slug

// 获取文章数据
const { data: post } = await useFetch(`/api/posts/${slug}`, {
  key: `post-${slug}`
})

// SEO
useHead({
  title: post.value?.title,
  meta: [
    { name: 'description', content: post.value?.excerpt }
  ]
})
</script>

<template>
  <article v-if="post">
    <h1>{{ post.title }}</h1>
    <div>{{ post.content }}</div>
  </article>
</template>

<!-- pages/blog/[...slug].vue - 捕获所有路由 -->
<script setup>
const route = useRoute()
const path = route.path // /blog/2023/article -> ['2023', 'article']
</script>
```

### 布局与中间件

```vue
<!-- layouts/default.vue -->
<template>
  <div>
    <header>
      <nav>
        <NuxtLink to="/">首页</NuxtLink>
        <NuxtLink to="/about">关于</NuxtLink>
      </nav>
    </header>
    <main>
      <slot />
    </main>
    <footer>
      <p>© 2024</p>
    </footer>
  </div>
</template>

<!-- layouts/custom.vue -->
<template>
  <div class="custom-layout">
    <aside>
      <slot name="sidebar" />
    </aside>
    <main>
      <slot />
    </main>
  </div>
</template>
```

```javascript
// middleware/auth.ts
export default defineNuxtRouteMiddleware((to, from) => {
  const auth = useAuth()
  
  if (!auth.value.isAuthenticated && to.path !== '/login') {
    return navigateTo('/login')
  }
})

// 使用中间件
// pages/protected.vue
<script setup>
definePageMeta({
  middleware: ['auth']
})
</script>
```

### Nuxt配置

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  // 开发环境配置
  devtools: { enabled: true },
  
  // 模块
  modules: [
    '@nuxtjs/tailwindcss',
    '@nuxt/image',
    '@pinia/nuxt'
  ],
  
  // 运行时配置
  runtimeConfig: {
    apiSecret: ', // 服务端
    public: {
      apiBase: '/api' // 客户端
    }
  },
  
  // 应用配置
  app: {
    head: {
      title: 'My App',
      meta: [
        { name: 'description', content: 'My amazing app' }
      ]
    },
    pageTransition: { name: 'page', mode: 'out-in' }
  },
  
  // SSR配置
  ssr: true, // 默认开启
  nitro: {
    preset: 'vercel'
  }
})
```

## SSR性能优化

### 水合（Hydration）优化

```javascript
// Next.js - 减少客户端JavaScript
// 1. 使用Server Components
// app/page.tsx - 服务端组件，无客户端JS

// 2. 动态导入客户端组件
import dynamic from 'next/dynamic'

const HeavyComponent = dynamic(
  () => import('./HeavyComponent'),
  { 
    loading: () => <p>Loading...</p>,
    ssr: false // 禁用SSR
  }
)

// 3. 路由预加载
<Link prefetch={true} to="/page">Page</Link>
```

```vue
<!-- Nuxt.js -->
<script setup>
// 懒加载组件
const LazyComponent = defineAsyncComponent(() => 
  import('./HeavyComponent.vue')
)

// 禁用特定组件的SSR
const ClientOnlyComponent = defineNuxtComponent({
  render(h) {
    return h(ClientOnly, 'content')
  },
  ssr: false
})
</script>

<template>
  <ClientOnly>
    <HeavyComponent />
  </ClientOnly>
</template>
```

### 缓存策略

```javascript
// Next.js - 路由缓存
// pages/index.js
export async function getStaticProps() {
  return {
    props: { data },
    revalidate: 60 // 每60秒重新验证
  }
}

// API响应缓存
export default async function handler(req, res) {
  // 设置缓存头
  res.setHeader(
    'Cache-Control', 
    's-maxage=60, stale-while-revalidate=300'
  )
  
  const data = await fetchData()
  res.status(200).json(data)
}
```

## SSR最佳实践

### 数据获取模式

```javascript
// 1. 始终在服务端获取初始数据
// 使用 getServerSideProps 或 getStaticProps

// 2. 客户端只获取额外数据
function Post({ post }) {
  const { data: comments } = useFetch(`/api/posts/${post.id}/comments`)
  
  return (
    <>
      <Article post={post} />
      <Comments comments={comments} />
    </>
  )
}

// 3. 错误处理
export async function getStaticProps() {
  try {
    const data = await fetchData()
    return { props: { data } }
  } catch (e) {
    return { 
      notFound: true,
      // 或重定向
      // redirect: { destination: '/error', permanent: false }
    }
  }
}
```

### SEO优化

```javascript
// Next.js - 使用next/head
import Head from 'next/head'

function ArticlePage({ post }) {
  return (
    <>
      <Head>
        <title>{post.title}</title>
        <meta name="description" content={post.excerpt} />
        <meta property="og:title" content={post.title} />
        <meta property="og:description" content={post.excerpt} />
        <meta property="og:image" content={post.image} />
        <meta property="og:type" content="article" />
        <link rel="canonical" href={post.url} />
      </Head>
      <article>
        <h1>{post.title}</h1>
        <div dangerouslySetInnerHTML={{ __html: post.content }} />
      </article>
    </>
  )
}
```

```vue
<!-- Nuxt.js - 使用useHead和useSeoMeta -->
<script setup>
useSeoMeta({
  title: post.title,
  ogTitle: post.title,
  description: post.excerpt,
  ogDescription: post.excerpt,
  ogImage: post.image,
  twitterCard: 'summary_large_image'
})
</script>
```

## 总结

SSR技术选择指南：

| 场景 | 推荐方案 |
|------|---------|
| 博客、文档站点 | SSG / ISR |
| 电商、动态内容 | SSR |
| 高度交互应用 | CSR + 部分SSR |
| SEO要求高 | SSR |
| 性能要求高 | SSG + ISR |

选择框架时：
- React生态 → Next.js
- Vue生态 → Nuxt.js
- 全栈框架 → Remix / Nuxt

掌握SSR技术，你将能够构建更快速、更友好的Web应用。
