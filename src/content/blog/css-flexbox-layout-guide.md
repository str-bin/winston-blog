---
title: 'CSS Flexbox 布局实战：从入门到精通'
description: '深入掌握 Flexbox 布局核心概念，通过实际案例帮你快速上手现代 Web 布局'
pubDate: '2026-03-02'
tags: ['前端基础']
---

Flexbox（弹性盒布局）是 CSS3 引入的强大布局模块，让我们能够更高效地实现复杂的页面布局。无论是对齐元素、分配空间，还是创建响应式界面，Flexbox 都是现代 Web 开发不可或缺的技能。

## 为什么要学 Flexbox？

传统的布局方式（如 float、position、display: table）存在诸多局限：
- 垂直居中困难
- 等高列实现麻烦
- 响应式布局代码冗长
- 元素对齐不够灵活

Flexbox 的出现彻底解决了这些问题，它让布局变得简单、直观、强大。

---

## 基础概念

### 容器与项目

```html
<div class="flex-container">
  <div class="flex-item">1</div>
  <div class="flex-item">2</div>
  <div class="flex-item">3</div>
</div>
```

```css
.flex-container {
  display: flex;
}
```

- **容器 (Container)**：应用 `display: flex` 的父元素
- **项目 (Item)**：容器的直接子元素

### 主轴与交叉轴

```
主轴 (Main Axis)：←─────────────────→
交叉轴 (Cross Axis)：↑
                   │
                   ↓
```

- **主轴**：项目排列的方向（默认水平从左到右）
- **交叉轴**：垂直于主轴的方向

---

## 容器属性

### 1. flex-direction - 排列方向

```css
.flex-container {
  flex-direction: row;           /* 默认：水平从左到右 */
  flex-direction: row-reverse;   /* 水平从右到左 */
  flex-direction: column;        /* 垂直从上到下 */
  flex-direction: column-reverse; /* 垂直从下到上 */
}
```

### 2. justify-content - 主轴对齐

```css
.flex-container {
  justify-content: flex-start;    /* 默认：左对齐 */
  justify-content: flex-end;      /* 右对齐 */
  justify-content: center;        /* 居中 */
  justify-content: space-between; /* 两端对齐，项目间距相等 */
  justify-content: space-around;  /* 项目两侧间距相等 */
  justify-content: space-evenly;  /* 项目间距完全相等 */
}
```

### 3. align-items - 交叉轴对齐

```css
.flex-container {
  align-items: stretch;        /* 默认：拉伸填满容器 */
  align-items: flex-start;     /* 交叉轴起点对齐 */
  align-items: flex-end;       /* 交叉轴终点对齐 */
  align-items: center;         /* 居中对齐 */
  align-items: baseline;       /* 基线对齐 */
}
```

### 4. flex-wrap - 换行

```css
.flex-container {
  flex-wrap: nowrap;      /* 默认：不换行，项目会压缩 */
  flex-wrap: wrap;        /* 换行 */
  flex-wrap: wrap-reverse; /* 反向换行 */
}
```

### 5. align-content - 多行对齐

```css
.flex-container {
  align-content: flex-start;
  align-content: flex-end;
  align-content: center;
  align-content: space-between;
  align-content: space-around;
  align-content: stretch;
}
```

---

## 项目属性

### 1. flex-grow - 放大比例

```css
.flex-item {
  flex-grow: 1;  /* 占据剩余空间的等份 */
}

/* 示例：三个项目分别占据 1:2:3 的剩余空间 */
.item-1 { flex-grow: 1; }
.item-2 { flex-grow: 2; }
.item-3 { flex-grow: 3; }
```

### 2. flex-shrink - 缩小比例

```css
.flex-item {
  flex-shrink: 1;  /* 默认：空间不足时缩小 */
  flex-shrink: 0;  /* 不允许缩小 */
}
```

### 3. flex-basis - 基准尺寸

```css
.flex-item {
  flex-basis: 200px;  /* 项目的基准宽度 */
}
```

### 4. flex - 简写

```css
.flex-item {
  /* flex: flex-grow flex-shrink flex-basis */
  flex: 1;           /* flex: 1 1 0% */
  flex: 1 1 auto;    /* 可放大、可缩小、基准为 auto */
  flex: 0 0 200px;   /* 不变大小，固定 200px */
}
```

### 5. align-self - 自身对齐

```css
.item {
  align-self: auto;      /* 继承容器 align-items */
  align-self: flex-start;
  align-self: flex-end;
  align-self: center;
  align-self: baseline;
  align-self: stretch;
}
```

### 6. order - 排列顺序

```css
.item-1 { order: 3; }
.item-2 { order: 1; }
.item-3 { order: 2; }
/* 显示顺序：2 -> 3 -> 1 */
```

---

## 实战案例

### 案例 1：水平垂直居中

```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

### 案例 2：导航栏

```html
<nav class="navbar">
  <div class="logo">Logo</div>
  <ul class="nav-links">
    <li><a href="#">首页</a></li>
    <li><a href="#">关于</a></li>
    <li><a href="#">文章</a></li>
  </ul>
  <div class="user-info">用户</div>
</nav>
```

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
  height: 60px;
  background: #fff;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.nav-links {
  display: flex;
  gap: 20px;
  list-style: none;
  margin: 0;
  padding: 0;
}
```

### 案例 3：卡片网格

```html
<div class="card-grid">
  <div class="card">卡片 1</div>
  <div class="card">卡片 2</div>
  <div class="card">卡片 3</div>
  <div class="card">卡片 4</div>
</div>
```

```css
.card-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.card {
  flex: 1 1 calc(25% - 20px);
  min-width: 200px;
  padding: 20px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
```

### 案例 4：圣杯布局

```html
<div class="holy-grail">
  <header>头部</header>
  <main class="content">
    <nav>侧边栏</nav>
    <article>主要内容</article>
    <aside>右侧边栏</aside>
  </main>
  <footer>底部</footer>
</div>
```

```css
.holy-grail {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.content {
  display: flex;
  flex: 1;
}

nav, aside {
  flex: 0 0 200px;
  padding: 20px;
  background: #f5f5f5;
}

article {
  flex: 1;
  padding: 20px;
}

header, footer {
  padding: 20px;
  background: #333;
  color: #fff;
}
```

---

## 常见问题

### 1. 为什么项目没有居中？

检查容器是否设置了高度：
```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;  /* 必须有高度 */
}
```

### 2. 为什么 flex: 1 不生效？

确保项目没有设置 `width` 或设置了 `flex-basis`：
```css
/* ❌ 错误 */
.item { width: 100px; flex: 1; }

/* ✅ 正确 */
.item { flex: 1; }
```

### 3. 为什么换行不起作用？

检查是否限制了换行：
```css
/* ❌ 错误 */
.container {
  display: flex;
  flex-wrap: wrap;
  width: 500px;  /* 容器宽度可能不够 */
}
```

---

## 总结

Flexbox 是现代 CSS 布局的核心技能，核心要点：

1. **display: flex** 开启弹性布局
2. **justify-content** 控制主轴对齐
3. **align-items** 控制交叉轴对齐
4. **flex-wrap** 控制换行
5. **flex** 属性控制项目伸缩

熟练掌握这些属性，你就能轻松应对 90% 的布局场景。下一篇文章我们将深入探讨 CSS Grid，让你的布局能力更上一层楼！

---

如果你喜欢这篇文章，欢迎在评论区讨论你的 Flexbox 使用经验！
