---
title: 'Node.js 事件循环深度解析：异步 I/O 核心原理'
description: '深入理解 Node.js 事件循环机制，掌握异步编程与性能优化。'
pubDate: '2024-02-15'
tags: ['基建']
---

> "Node.js 是单线程，为什么还能高并发？"

这篇文章，帮你理解 Node.js 的核心。

## 1. 事件循环是什么？

### 1.1 核心概念

```
┌───────────────────────────┐
│        Timers           │ ← setTimeout, setInterval
├───────────────────────────┤
│     Pending callbacks   │ ← I/O 延迟调用
├───────────────────────────┤
│       Idle, prepare     │ ← 内部使用
├───────────────────────────┤
│         Poll           │ ← 获取新 I/O 事件
├───────────────────────────┤
│         Check          │ ← setImmediate
├───────────────────────────┤
│      Close callbacks    │ ← socket.on('close')
└───────────────────────────┘
```

> **我的理解**：事件循环就是**轮询**——不断检查有没有待处理的任务，有就执行。

---

## 2. 宏任务 vs 微任务

### 2.1 执行顺序

```javascript
console.log('1. 同步代码');

setTimeout(() => console.log('2. setTimeout'), 0);
setImmediate(() => console.log('3. setImmediate'));

Promise.resolve().then(() => console.log('4. Promise'));
process.nextTick(() => console.log('5. nextTick'));

// 输出顺序：
// 1. 同步代码
// 5. nextTick（最快）
// 4. Promise
// 2. setTimeout 或 3. setImmediate（不确定）
```

### 2.2 process.nextTick

```javascript
Promise.resolve().then(() => console.log('promise'));

process.nextTick(() => console.log('nextTick'));

// nextTick 比 Promise.then 更快！
// 输出: nextTick → promise
```

---

## 3. 常见面试题

### 3.1 题一

```javascript
setTimeout(() => console.log('timeout'), 0);

Promise.resolve().then(() => console.log('promise'));

console.log('sync');

// 输出: sync → promise → timeout
```

### 3.2 题二

```javascript
const fs = require('fs');

fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
  process.nextTick(() => console.log('nextTick'));
});

// 回调在 Poll 阶段被调用
// 输出: nextTick → immediate → timeout
```

---

## 4. 阻塞事件循环

### 4.1 同步代码问题

```javascript
// ❌ 阻塞主线程
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}
fibonacci(40); // 卡住！

// ✅ 用 setTimeout 让出
function fibonacci(n) {
  // 改用循环
}
```

### 4.2 解决方案

```javascript
// 1. 进程多开
const cluster = require('cluster');
const numCPUs = require('os').cpus().length;

if (cluster.isMaster) {
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
}

// 2. Worker Threads
const { Worker } = require('worker_threads');
const worker = new Worker('./heavy-task.js');
```

---

## 5. 我的几点思考

1. **事件循环是 Node.js 的核心** — 理解了才能写出高性能代码

2. **nextTick 和 Promise** — 微任务别放太多，会阻塞

3. **I/O 是非阻塞的** — 但同步代码会阻塞

4. **setTimeout vs setImmediate** — 在 I/O 回调中，immediate 更先

5. **Node 18 内置 fetch** — 终于原生支持了

---

## 总结

1. **事件循环** — 6 个阶段
2. **微任务** — nextTick > Promise
3. **宏任务** — timer → poll → check
4. **不要阻塞** — 用 Worker Threads

> Node.js 的高效就来自于事件循环。

---

有问题评论区见 👍