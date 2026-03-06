---
title: 'CSS Grid 布局完全指南：二维布局神器'
description: '深入理解 CSS Grid 布局原理，掌握现代二维布局的最佳实践。'
pubDate: '2024-01-08'
tags: ['前端基础']
---

> "这个布局用 Flex 怎么都做不出来！"  
> "试试 CSS Grid？

Flex 是一维布局，Grid 是二维布局。这篇文章，帮你掌握 Grid。

## 1. 基础概念

### 1.1 Grid 术语

```css
.container {
  display: grid;
  
  /* 定义行和列 */
  grid-template-columns: 100px 100px 100px;  /* 3 列 */
  grid-template-rows: 50px 200px;            /* 2 行 */
}
```

### 1.2 轨道单位

```css
.container {
  /* fr: 比例单位 */
  grid-template-columns: 1fr 2fr 1fr;  /* 1:2:1 比例 */
  
  /* repeat: 重复 */
  grid-template-columns: repeat(3, 1fr);  /* 3 个 1fr */
  
  /* auto: 自动填充 */
  grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
  
  /* mix: 混用 */
  grid-template-columns: 100px auto 1fr;
}
```

---

## 2. 间距与对齐

### 2.1 间距

```css
.container {
  /* 行间距 */
  row-gap: 20px;
  
  /* 列间距 */
  column-gap: 10px;
  
  /* 简写 */
  gap: 20px 10px;  /* row column */
  gap: 20px;      /* 相同 */
}
```

### 2.2 对齐

```css
.container {
  /* 整个 Grid 在容器中的对齐 */
  justify-content: start | end | center | stretch | space-around | space-between | space-evenly;
  align-content: start | end | center | stretch | space-around | space-between | space-evenly;
  
  /* 单元格内容对齐 */
  justify-items: start | end | center | stretch;
  align-items: start | end | center | stretch;
}

.item {
  /* 单个项目对齐 */
  justify-self: start | end | center | stretch;
  align-self: start | end | center | stretch;
}
```

---

## 3. 区域与命名

### 3.1 命名区域

```css
.container {
  display: grid;
  grid-template-areas: 
    "header header header"
    "sidebar content content"
    "footer footer footer";
}

.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.content { grid-area: content; }
.footer  { grid-area: footer; }
```

### 3.2 命名行

```css
.container {
  display: grid;
  grid-template-columns: [start] 100px [content-start] 1fr [content-end] 100px [end];
  grid-template-rows: [top] auto [content-top] 1fr [content-bottom] auto [bottom];
}
```

---

## 4. 实战案例

### 4.1 圣杯布局

```css
.container {
  display: grid;
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto 1fr auto;
  grid-template-areas: 
    "header header header"
    "sidebar content ads"
    "footer footer footer";
  min-height: 100vh;
  gap: 10px;
}
```

### 4.2 响应式卡片

```css
.cards {
  display: grid;
  gap: 20px;
  /* 自动填充，最小 250px */
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
}
```

### 4.3 照片墙

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 100px;
  gap: 10px;
}

.gallery-item:nth-child(1) {
  grid-row: span 2;
}
.gallery-item:nth-child(4) {
  grid-column: span 2;
  grid-row: span 2;
}
```

---

## 5. 我的几点思考

1. **Flex vs Grid** — Flex 是一维（行或列），Grid 是二维（行和列）

2. **Grid 更适合整体布局** — 页面骨架、卡片网格

3. **结合使用** — Grid 做布局，Flex 做组件内部

4. **移动端** — 用 auto-fill/minmax 可以自动响应式

5. **不要过度** — 简单布局没必要用 Grid

---

## 总结

1. **grid-template** — 定义行列
2. **gap** — 间距
3. **对齐** — justify/align
4. **区域** — grid-template-areas

> Grid 就是前端的 Photoshop。

---

有问题评论区见 👍