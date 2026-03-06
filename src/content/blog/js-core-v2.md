---
title: 'JavaScript 核心概念：数据类型、变量与执行机制'
description: '深入理解 JavaScript 核心概念，包括数据类型、变量作用域、闭包、原型链等关键知识。'
pubDate: '2024-01-18'
tags: ['前端基础']
---

> 面试官："请你说说 JavaScript 的数据类型？"  
> 你："有 number、string、boolean..."  
> 面试官："然后呢？"  
> 你："...还有 object？"  
> 面试官："好的，今天先到这里。"

如果你也遇到过这种尴尬，说明 JavaScript 的数据类型系统值得重新学习。这篇文章，帮你彻底搞懂它。

## 1. 数据类型系统

JavaScript 的数据类型分为**原始类型**和**对象类型**两大类。

### 1.1 原始类型（7种）

```javascript
// 7种原始类型
let undefinedType = undefined;      // 未定义
let nullType = null;                 // 空值（历史bug，实际是对象）
let booleanType = true;              // 布尔值
let numberType = 42;                 // 数字（64位浮点数）
let bigIntType = 9007199254740991n; // 大整数
let stringType = 'Hello';            // 字符串
let symbolType = Symbol('id');        // 唯一标识符

// 用 typeof 看看它们的类型
console.log(typeof undefined);     // "undefined"
console.log(typeof null);          // "object" — 这是 JS 的历史 bug！
console.log(typeof true);          // "boolean"
console.log(typeof 42);            // "number"
console.log(typeof 42n);           // "bigint"
console.log(typeof 'Hello');       // "string"
console.log(typeof Symbol('id')); // "symbol"
```

> **注意**：`typeof null === 'object'` 是 JavaScript 诞生以来的 bug，一直没修复。判断 null 要用 `=== null`。

### 1.2 对象类型

除了原始类型，其他都是对象：

```javascript
// 常见对象类型
const arr = [1, 2, 3];           // 数组 — 其实是特殊对象
const obj = { name: 'Tom' };     // 普通对象
const fn = function() {};        // 函数 — 也是对象
const date = new Date();         // 日期对象
const reg = /abc/;              // 正则对象
const err = new Error();         // 错误对象
```

### 1.3 类型转换（最容易出错的地方）

```javascript
// 隐式类型转换 — JS 自动帮你转
console.log(1 + '2');      // "12" — 数字变字符串
console.log('5' - 2);      // 3 — 字符串变数字
console.log([] == false);  // true — 空数组转布尔
console.log([] === false); // false — 严格比较不转换

// 显式类型转换 — 自己决定怎么转
// 转字符串
String(123)        // "123"
(123).toString()  // "123"

// 转数字
Number('123')      // 123
parseInt('123')    // 123
parseFloat('1.5')  // 1.5

// 转布尔
Boolean(1)         // true
Boolean(0)         // false
Boolean(')        // false
Boolean(' ')       // true — 有空格就是 true！
```

> **黄金法则**：除了 `null`、`undefined`、``、`NaN`、`0`、`'false`，其他都是 truthy。

---

## 2. 变量与作用域

### 2.1 var、let、const 的区别

| 特性 | var | let | const |
|------|-----|-----|-------|
| 作用域 | 函数作用域 | 块级作用域 | 块级作用域 |
| 变量提升 | ✅ 有（值为 undefined） | ❌ 有暂存死区 | ❌ 有暂存死区 |
| 重复声明 | ✅ 可以 | ❌ 不可以 | ❌ 不可以 |
| 可修改 | ✅ 可以 | ✅ 可以 | ❌ 指针不可改 |

```javascript
// var — 函数作用域
function varTest() {
  if (true) {
    var x = 1;
  }
  console.log(x); // 1 — var 会"漏"出 if 块
}

// let — 块级作用域
function letTest() {
  if (true) {
    let y = 1;
  }
  // console.log(y); // ReferenceError — let 不会漏出去
}

// 变量提升
console.log(a); // undefined — var 提升了
var a = 1;

// console.log(b); // ReferenceError — let 暂时死区
let b = 1;
```

