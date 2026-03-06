---
title: 'CSS 动画性能优化：Compositor Only 的秘密'
description: '深入理解 CSS 动画性能优化，掌握 GPU 加速和 Compositor Only 属性的原理与实践。'
pubDate: '2024-01-10'
tags: ['前端基础']
---

> "为什么我的动画卡顿？"  
> "为什么动画会掉帧？"  
> "为什么改了 opacity 还是触发布局重排？"

很多人觉得动画很简单：`transition: all 0.3s`。但一旦动画卡顿，就傻眼了。这篇文章，告诉你动画流畅的真正秘密。

## 1. 浏览器渲染原理

### 1.1 渲染流水线

浏览器渲染页面要经过这几个步骤：

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│   解析HTML  │──▶│  构建DOM树  │──▶│  样式计算   │──▶│   布局     │
└─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘
                                                       │
                                                       ▼
                           ┌─────────────┐   ┌─────────────┐
                           │    绘制     │──▶│   合成     │
                           └─────────────┘   └─────────────┘
```

- **Layout（布局）** — 计算元素位置和大小
- **Paint（绘制）** — 填充像素
- **Composite（合成）** — 把各层合在一起显示

### 1.2 什么是重排、重绘、合成？

```javascript
// ❌ 重排（Reflow）— 最昂贵
element.style.width = '100px'; // 宽变了 → 重新布局
element.style.height = '100px'; // 高变了 → 重新布局

// ⚠️ 重绘（Repaint）— 较昂贵
element.style.backgroundColor = 'red'; // 颜色变了 → 重新绘制

// ✅ 合成（Composite）— 最便宜
element.style.transform = 'translateX(100px)'; // 只合成
element.style.opacity = '0.5'; // 只合成
```

> **我的思考**：就像装修房子，重排是拆墙重建，重绘是刷墙换色，合成只是搬动已经画好的画。哪个代价大，一目了然。

---

## 2. Compositor Only 属性

### 2.1 什么是 Compositor Only？

有些属性**只触发合成，不触发布局和绘制**，这些属性由 GPU 处理：

| 属性 | 触发 |
|------|------|
| `transform` | ✅ 只合成 |
| `opacity` | ✅ 只合成 |
| `filter` | ✅ 只合成 |
| `will-change` | ✅ 提示合成 |
| `perspective` | ✅ 只合成 |

### 2.2 代码验证

```css
/* ❌ 会触发布局重排 */
.element {
  width: 100px;       /* 布局 */
  height: 100px;      /* 布局 */
  margin: 10px;       /* 布局 */
  padding: 10px;      /* 布局 */
  top: 10px;          /* 布局 */
  left: 10px;         /* 布局 */
  border: 1px solid;  /* 布局 + 绘制 */
}

/* ✅ 只触发合成 */
.element {
  transform: translateX(100px); /* GPU 处理 */
  opacity: 0.5;                 /* GPU 处理 */
  filter: blur(5px);          /* GPU 处理 */
}
```

---

## 3. GPU 加速的原理

### 3.1 浏览器合成层

现代浏览器用**合成层（Compositing Layers）**来渲染动画：

```
┌─────────────┐
│   合成层 1  │ ← transform: translateX()
├─────────────┤
│   合成层 2  │ ← transform: scale()
├─────────────┤
│   合成层 3  │ ← opacity: 0.5
└─────────────┘
      ↓
  最终合成
```

每个合成层独立渲染，动画只改变层之间的组合方式。

### 3.2 何时创建合成层？

```css
/* ✅ 会创建合成层 */
.element {
  transform: translate3d(0, 0, 0); /* 3d 变换会创建 */
  will-change: transform;            /* 明确告诉浏览器 */
}

/* ⚠️ 某些情况下会创建 */
.element {
  position: fixed; /* 固定定位 */
  video, canvas, iframe {
    /* 媒体元素自动创建 */
  }
}
```

> **我的思考**：`transform: translate3d(0, 0, 0)` 就像给元素买了一张"独立显卡"，虽然不动，但能让它跑得更快。

---

## 4. 性能优化实战

### 4.1 动画属性选择

```css
/* ❌ 不要这样写 */
.box {
  left: 0;
  transition: left 0.3s; /* 触发布局 */
}

/* ✅ 用 transform */
.box {
  transform: translateX(0);
  transition: transform 0.3s; /* 只合成 */
}

/* ✅ 或者用 opacity */
.box {
  opacity: 1;
  transition: opacity 0.3s; /* 只合成 */
}
```

### 4.2 实际案例：卡片悬浮效果

```css
/* ❌ 卡顿的写法 */
.card {
  width: 200px;
  height: 300px;
  background: white;
  transition: all 0.3s;
}

.card:hover {
  width: 220px; /* 触发重排 */
  height: 320px; /* 触发重排 */
  box-shadow: 0 10px 30px rgba(0,0,0,0.2); /* 触发重绘 */
}

/* ✅ 流畅的写法 */
.card {
  transform: translateZ(0); /* 开启 GPU */
  transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
  transform: translateY(-10px) scale(1.02);
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}
```

### 4.3 动画防抖

```javascript
// ❌ 每帧都触发动画
element.addEventListener('mousemove', (e) => {
  element.style.transform = `translateX(${e.clientX}px)`;
});

// ✅ 用 requestAnimationFrame 优化
function onMove(e) {
  element.style.transform = `translateX(${e.clientX}px)`;
}

element.addEventListener('mousemove', (e) => {
  requestAnimationFrame(() => onMove(e));
});
```

---

## 5. will-change 的正确使用

### 5.1 过度使用的问题

```css
/* ❌ 滥用 will-change */
body * {
  will-change: transform; /* 内存爆炸！*/
}
```

`will-change` 会为每个元素创建合成层，非常消耗内存。

### 5.2 正确的使用方式

```css
/* ✅ 在需要动画前提前告知 */
.card {
  will-change: transform, opacity;
}

.card:hover {
  transform: translateY(-5px);
  opacity: 0.9;
}

/* ✅ 动画结束后移除 */
.card {
  animation: fadeIn 0.3s;
  animation-fill-mode: forwards;
  will-change: transform, opacity;
}

@keyframes fadeIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 动画结束后，浏览器会自动移除 will-change */
```

> **我的思考**：`will-change` 就像请保姆——需要时请，不需要时辞退。不要一直留着，否则内存会被吃光。

---

## 6. 我的思考

做了这么多年前端，动画优化的几点心得：

1. **先测再优化** — 用 Chrome DevTools 的 Performance 面板看帧率，别凭感觉

2. **"流畅"的定义** — 60fps 是目标，但有些场景 30fps 也能接受（低端机）

3. **Compositor Only 是银弹** — 90% 的动画卡顿问题，改用 transform 和 opacity 就能解决

4. **别迷信 GPU** — GPU 加速不是万能的，创建合成层也要消耗内存

5. **移动端更敏感** — 手机上每一帧都是钱，动画优化收益更大

---

## 总结

1. **重排最贵** — 改变尺寸、位置会触发布局
2. **重绘次之** — 改变颜色、阴影会触发绘制
3. **合成最便宜** — transform、opacity 只触发合成
4. **will-change** — 提前告知浏览器，但不要滥用
5. **requestAnimationFrame** — 动画用它更流畅

> 记住这个公式：**动画性能 = 少触发 Layout/Paint，多用 transform/opacity**

---

**扩展阅读**：
- [CSS Triggers](https://csstriggers.com) — 查属性触发什么
- Chrome DevTools Performance 面板使用指南

有问题评论区见 👍