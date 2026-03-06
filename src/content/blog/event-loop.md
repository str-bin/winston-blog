---
title: '事件循环机制：宏任务与微任务的深度解析'
description: '彻底理解 JavaScript 事件循环机制，掌握宏任务、微任务的执行顺序和原理。'
pubDate: '2024-01-15'
tags: ['前端基础']
---

> 面试官："setTimeout 是异步的吗？"  
> 你："是的。"  
> 面试官："那 Promise 呢？"  
> 你："...也是异步的。"  
> 面试官："它们执行顺序一样吗？"  
> 你："..."

如果你不确定答案，这篇文章就是为你写的。事件循环是 JavaScript 最核心的机制之一，面试必问。

## 1. 为什么需要事件循环？

### 1.1 JavaScript 是单线程的

JavaScript 是一门**单线程**语言，同一时间只能做一件事：

```javascript
console.log('1');

// 这段代码会卡住浏览器 3 秒
const start = Date.now();
while (Date.now() - start < 3000) {
  // 阻塞中...
}

console.log('2'); // 3 秒后才执行
```

单线程的好处：不用考虑多线程的锁、死锁问题。  
坏处：一旦遇到耗时操作，浏览器就会卡死。

### 1.2 事件循环的诞生

为了让 JavaScript 不阻塞，浏览器提供了**事件循环**机制：

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   主线程    │────▶│  任务队列    │────▶│  执行结果   │
│  (JS 代码)  │     │ (Callback)  │     │             │
└─────────────┘     └─────────────┘     └─────────────┘
       │                   ▲
       │                   │
       └───────────────────┘
            事件循环
```

**核心思路**：把耗时操作交给浏览器，JS 只负责回调。

---

## 2. 宏任务 vs 微任务

### 2.1 两者区别

| 特性 | 宏任务 (Macrotask) | 微任务 (Microtask) |
|------|---------------------|---------------------|
| 包含 | setTimeout、setInterval、I/O、UI渲染 | Promise、async/await、MutationObserver |
| 执行时机 | 每次事件循环结束后 | 每次宏任务结束后、下一个宏任务开始前 |
| 数量 | 每次执行 1 个 | 全部执行完 |
| 阻塞 | 会阻塞渲染 | 不会阻塞渲染 |

### 2.2 代码验证

```javascript
console.log('1. 同步代码 start');

setTimeout(() => {
  console.log('2. setTimeout - 宏任务');
}, 0);

Promise.resolve().then(() => {
  console.log('3. Promise - 微任务1');
}).then(() => {
  console.log('4. Promise - 微任务2');
});

console.log('5. 同步代码 end');

// 输出顺序：1 → 5 → 3 → 4 → 2
```

**为什么？**

```
同步代码        → 1, 5
    ↓
微任务队列     → 3, 4（全部执行完）
    ↓
宏任务队列     → 2
```

### 2.3 完整执行流程

```javascript
console.log('--- start ---');

setTimeout(() => {
  console.log('1. setTimeout 宏任务');
  
  Promise.resolve().then(() => {
    console.log('2. setTimeout 里的 Promise 微任务');
  });
}, 0);

Promise.resolve().then(() => {
  console.log('3. 第一个 Promise 微任务');
});

console.log('--- end ---');

// 输出：
// --- start ---
// --- end ---
// 3. 第一个 Promise 微任务
// 1. setTimeout 宏任务
// 2. setTimeout 里的 Promise 微任务
```

---

## 3. async/await 的本质

### 3.1 async = Promise

```javascript
// 这两种写法等价
async function fn() {
  return 1;
}

function fn() {
  return Promise.resolve(1);
}
```

### 3.2 await = then

```javascript
// 这两种写法等价
async function fn() {
  const res = await fetch('/api');
  const data = await res.json();
  return data;
}

function fn() {
  return fetch('/api')
    .then(res => res.json())
    .then(data => data);
}
```

### 3.3 重要：await 之后的代码

```javascript
async function demo() {
  console.log('1'); // 同步
  
  const res = await fetch('/api');
  console.log('2'); // 这行代码相当于 Promise.then 的回调
  
  return res;
}

console.log('3');
demo();
console.log('4');

// 执行顺序：3 → 1 → 4 → 2
// 因为 await 后面的代码是微任务！
```

---

## 4. 经典面试题

### 4.题一：循环打印

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 输出：3 3 3

for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 输出：0 1 2
```

**为什么？**
- var 是函数作用域，循环结束后 i = 3
- let 是块级作用域，每次循环都是新变量

### 4.2 题二：async 顺序

```javascript
async function async1() {
  console.log('1'); // 同步
  await async2();
  console.log('2'); // 微任务
}

async function async2() {
  console.log('3'); // 同步
}

console.log('4');

setTimeout(() => console.log('5'), 0);

async1();

new Promise((resolve) => {
  console.log('6'); // 同步
  resolve();
}).then(() => {
  console.log('7'); // 微任务
});

console.log('8');

// 输出顺序：4, 1, 3, 8, 6, 2, 7, 5
```

---

## 5. 实际开发中的应用

### 5.1 区分宏任务和微任务

```javascript
// ✅ 宏任务：需要等待当前帧渲染后执行
setTimeout(() => console.log('timeout'), 0);
setInterval(() => console.log('interval'), 0);

// ✅ 微任务：尽快执行，不阻塞渲染
Promise.resolve().then(() => console.log('promise'));
queueMicrotask(() => console.log('microtask'));

// ✅ requestAnimationFrame：下次渲染前执行
requestAnimationFrame(() => console.log('rAF'));
```

### 5.2 合理使用微任务

```javascript
// ❌ 避免在微任务里做耗时操作
Promise.resolve().then(() => {
  // 这会阻塞后续微任务
  heavyCalculation();
});

// ✅ 用 setTimeout 拆分任务
Promise.resolve().then(() => {
  setTimeout(() => heavyCalculation(), 0);
});
```

---

## 6. 我的思考

事件循环看似简单，但理解它的执行顺序是进阶 JavaScript 的必经之路。

**我的几点思考**：

1. **Promise 比 setTimeout 快** — 因为微任务在宏任务之前执行，有时候 Promise 能解决 setTimeout 的时序问题

2. **await 后面是同步代码** — 很多人以为 await 后面的代码会晚执行，其实它是"同步执行，微任务返回"

3. **Vue 的 nextTick 原理** — Vue 2 用 Promise.then + setTimeout 兜底，Vue 3 用 Promise.then，就是利用微任务优先执行

4. **面试常考** — 事件循环是区分"会用 JS"和"懂 JS"的分水岭

---

## 总结

1. **事件循环** = 主线程 + 任务队列的循环机制
2. **宏任务** = setTimeout、setInterval、I/O、UI渲染
3. **微任务** = Promise、async/await、MutationObserver
4. **执行顺序** = 同步 → 微任务 → 宏任务

> 现在回到开头的问题：setTimeout 和 Promise 都是异步的，但 Promise 是微任务，会先执行。

---

**扩展阅读**：
- [Jake Archibald: In The Loop](https://www.youtube.com/watch?v=cCOL7MC4Pl0) — 视频讲解事件循环
- [MDN: 事件循环](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/EventLoop)

有问题评论区见 👍