---
title: 'CSS 动画与过渡：让页面动起来'
description: '掌握 CSS transition 和 animation 属性，创建流畅丝滑的页面动画效果'
pubDate: '2026-03-02'
tags: ['前端基础']
---

动画是提升用户体验的重要因素。好的动画不仅能让界面更生动，还能引导用户注意力、反馈操作结果。本文将详细介绍 CSS 动画的核心技术：transition 和 animation。

## 为什么需要动画？

- **视觉反馈**：告诉用户发生了什么
- **引导注意力**：突出重要信息
- **提升体验**：让界面更流畅自然
- **减少感知等待**：动画让等待不再枯燥

---

## Transition（过渡）

transition 用于在属性变化时添加平滑的过渡效果。

### 基本语法

```css
.element {
  transition: property duration timing-function delay;
}
```

### 属性详解

```css
.element {
  /* 简写 */
  transition: all 0.3s ease;
  
  /* 分开写 */
  transition-property: background-color;  /* 哪些属性要过渡 */
  transition-duration: 0.3s;              /* 过渡时长 */
  transition-timing-function: ease;       /* 缓动函数 */
  transition-delay: 0s;                   /* 延迟 */
}
```

### 缓动函数 (timing-function)

```css
.element {
  /* 预定义值 */
  transition: all 0.3s ease;         /* 慢-快-慢，默认 */
  transition: all 0.3s linear;       /* 匀速 */
  transition: all 0.3s ease-in;       /* 慢开始 */
  transition: all 0.3s ease-out;      /* 慢结束 */
  transition: all 0.3s ease-in-out;   /* 慢开始和结束 */
  
  /* 自定义贝塞尔曲线 */
  transition: all 0.3s cubic-bezier(0.68, -0.55, 0.265, 1.55);  /* 弹性效果 */
  
  /* 步骤函数 */
  transition: all 0.3s steps(3);
}
```

**常用贝塞尔曲线推荐**：
```css
/* 弹性/回弹效果 */
cubic-bezier(0.68, -0.55, 0.265, 1.55)

/* 平滑 */
cubic-bezier(0.4, 0, 0.2, 1)

/* 弹跳 */
cubic-bezier(0.175, 0.885, 0.32, 1.275)
```

---

## Animation（关键帧动画）

animation 用于创建更复杂的动画序列。

### 基本语法

```css
.element {
  animation: name duration timing-function delay iteration-count direction fill-mode;
}
```

### @keyframes 定义关键帧

```css
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

/* 使用百分比 */
@keyframes slideIn {
  0% {
    transform: translateX(-100%);
    opacity: 0;
  }
  100% {
    transform: translateX(0);
    opacity: 1;
  }
}
```

### animation 属性

```css
.element {
  /* 简写 */
  animation: fadeIn 0.5s ease-in-out;
  
  /* 分开写 */
  animation-name: fadeIn;           /* 关键帧名称 */
  animation-duration: 0.5s;        /* 时长 */
  animation-timing-function: ease;  /* 缓动 */
  animation-delay: 0s;             /* 延迟 */
  animation-iteration-count: 1;    /* 播放次数 */
  animation-direction: normal;     /* 方向 */
  animation-fill-mode: forwards;    /* 结束后状态 */
  animation-play-state: running;   /* 播放/暂停 */
}
```

### animation-direction 方向

```css
.element {
  animation-direction: normal;        /* 正常播放 */
  animation-direction: reverse;       /* 反向播放 */
  animation-direction: alternate;     /* 交替：正→反→正 */
  animation-direction: alternate-reverse;  /* 交替：反→正→反 */
}
```

### animation-fill-mode 结束后状态

```css
.element {
  animation-fill-mode: none;          /* 默认，结束后回到初始状态 */
  animation-fill-mode: forwards;      /* 停留在最后一帧 */
  animation-fill-mode: backwards;     /* 在延迟期间显示第一帧 */
  animation-fill-mode: both;         /* 同时应用 forwards 和 backwards */
}
```

---

## 实战案例

### 案例 1：按钮悬停效果

```html
<button class="btn">Hover Me</button>
```

```css
.btn {
  padding: 12px 24px;
  font-size: 16px;
  color: #fff;
  background: #3b82f6;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.4);
  background: #2563eb;
}

.btn:active {
  transform: translateY(0);
}
```

