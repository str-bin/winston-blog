---
title: '前端性能优化核心指标：LCP/FCP/CLS 深度解析'
description: '深入理解 Google Core Web Vitals 核心指标，掌握前端性能优化的关键。'
pubDate: '2024-02-12'
tags: ['性能']
---

> "Google 说性能影响 SEO！"  
> "Core Web Vitals 是什么？"

这篇文章，帮你搞懂性能指标。

## 1. Core Web Vitals 三大指标

### 1.1 LCP (Largest Contentful Paint)

**最大内容绘制**——页面主要内容加载完成的时间。

```javascript
// 理想: < 2.5 秒
// 需要优化: 2.5 - 4.0 秒
// 差: > 4.0 秒
```

**哪些算 LCP 元素？**
- `<img>` 图片
- `<video>` 视频
- CSS 背景图
- 包含文字的元素

### 1.2 FID (First Input Delay) / INP

**首次输入延迟**——用户首次交互的响应时间。

```javascript
// 理想: < 100 毫秒
// 需要优化: 100 - 300 毫秒
// 差: > 300 毫秒
```

> 2024 年 FID 被 INP 替代。

### 1.3 CLS (Cumulative Layout Shift)

**累积布局偏移**——页面视觉稳定性。

```javascript
// 理想: < 0.1
// 需要优化: 0.1 - 0.25
// 差: > 0.25
```

---

## 2. 优化 LCP

### 2.1 优化措施

```html
<!-- 1. 关键资源预加载 -->
<link rel="preload" as="image" href="hero.jpg">

<!-- 2. 优化图片 -->
<picture>
  <source srcset="hero.webp" type="image/webp">
  <img src="hero.jpg" alt="Hero" loading="eager">
</picture>

<!-- 3. CDN 加速 -->
<img src="https://cdn.example.com/hero.jpg">

<!-- 4. 缓存策略 -->
Cache-Control: max-age=31536000
```

### 2.2 服务端渲染

```javascript
// Next.js SSR
export async function getStaticProps() {
  const data = await fetchData();
  return { props: { data } };
}

// 这样 HTML 包含完整内容，LCP 更快
```

---

## 3. 优化 INP

### 3.1 减少主线程阻塞

```javascript
// ❌ 阻塞主线程
function heavyTask() {
  for (let i = 0; i < 10000000; i++) {
    // 大量计算
  }
}

// ✅ 用 Web Worker
const worker = new Worker('worker.js');
worker.postMessage(data);
worker.onmessage = (result) => console.log(result);

// ✅ 用 requestIdleCallback
requestIdleCallback(() => {
  heavyTask();
});
```

### 3.2 拆分长任务

```javascript
// ❌ 一个大任务
function processItems(items) {
  items.forEach(item => process(item));
}

// ✅ 拆分执行
async function processItems(items) {
  for (let i = 0; i < items.length; i += 100) {
    const chunk = items.slice(i, i + 100);
    chunk.forEach(process);
    await new Promise(r => setTimeout(r, 0)); // 让出主线程
  }
}
```

---

## 4. 优化 CLS

### 4.1 图片/视频尺寸

```html
<!-- ❌ 没尺寸 -->
<img src="image.jpg">

<!-- ✅ 有尺寸 -->
<img src="image.jpg" width="800" height="600">

<!-- ✅ 留出空间 -->
<div style="aspect-ratio: 16/9">
  <img src="image.jpg">
</div>
```

### 4.2 字体加载

```css
/* font-display: swap 避免文字闪烁 */
@font-face {
  font-family: 'MyFont';
  src: url('/fonts/myfont.woff2') format('woff2');
  font-display: swap;  /* 关键！*/
}
```

### 4.3 动态内容

```javascript
// ❌ 动态插入导致布局偏移
const ad = document.createElement('div');
document.body.appendChild(ad);

// ✅ 预留空间
const ad = document.createElement('div');
ad.style.minHeight = '250px';  /* 预留高度 */
document.body.appendChild(ad);
```

---

## 5. 测量工具

### 5.1 Lighthouse

```bash
# Chrome DevTools → Lighthouse → Analyze page load
```

### 5.2 Web Vitals

```javascript
import { getCLS, getFID, getLCP } from 'web-vitals';

getCLS(console.log);
getFID(console.log);
getLCP(console.log);
```

---

## 6. 我的几点思考

1. **LCP 最关键** — 用户感知最明显

2. **CLS 容易被忽视** — 但影响用户体验

3. **INP 正在替代 FID** — 2024 年 3 月完成切换

4. **性能即 UX** — 打开慢的网站，用户直接走

5. **持续监控** — 用 RUM (Real User Monitoring)

---

## 总结

| 指标 | 含义 | 目标 |
|------|------|------|
| LCP | 内容加载 | < 2.5s |
| INP | 交互响应 | < 200ms |
| CLS | 视觉稳定 | < 0.1 |

> 性能优化就是用户体验优化。

---

有问题评论区见 👍