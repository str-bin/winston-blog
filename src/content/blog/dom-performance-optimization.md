---
title: 'DOM 性能优化：减少重排与重绘'
description: '深入理解浏览器渲染原理，学习如何优化 DOM 操作以提升页面性能'
pubDate: '2024-01-30T00:00:00Z'
tags: ['性能']
---

# DOM 性能优化：减少重排与重绘

理解浏览器渲染机制是性能优化的基础。

## 渲染过程

```javascript
// 浏览器渲染流程
// 1. HTML 解析 -> DOM 树
// 2. CSS 解析 -> CSSOM 树
// 3. DOM + CSSOM -> Render 树
// 4. Layout（布局/重排）- 计算每个节点位置和大小
// 5. Paint（重绘）- 绘制像素
// 6. Composite（合成）- 合并图层

// 触发重排（Layout）的操作：
// 添加/删除元素
// 改变元素位置
// 改变元素尺寸（width, height, padding, margin）
// 获取布局信息（offsetLeft, scrollTop, getComputedStyle）

// 触发重绘（Paint）的操作：
// 改变颜色（color, background-color）
// 改变边框样式
// 改变阴影
// 改变可见性（visibility）
```

## 优化策略

```javascript
// 1. 批量修改 DOM
// ❌ 每次修改都触发重排
const ul = document.getElementById('list');
for (let i = 0; i < 10; i++) {
  const li = document.createElement('li');
  li.textContent = i;
  ul.appendChild(li);  // 10次重排
}

// ✅ 使用 DocumentFragment
const fragment = document.createDocumentFragment();
for (let i = 0; i < 10; i++) {
  const li = document.createElement('li');
  li.textContent = i;
  fragment.appendChild(li);
}
ul.appendChild(fragment);  // 1次重排

// ✅ 或先隐藏，修改后显示
ul.style.display = 'none';
for (let i = 0; i < 10; i++) {
  ul.appendChild(createLi(i));
}
ul.style.display = 'block';  // 2次重排
```

```javascript
// 2. 使用 CSS 类批量修改
// ❌
element.style.width = '100px';
element.style.height = '100px';
element.style.color = 'red';

// ✅
.element {
  width: 100px;
  height: 100px;
  color: red;
}
element.classList.add('element');
```

```javascript
// 3. 缓存布局信息
// ❌ 每次都触发重排
for (let i = 0; i < 100; i++) {
  element.style.top = element.offsetTop + i + 'px';  // 100次重排
}

// ✅ 缓存
let top = element.offsetTop;
for (let i = 0; i < 100; i++) {
  top += i;
}
element.style.top = top + 'px';  // 1次重排

// ✅ 使用 transform
element.style.transform = 'translateY(0)';  // 不触发重排
```

```javascript
// 4. 使用 will-change
// 告诉浏览器即将变化
.element {
  will-change: transform;
  /* 或 */
  transform: translateZ(0);  // 创建新图层
}
```

```javascript
// 5. 虚拟列表
class VirtualList {
  constructor(container, items, itemHeight) {
    this.container = container;
    this.items = items;
    this.itemHeight = itemHeight;
    this.render();
  }
  
  render() {
    const scrollTop = this.container.scrollTop;
    const visibleHeight = this.container.clientHeight;
    
    const startIndex = Math.floor(scrollTop / this.itemHeight);
    const endIndex = Math.ceil((scrollTop + visibleHeight) / this.itemHeight);
    
    const visibleItems = this.items.slice(startIndex, endIndex);
    
    // 渲染可见项
    const fragment = document.createDocumentFragment();
    visibleItems.forEach((item, i) => {
      const el = document.createElement('div');
      el.textContent = item;
      el.style.position = 'absolute';
      el.style.top = (startIndex + i) * this.itemHeight + 'px';
      el.style.height = this.itemHeight + 'px';
      fragment.appendChild(el);
    });
    
    this.container.innerHTML = ';
    this.container.appendChild(fragment);
  }
}
```

## requestAnimationFrame

```javascript
// 使用 requestAnimationFrame
function animate() {
  // 在下一帧执行
  requestAnimationFrame(() => {
    element.style.transform = `translateX(${x}px)`;
  });
}

// 批量更新
let updates = [];
function queueUpdate(callback) {
  updates.push(callback);
}

function flushUpdates() {
  requestAnimationFrame(() => {
    updates.forEach(cb => cb());
    updates = [];
  });
}
```
