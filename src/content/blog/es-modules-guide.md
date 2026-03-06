---
title: '前端模块化：ES Modules 完全指南'
description: '深入理解 ES Modules 模块系统，掌握 import/export、模块解析、循环依赖等核心概念'
pubDate: '2024-01-28T00:00:00Z'
tags: ['前端基础', '工程化']
---

# 前端模块化：ES Modules 完全指南

ES Modules（ESM）是 JavaScript 官方的模块系统，是现代前端开发的基础。

## 基础语法

```javascript
// 命名导出
export const name = 'John';
export const age = 30;
export function greet() {
  return 'Hello!';
}

// 批量导出
const PI = 3.14159;
const E = 2.71828;

export { PI, E };

// 默认导出
export default class App {
  constructor() {
    this.name = 'MyApp';
  }
}

// 命名导出重命名
export { name as userName, age as userAge };

// 重新导出
export { PI } from './math.js';
export * from './utils.js';
export { default } from './component.js';
```

```html
<!-- 使用模块 -->
<script type="module">
  import { name, age } from './module.js';
  import App from './component.js';
  
  console.log(name, age);
  const app = new App();
</script>
```

## 动态导入

```javascript
// 静态导入
import { method } from './module.js';

// 动态导入
const module = await import('./module.js');
const { method } = module;

// 条件导入
async function loadFeature(flag) {
  if (flag) {
    const { heavyFeature } = await import('./heavy.js');
    return heavyFeature();
  }
  return null;
}

// 按需加载
const routes = {
  home: () => import('./pages/Home.jsx'),
  about: () => import('./pages/About.jsx'),
  contact: () => import('./pages/Contact.jsx')
};

async function loadPage(pageName) {
  const Loader = routes[pageName];
  const Page = await Loader();
  return Page.default;
}
```

## 模块解析

```javascript
// 相对导入
import utils from './utils/index.js';
import helper from './helpers/common.js';

// 绝对导入（需配置）
import api from '@/api/client';
import components from '@/components/';

// 裸导入
import React from 'react';
import lodash from 'lodash';

// 配置模块解析
// vite.config.js 或 webpack.config.js
{
  resolve: {
    alias: {
      '@': '/src',
      '@components': '/src/components',
      '@utils': '/src/utils'
    }
  }
}
```

## 模块作用域

```javascript
// moduleA.js
export let counter = 0;
export function increment() {
  counter++;
}

// moduleB.js
import { counter, increment } from './moduleA.js';

console.log(counter);  // 0
increment();
console.log(counter);  // 1

// 模块是单例
// moduleC.js 也导入同一模块，会共享状态
```

## 循环依赖

```javascript
// a.js
import { bValue } from './b.js';

export const aValue = 'A';

console.log('In A, bValue:', bValue);

// b.js  
import { aValue } from './a.js';

export const bValue = 'B';

console.log('In B, aValue:', aValue);

// main.js
import { aValue } from './a.js';

console.log('In main, aValue:', aValue);

// 执行顺序：
// 1. 编译 a.js，遇到 import b.js
// 2. 暂停 a.js，开始编译 b.js
// 3. b.js 中 import a.js（已定义，未执行）
// 4. b.js 继续执行，导出 bValue
// 5. 回到 a.js 继续执行，导出 aValue
// 6. main.js 导入并执行

// 解决方案：先导出，再使用
// a.js
export const aValue = 'A';
// 导入放在后面，或者使用 getter
import { bValue } from './b.js';
```

## 最佳实践

```javascript
// 1. 统一的导出方式
// 避免混合使用命名导出和默认导出

// ✅ 推荐：全部使用命名导出
export class User {}
export function createUser() {}

// 或全部使用默认导出
export default class User {}

// 2. 合理的模块划分
// 一个模块一个职责
// utils/
//   ├── math.js      // 数学相关
//   ├── string.js    // 字符串相关
//   ├── date.js      // 日期相关
//   └── index.js    // 统一导出

// 3. 使用 index.js 简化导入
// utils/index.js
export { add, subtract, multiply } from './math.js';
export { format, capitalize } from './string.js';

// 使用
import { add, format } from './utils.js';

// 4. barrel 文件
// components/
//   ├── Button/
//   │   ├── Button.jsx
//   │   ├── Button.css
//   │   └── index.js  // 导出 Button
//   ├── Modal/
//   │   ├── Modal.jsx
//   │   ├── Modal.css
//   │   └── index.js
//   └── index.js  // 导出所有组件

// components/index.js
export { Button } from './Button/index.js';
export { Modal } from './Modal/index.js';

// 使用
import { Button, Modal } from './components/index.js';
```
