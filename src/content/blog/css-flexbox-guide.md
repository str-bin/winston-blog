---
title: 'CSS Flexbox完全指南：布局神器'
description: 'Flexbox完全指南：容器属性、项目属性、实战布局'
pubDate: '2024-02-07'
tags: ['前端基础']
---

# CSS Flexbox完全指南

## 场景引入

"垂直居中怎么这么难！"
"三栏布局怎么写？"
"响应式布局好麻烦！"

Flexbox可以轻松解决这些问题！

---

## 一、容器属性

### 1.1 主轴方向

```css
/* 从左到右 */
flex-direction: row;

/* 从右到左 */
flex-direction: row-reverse;

/* 从上到下 */
flex-direction: column;

/* 从下到上 */
flex-direction: column-reverse;
```

### 1.2 主轴对齐

```css
/* 居中 */
justify-content: center;

/* 两端对齐 */
justify-content: space-between;

/* 等间距 */
justify-content: space-around;

/* 等间距（包含边缘） */
justify-content: space-evenly;
```

### 1.3 交叉轴对齐

```css
/* 居中 */
align-items: center;

/* 顶部对齐 */
align-items: flex-start;

/* 底部对齐 */
align-items: flex-end;

/* 基线对齐 */
align-items: baseline;
```

---

## 二、项目属性

### 2.1 放大缩小

```css
/* 放大 */
flex-grow: 1;

/* 缩小 */
flex-shrink: 0;

/* 基准宽度 */
flex-basis: 200px;
```

### 2.2 简写

```css
/* flex: grow shrink basis */
flex: 1 0 auto;
```

---

## 三、实战布局

### 3.1 垂直居中

```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

### 3.2 三栏布局

```css
.container {
  display: flex;
}

.sidebar {
  width: 200px;
  flex-shrink: 0;
}

.content {
  flex: 1;
}

.rightbar {
  width: 200px;
  flex-shrink: 0;
}
```

---

## 总结

Flexbox是现代布局的核心！

**有问题评论区见！点赞 👍**