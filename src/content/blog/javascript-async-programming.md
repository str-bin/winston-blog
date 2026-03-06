---
title: 'Promise 深度解析：从回调地狱到 async/await'
description: '深入理解 Promise 的原理与异步编程，包括手写 Promise 和常见面试题。'
pubDate: '2024-01-12'
tags: ['前端基础']
---

> "Promise 是异步的"  
> "async/await 是同步的写法，异步的本质"

这两句话看似矛盾，但都是对的。这篇文章，帮你彻底搞懂异步编程。

## 1. 回调地狱

### 1.1 回调的问题

```javascript
// ❌ 回调地狱
getData(function(a) {
  getMoreData(a, function(b) {
    getEvenMoreData(b, function(c) {
      getFinalData(c, function(d) {
        console.log(d);
      });
    });
  });
});
```

> **我的思考**：回调就像**回调函数**——你帮我查数据，查完**回调**通知我。问题是嵌套一多，就成了**回调地狱**。

---

## 2. Promise 基础

### 2.1 Promise 三种状态

```javascript
const promise = new Promise((resolve, reject) => {
  // pending: 进行中
  // fulfilled: 成功
  // rejected: 失败
  
  // 成功
  resolve('结果');
  
  // 失败
  // reject(new Error('错误'));
});

promise
  .then(result => console.log(result))  // 成功处理
  .catch(err => console.error(err))     // 失败处理
  .finally(() => console.log('完成')); // 无论如何都执行
```

### 2.2 Promise 链式调用

```javascript
// ✅ 链式调用，扁平化
fetch('/api/user')
  .then(res => res.json())
  .then(user => fetch(`/api/posts/${user.id}`))
  .then(res => res.json())
  .then(posts => console.log(posts))
  .catch(err => console.error(err));
```

---

## 3. Promise 静态方法

### 3.1 Promise.all

```javascript
// 并行执行，全部完成
const promise1 = fetch('/api/users');
const promise2 = fetch('/api/posts');
const promise3 = fetch('/api/comments');

Promise.all([promise1, promise2, promise3])
  .then(([users, posts, comments]) => {
    console.log(users, posts, comments);
  });

// 一个失败，整体失败
// 用 Promise.allSettled 可以不失败
Promise.allSettled([promise1, promise2, promise3])
  .then(results => {
    // 每个都有 { status: 'fulfilled'|'rejected', value|reason }
  });
```

### 3.2 Promise.race

```javascript
// 谁先完成用谁
Promise.race([
  fetch('/api/fast'),
  new Promise((_, reject) => 
    setTimeout(() => reject(new Error('timeout')), 5000)
])
])
.then(result => console.log(result))
.catch(err => console.log('超时或失败'));
```

### 3.3 Promise.any

```javascript
// 谁先成功用谁
Promise.any([
  fetch('/api/primary'),
  fetch('/api/backup'),
  fetch('/api/backup2')
])
.then(result => console.log(result))
.catch(err => console.log('全部失败'));
```

---

## 4. async/await 语法糖

### 4.1 基本用法

```javascript
// Promise 写法
function getData() {
  return fetch('/api/data')
    .then(res => res.json());
}

// async/await 写法（更像是同步代码）
async function getData() {
  const res = await fetch('/api/data');
  const data = await res.json();
  return data;
}
```

### 4.2 错误处理

```javascript
// ❌ 不处理错误
async function getData() {
  const res = await fetch('/api/data');
  return res.json();
}

// ✅ 用 try-catch
async function getData() {
  try {
    const res = await fetch('/api/data');
    return await res.json();
  } catch (err) {
    console.error('请求失败:', err);
    return null;
  }
}
```

---

## 5. 手写 Promise

### 5.1 简易版 Promise

```javascript
class MyPromise {
  constructor(executor) {
    this.state = 'pending';
    this.value = undefined;
    this.onFulfilledCallbacks = [];
    this.onRejectedCallbacks = [];
    
    const resolve = (value) => {
      if (this.state === 'pending') {
        this.state = 'fulfilled';
        this.value = value;
        this.onFulfilledCallbacks.forEach(cb => cb(value));
      }
    };
    
    const reject = (reason) => {
      if (this.state === 'pending') {
        this.state = 'rejected';
        this.value = reason;
        this.onRejectedCallbacks.forEach(cb => cb(reason));
      }
    };
    
    try {
      executor(resolve, reject);
    } catch (err) {
      reject(err);
    }
  }
  
  then(onFulfilled, onRejected) {
    return new MyPromise((resolve, reject) => {
      if (this.state === 'fulfilled') {
        const result = onFulfilled(this.value);
        resolve(result);
      } else if (this.state === 'rejected') {
        onRejected && onRejected(this.value);
      } else {
        this.onFulfilledCallbacks.push(onFulfilled);
        this.onRejectedCallbacks.push(onRejected);
      }
    });
  }
}
```

---

## 6. 常见面试题

### 6.1 题一：Promise 顺序

```javascript
const promise = new Promise((resolve, reject) => {
  reject('Err');
});

promise
  .then(() => console.log('1'))   // 不执行
  .catch(() => console.log('2'))   // 执行
  .then(() => console.log('3'));    // 执行

// 输出: 2 3
```

### 6.2 题二：async 执行顺序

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
async1();
console.log('5');

// 输出: 4 1 3 5 2
```

---

## 7. 我的几点思考

1. **async/await 是语法糖** — 本质还是 Promise，编译后就是一堆 .then

2. **不要滥用 async/await** — 多个无关请求用 `Promise.all` 并行更快

3. **try-catch 要配对使用** — async 函数最好都包上 try-catch

4. **Promise 不是银弹** — 只是解决回调地狱，Generator + Co 才是完全体（不过 async 出来了）

5. **事件循环是基础** — Promise 是微任务，这点要牢记

---

## 总结

1. **Promise** — 状态机，链式调用
2. **静态方法** — all、race、any、allSettled
3. **async/await** — Promise 的语法糖
4. **手写 Promise** — 理解原理

> 现在你能回答面试官的问题了吗？

---

有问题评论区见 👍