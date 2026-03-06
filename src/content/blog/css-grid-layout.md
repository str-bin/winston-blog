---
title: 'CSS Grid 布局完全指南'
description: '深入掌握 CSS Grid 布局系统，学习二维布局、响应式设计、网格模板等核心技术'
pubDate: '2024-01-25T00:00:00Z'
tags: ['前端基础']
---

# CSS Grid 布局完全指南

CSS Grid 是现代网页布局的强大工具，特别适合二维布局。

## 基础概念

```css
/* 基础网格容器 */
.container {
  display: grid;
  
  /* 定义列和行 */
  grid-template-columns: 1fr 1fr 1fr;  /* 三列等宽 */
  grid-template-rows: 100px 200px;    /* 两行固定高度 */
  
  /* 行列间距 */
  gap: 20px;
  column-gap: 20px;
  row-gap: 20px;
}

/* 网格项 */
.item {
  /* 指定位置 */
  grid-column: 1 / 3;  /* 从第1列到第3列 */
  grid-row: 1 / 2;    /* 第1行 */
  
  /* 或使用命名区域 */
  grid-area: header;
}
```

## 响应式网格

```css
/* 响应式网格 - 自动列数 */
.responsive-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 1rem;
}

/* 响应式布局示例 */
.page-layout {
  display: grid;
  grid-template-areas: 
    "header header header"
    "sidebar main aside"
    "footer footer footer";
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}

@media (max-width: 768px) {
  .page-layout {
    grid-template-areas: 
      "header"
      "main"
      "footer";
    grid-template-columns: 1fr;
  }
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.aside { grid-area: aside; }
.footer { grid-area: footer; }
```

## 网格模板区域

```css
/* 复杂布局 */
.dashboard {
  display: grid;
  grid-template-areas: 
    "logo nav nav"
    "sidebar stats chart"
    "sidebar recent activity";
  grid-template-columns: 250px 1fr 1fr;
  grid-template-rows: 60px 1fr 1fr;
  gap: 1rem;
  height: 100vh;
}

.logo { grid-area: logo; }
.nav { grid-area: nav; }
.sidebar { grid-area: sidebar; }
.stats { grid-area: stats; }
.chart { grid-area: chart; }
.recent { grid-area: recent; }
.activity { grid-area: activity; }
```

## 高级技巧

```css
/* 自动填充与自动适应 */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
}

/* 使用 minmax */
.flexible-grid {
  display: grid;
  grid-template-columns: 
    minmax(100px, 1fr) 
    minmax(200px, 2fr) 
    minmax(100px, 1fr);
}

/* 命名网格线 */
.named-grid {
  display: grid;
  grid-template-columns: 
    [start] 100px [content-start] 1fr [content-end] 100px [end];
  grid-template-rows: 
    [top] auto [content] 1fr [bottom];
}

.box {
  grid-column: content-start / content-end;
  grid-row: top / bottom;
}

/* 对齐 */
.align-grid {
  display: grid;
  grid-template-columns: repeat(3, 100px);
  grid-template-rows: repeat(3, 100px);
  
  /* 整个网格对齐 */
  justify-content: center;  /* start, end, center, stretch, space-around, space-between, space-evenly */
  align-content: center;
  
  /* 单元格对齐 */
  justify-items: center;  /* start, end, center, stretch */
  align-items: center;
}

.cell {
  justify-self: start;
  align-self: end;
}
```