> **最佳实践**：日常开发用 `const`，需要修改变量用 `let`，**永远不要用 `var`**。

---

## 3. 执行机制

### 3.1 执行上下文

JavaScript 代码执行时，会创建**执行上下文**：

```javascript
// 全局上下文
const globalVar = '我是全局的';

function outer() {
  // outer 函数的执行上下文
  const outerVar = '我是 outer 的';
  
  function inner() {
    // inner 函数的执行上下文
    const innerVar = '我是 inner 的';
    console.log(innerVar);   // ✓ 能访问
    console.log(outerVar);  // ✓ 能访问（闭包）
    console.log(globalVar);  // ✓ 能访问
  }
  
  inner();
}

outer();
```

### 3.2 作用域链

当访问变量时，JS 会**由内向外**一层层查找：

```javascript
const a = 1;

function fn1() {
  const b = 2;
  
  function fn2() {
    const c = 3;
    console.log(c); // 3 — 就近原则
    console.log(b); // 2 — 找不到向外找
    console.log(a); // 1 — 再向外找
    // console.log(d); // ReferenceError — 找不到就报错
  }
  
  fn2();
}

fn1();
```

---

## 4. 闭包 — 最重要的概念

### 4.1 什么是闭包？

**闭包 = 函数 + 记住函数创建时的变量**

```javascript
function createCounter() {
  let count = 0; // 私有变量
  
  return {
    increment() {
      count++;
      return count;
    },
    decrement() {
      count--;
      return count;
    },
    getCount() {
      return count;
    }
  };
}

const counter = createCounter();
console.log(counter.getCount()); // 0
console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.decrement()); // 1
// counter.count 访问不到！这就是闭包的威力
```

### 4.2 闭包的经典面试题

```javascript
// 经典问题：输出是什么？
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 输出：3 3 3 — var 是函数作用域，i 变成了 3

// 解决方案 1：用 let
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 输出：0 1 2 — let 是块级作用域，每次循环都是新变量

// 解决方案 2：用闭包
for (var i = 0; i < 3; i++) {
  ((j) => {
    setTimeout(() => console.log(j), 100);
  })(i);
}
// 输出：0 1 2 — 立即执行函数捕获了当前 i 的值
```

---

## 5. 原型链 — 继承的基础

### 5.1 对象都有原型

```javascript
const obj = { name: 'Tom' };

// 对象的原型
console.log(obj.__proto__);           // Object.prototype
console.log(obj.__proto__ === Object.prototype); // true

// 原型上的方法都能用
console.log(obj.toString());           // "[object Object]"
console.log(obj.hasOwnProperty('name')); // true
```

### 5.2 原型链

```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.sayHello = function() {
  return `Hello, I'm ${this.name}`;
};

const tom = new Person('Tom');
console.log(tom.name);        // "Tom" — 自己有的属性
console.log(tom.sayHello());  // "Hello, I'm Tom" — 原型上的方法
console.log(tom.__proto__ === Person.prototype); // true
```

### 5.3 ES6 class 语法糖

```javascript
class Person {
  constructor(name) {
    this.name = name;
  }
  
  sayHello() {
    return `Hello, I'm ${this.name}`;
  }
  
  static create(name) {
    return new Person(name);
  }
}

const tom = new Person('Tom');
console.log(tom.sayHello()); // "Hello, I'm Tom"
```

---

## 总结

今天我们学习了 JavaScript 核心概念：

1. **数据类型**：7种原始类型 + 对象类型，类型转换要小心
2. **变量作用域**：用 `const` > `let` > `var`
3. **执行机制**：执行上下文 + 作用域链
4. **闭包**：函数记住创建时的变量，经典面试题要会做
5. **原型链**：JS 继承的基础，class 只是语法糖

> 回到开头的面试题，现在你能说出完整的答案了吗？

---

**扩展阅读**：
- [MDN JavaScript 指南](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide)
- 《你不知道的 JavaScript》系列

**下期预告**：异步编程——回调、Promise、async/await 的演进史

---

如果觉得有帮助，点个赞 👍 有问题评论区见！
