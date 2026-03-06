---
title: 'CSS Grid 完全指南：掌握二维布局神器'
description: '深入理解 CSS Grid 布局系统，通过实例学会创建复杂的二维页面布局'
pubDate: '2026-03-02'
tags: ['前端基础']
---

CSS Grid 是 CSS3 引入的二维布局系统，专门用于创建行和列组成的网格布局。与 Flexbox 的一维布局不同，Grid 能同时控制水平和垂直方向，非常适合页面整体布局。

## Grid vs Flexbox

| 特性 | Flexbox | CSS Grid |
|------|---------|----------|
| 维度 | 一维（行或列） | 二维（行和列） |
| 适用场景 | 组件内部布局 | 页面整体布局 |
| 学习曲线 | 较简单 | 稍复杂 |
| 对齐方式 | 主轴/交叉轴 | 行对齐/列对齐/单元格对齐 |

**最佳实践**：页面布局用 Grid，组件内部用 Flexbox。

---

## 基础概念

### 容器与项目

```html
<div class="grid-container">
  <div class="grid-item">1</div>
  <div class="grid-item">2</div>
  <div class="grid-item">3</div>
  <div class="grid-item">4</div>
  <div class="grid-item">5</div>
  <div class="grid-item">6</div>
</div>
```

```css
.grid-container {
  display: grid;
}
```

---

## 容器属性

### 1. grid-template-columns / rows - 定义网格

```css
.grid-container {
  /* 定义列：3列，每列 100px */
  grid-template-columns: 100px 100px 100px;
  
  /* 使用 fr 单位（比例） */
  grid-template-columns: 1fr 1fr 1fr;  /* 3等分 */
  grid-template-columns: 2fr 1fr;       /* 2:1 比例 */
  
  /* 混用单位 */
  grid-template-columns: 200px 1fr 1fr;
  
  /* repeat() 简写 */
  grid-template-columns: repeat(3, 1fr);
  
  /* auto-fill 自动填充 */
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  
  /* 定义行 */
  grid-template-rows: 100px 200px auto;
}
```

**单位说明**：
- `px` - 固定像素
- `fr` - 比例单位
- `auto` - 自动计算
- `minmax(min, max)` - 范围值
- `repeat(n, value)` - 重复

### 2. gap - 网格间距

```css
.grid-container {
  gap: 20px;           /* 行间距和列间距 */
  row-gap: 10px;       /* 仅行间距 */
  column-gap: 20px;    /* 仅列间距 */
}
```

### 3. justify-items / align-items - 单元格对齐

```css
.grid-container {
  justify-items: start;    /* 水平对齐 */
  justify-items: end;
  justify-items: center;
  justify-items: stretch;  /* 默认：拉伸填满 */
  
  align-items: start;      /* 垂直对齐 */
  align-items: end;
  align-items: center;
  align-items: stretch;
}
```

### 4. justify-content / align-content - 整个网格对齐

```css
.grid-container {
  justify-content: start;       /* 水平对齐 */
  justify-content: end;
  justify-content: center;
  justify-content: stretch;
  justify-content: space-around;
  justify-content: space-between;
  justify-content: space-evenly;
  
  align-content: start;          /* 垂直对齐 */
  align-content: end;
  align-content: center;
  align-content: stretch;
}
```

### 5. grid-template-areas - 命名区域

```css
.grid-container {
  grid-template-areas: 
    "header header header"
    "sidebar main main"
    "footer footer footer";
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

---

## 项目属性

### 1. grid-column / grid-row - 位置与跨度

```css
.item {
  /* 从第2条线开始，跨3列 */
  grid-column: 2 / span 3;
  
  /* 从第1条线到第4条线（简写） */
  grid-column: 1 / 4;
  
  /* 只写开始位置 */
  grid-column: 2;
  
  /* 跨2行 */
  grid-row: 1 / span 2;
}
```

**网格线编号**：
```
   1    2    3    4
1  ┌────┬────┬────┐
   │    │    │    │
2  ├────┼────┼────┤
   │    │    │    │
3  ├────┼────┼────┤
   │    │    │    │
