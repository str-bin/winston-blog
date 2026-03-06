---
title: 'Node.js 事件循环与异步原理'
description: '深入理解 Node.js 事件循环、libuv、异步 I/O 和非阻塞原理'
pubDate: '2024-02-01T00:00:00Z'
tags: ['基建']
---

# Node.js 事件循环与异步原理

理解 Node.js 的事件循环是掌握异步编程的基础。

## 事件循环阶段

```javascript
// Node.js 事件循环阶段
// 1. timers - setTimeout, setInterval
// 2. pending callbacks - I/O callbacks deferred
// 3. idle, prepare - internal use
// 4. poll - retrieve new I/O events
// 5. check - setImmediate callbacks
// 6. close callbacks - close event callbacks

// 示例
const fs = require('fs');

// timers 阶段
setTimeout(() => {
  console.log('timeout');
}, 0);

// check 阶段
setImmediate(() => {
  console.log('immediate');
});

// poll 阶段
fs.readFile(__filename, () => {
  console.log('readFile');
});

// 同步代码
console.log('sync');
```

## setTimeout vs setImmediate

```javascript
// 执行顺序
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));

// 输出通常是：
// sync
// timeout
// immediate

// 但在 I/O 回调中顺序相反
fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});

// 输出：
// immediate
// timeout

// 原因：在 poll 阶段之后才是 check 阶段
```

## process.nextTick

```javascript
// process.nextTick 在当前操作完成后立即执行
console.log('start');

process.nextTick(() => {
  console.log('nextTick');
});

console.log('end');

// 输出：
// start
// end
// nextTick

// nextTick 优先级高于其他异步操作
setTimeout(() => console.log('timeout'), 0);
process.nextTick(() => console.log('nextTick'));

console.log('sync');

// 输出：
// sync
// nextTick
// timeout
```

## Promise vs nextTick

```javascript
// Microtasks 队列
// 1. process.nextTick()
// 2. Promise.then()

Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));

// 输出：
// nextTick
// promise
```

## 实际应用

```javascript
// 1. 避免阻塞主线程
function processLargeData(data) {
  return new Promise((resolve) => {
    // 分割处理
    const chunkSize = 1000;
    let index = 0;
    
    function processChunk() {
      const end = Math.min(index + chunkSize, data.length);
      
      for (; index < end; index++) {
        processItem(data[index]);
      }
      
      if (index < data.length) {
        // 让出主线程
        setImmediate(processChunk);
      } else {
        resolve();
      }
    }
    
    processChunk();
  });
}

// 2. 顺序执行异步任务
async function waterfall(tasks) {
  let results = [];
  
  for (const task of tasks) {
    results.push(await task());
  }
  
  return results;
}

// 3. 限流
class RateLimiter {
  constructor(maxPerSecond) {
    this.maxPerSecond = maxPerSecond;
    this.queue = [];
    this.processing = false;
  }
  
  async add(fn) {
    return new Promise((resolve, reject) => {
      this.queue.push({ fn, resolve, reject });
      this.process();
    });
  }
  
  async process() {
    if (this.processing) return;
    this.processing = true;
    
    while (this.queue.length > 0) {
      const { fn, resolve, reject } = this.queue.shift();
      
      try {
        const result = await fn();
        resolve(result);
      } catch (e) {
        reject(e);
      }
      
      // 限流
      await new Promise(r => setTimeout(r, 1000 / this.maxPerSecond));
    }
    
    this.processing = false;
  }
}
```