### 案例 2：卡片进入动画

```html
<div class="card">卡片内容</div>
```

```css
.card {
  opacity: 0;
  transform: translateY(20px);
  animation: cardEnter 0.5s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}

@keyframes cardEnter {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 延迟动画：让多个卡片依次出现 */
.card:nth-child(1) { animation-delay: 0s; }
.card:nth-child(2) { animation-delay: 0.1s; }
.card:nth-child(3) { animation-delay: 0.2s; }
.card:nth-child(4) { animation-delay: 0.3s; }
```

### 案例 3：loading 加载动画

```html
<div class="loader">
  <span></span>
  <span></span>
  <span></span>
</div>
```

```css
.loader {
  display: flex;
  gap: 8px;
}

.loader span {
  width: 12px;
  height: 12px;
  background: #3b82f6;
  border-radius: 50%;
  animation: bounce 1.4s infinite ease-in-out both;
}

.loader span:nth-child(1) { animation-delay: -0.32s; }
.loader span:nth-child(2) { animation-delay: -0.16s; }
.loader span:nth-child(3) { animation-delay: 0s; }

@keyframes bounce {
  0%, 80%, 100% {
    transform: scale(0);
  }
  40% {
    transform: scale(1);
  }
}
```

### 案例 4：旋转loading

```html
<div class="spinner"></div>
```

```css
.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #e5e7eb;
  border-top-color: #3b82f6;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
```

### 案例 5：脉冲动画

```html
<div class="pulse"></div>
```

```css
.pulse {
  width: 100px;
  height: 100px;
  background: #3b82f6;
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% {
    transform: scale(0.95);
    box-shadow: 0 0 0 0 rgba(59, 130, 246, 0.7);
  }
  70% {
    transform: scale(1);
    box-shadow: 0 0 0 20px rgba(59, 130, 246, 0);
  }
  100% {
    transform: scale(0.95);
    box-shadow: 0 0 0 0 rgba(59, 130, 246, 0);
  }
}
```

### 案例 6：打字机效果

```html
<h1 class="typing">Hello World</h1>
```

```css
.typing {
  overflow: hidden;
  white-space: nowrap;
  border-right: 3px solid #3b82f6;
  width: 0;
  animation: 
    typing 2s steps(11) forwards,
    blink 0.5s step-end infinite;
}

@keyframes typing {
  to {
    width: 11ch;  /* 字符数 */
  }
}

@keyframes blink {
  50% {
    border-color: transparent;
  }
}
```

### 案例 7：悬浮3D效果

```html
<div class="card-3d">3D 卡片</div>
```

```css
.card-3d {
  perspective: 1000px;
}

.card-3d-inner {
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
  transform-style: preserve-3d;
}

.card-3d:hover .card-3d-inner {
  transform: rotateY(10deg) rotateX(10deg);
}
```

---

## 性能优化

### 使用 transform 和 opacity

```css
/* ✅ 推荐：GPU 加速 */
.element {
  transition: transform 0.3s, opacity 0.3s;
}

/* ❌ 避免：触发重排 */
.element {
  transition: width 0.3s, height 0.3s, left 0.3s;
}
```

**最佳动画属性**：
- `transform` - 位移、缩放、旋转
- `opacity` - 透明度
- `filter` - 滤镜（现代浏览器支持 GPU）

### will-change 优化

```css
.element {
  will-change: transform, opacity;
  /* 提前告知浏览器优化，但不要滥用 */
}
```

### 减少动画

```css
/* 尊重用户的减少动画偏好 */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 常见问题

### 1. 动画不流畅？

检查是否修改了会触发重排的属性（width、height、margin 等），改为使用 transform。

### 2. 动画结束后闪烁？

使用 `animation-fill-mode: forwards` 保持最后状态。

### 3. hover 动画闪烁？

给 transition 添加合适的 duration（建议 0.2s-0.4s）。

---

## 总结

CSS 动画核心要点：

1. **transition**：简单的属性变化过渡
2. **animation**：复杂的keyframes动画
3. **缓动函数**：选择合适的曲线让动画更自然
4. **性能**：优先使用 transform 和 opacity
5. **无障碍**：考虑 `prefers-reduced-motion`

配合 JavaScript 可以实现更复杂的交互效果。关注我们，下一篇将介绍 CSS 命名规范！

---

有问题欢迎在评论区讨论！