4  └────┴────┴────┘
```

### 2. grid-area - 区域名称

```css
.item {
  /* 简写：row-start / column-start / row-end / column-end */
  grid-area: 1 / 1 / 3 / 3;
  
  /* 或使用命名区域 */
  grid-area: header;
}
```

### 3. justify-self / align-self - 单元格自身对齐

```css
.item {
  justify-self: start;    /* 水平 */
  justify-self: end;
  justify-self: center;
  justify-self: stretch;
  
  align-self: start;      /* 垂直 */
  align-self: end;
  align-self: center;
  align-self: stretch;
}
```

---

## 实战案例

### 案例 1：响应式卡片网格

```html
<div class="card-grid">
  <div class="card">1</div>
  <div class="card">2</div>
  <div class="card">3</div>
  <div class="card">4</div>
  <div class="card">5</div>
  <div class="card">6</div>
</div>
```

```css
.card-grid {
  display: grid;
  gap: 20px;
  /* 核心：自动填充，最小 250px，最大等分 */
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
}

.card {
  padding: 20px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
```

### 案例 2：经典博客布局

```html
<div class="blog-layout">
  <header class="header">Header</header>
  <aside class="sidebar">Sidebar</aside>
  <main class="content">Content</main>
  <footer class="footer">Footer</footer>
</div>
```

```css
.blog-layout {
  display: grid;
  grid-template-areas: 
    "header header header"
    "sidebar content content"
    "footer footer footer";
  grid-template-columns: 200px 1fr;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
  gap: 20px;
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.content { grid-area: content; }
.footer { grid-area: footer; }

/* 响应式：移动端单列 */
@media (max-width: 768px) {
  .blog-layout {
    grid-template-areas: 
      "header"
      "content"
      "sidebar"
      "footer";
    grid-template-columns: 1fr;
  }
}
```

### 案例 3：图片画廊

```html
<div class="gallery">
  <div class="gallery-item item-1">1</div>
  <div class="gallery-item item-2">2</div>
  <div class="gallery-item item-3">3</div>
  <div class="gallery-item item-4">4</div>
  <div class="gallery-item item-5">5</div>
</div>
```

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: repeat(3, 200px);
  gap: 10px;
}

.gallery-item {
  background: #ddd;
  border-radius: 8px;
}

/* 特殊布局：大图跨2列2行 */
.item-1 {
  grid-column: span 2;
  grid-row: span 2;
}

/* 第二行第一个跨2列 */
.item-4 {
  grid-column: span 2;
}
```

### 案例 4：仪表盘布局

```html
<div class="dashboard">
  <div class="stat stat-1">统计1</div>
  <div class="stat stat-2">统计2</div>
  <div class="stat stat-3">统计3</div>
  <div class="stat stat-4">统计4</div>
  <div class="chart">图表</div>
  <div class="table">表格</div>
</div>
```

```css
.dashboard {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: auto auto 1fr;
  gap: 20px;
  padding: 20px;
}

.stat {
  padding: 20px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.stat-1, .stat-2, .stat-3, .stat-4 {
  grid-column: span 1;
}

.chart {
  grid-column: span 3;
  grid-row: span 2;
  background: #fff;
  border-radius: 8px;
  min-height: 300px;
}

.table {
  grid-column: span 1;
  grid-row: span 2;
  background: #fff;
  border-radius: 8px;
}
```

---

## 常见问题

### 1. Grid 和 Flexbox 选哪个？

- **整体页面布局** → Grid
- **导航栏、卡片内部** → Flexbox
- **简单的一行或一列** → Flexbox
- **复杂的二维布局** → Grid

### 2. 如何让 Grid 居中？

```css
.container {
  display: grid;
  place-items: center;  /* 简写：justify-items + align-items */
  height: 100vh;
}
```

### 3. 为什么有间隙？

检查是否设置了 `gap`，以及容器的 padding/margin。

---

## 总结

CSS Grid 是二维布局的最佳选择：

1. **grid-template-columns/rows** 定义网格
2. **fr 单位** 灵活控制比例
3. **gap** 设置间距
4. **grid-template-areas** 直观布局
5. **grid-column/row** 精确定位

配合 Flexbox 使用，能应对几乎所有的布局场景。下一篇文章我们将学习 CSS 动画，让你的页面动起来！

---

有问题欢迎在评论区讨论！
