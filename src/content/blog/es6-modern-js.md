---
title: 'ES6+现代JavaScript完全指南'
description: '全面掌握ES6到ES2023的现代JavaScript特性，包括解构、箭头函数、类、模块、代理、装饰器等。'
pubDate: '2024-01-20'
tags: ['前端基础']
---

# ES6+现代JavaScript完全指南

ES6（ECMAScript 2015）是JavaScript历史上最重要的更新，引入了大量改变游戏规则的新特性。此后每年都有新特性加入，使JavaScript变得更加强大和优雅。本文将全面介绍ES6到ES2023的核心特性。

## 变量声明：let与const

### let声明

```javascript
// let 声明块级作用域变量
{
  let blockScoped = '只在块内有效';
  console.log(blockScoped);
}
// console.log(blockScoped); // ReferenceError

// let 避免循环闭包问题
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 输出: 0, 1, 2 (var会输出: 3, 3, 3)

// let 不存在变量提升
// console.log(hoisted); // ReferenceError
let hoisted = 'error';
```

### const声明

```javascript
// const 声明常量
const PI = 3.14159;
const CONFIG = {
  apiUrl: 'https://api.example.com'
};

// const 对象可以修改属性，但不能重新赋值
const obj = { name: 'test' };
obj.name = 'modified'; // ✓ 允许
// obj = {}; // SyntaxError

// 冻结对象
const frozen = Object.freeze({ value: 1 });
// frozen.value = 2; // 在严格模式下报错

// const 数组
const arr = [1, 2, 3];
arr.push(4); // ✓ 允许
// arr = []; // SyntaxError
```

## 箭头函数

### 基本语法

```javascript
// 完整语法
const add = (a, b) => {
  return a + b;
};

// 简写 - 隐式返回
const multiply = (a, b) => a * b;

// 单参数可以省略括号
const square = x => x * x;

// 无参数
const getRandom = () => Math.random();

// 多行函数体需要return
const process = (data) => {
  const result = data.map(x => x * 2);
  return result.filter(x => x > 5);
};
```

### 箭头函数特性

```javascript
// 1. 词法this绑定
function Timer() {
  this.time = 0;
  
  // 错误：setTimeout回调中的this指向window
  // setTimeout(function() { console.log(this.time); }, 1000);
  
  // 正确：箭头函数继承外层this
  setTimeout(() => {
    console.log(this.time);
  }, 1000);
}

const timer = new Timer();

// 2. 没有arguments
const fn = () => {
  // console.log(arguments); // ReferenceError
};

// 使用rest参数代替
const fn2 = (...args) => console.log(args);

// 3. 不能作为构造函数
const Person = (name) => {
  this.name = name;
};
// new Person('John'); // TypeError
```

### 实际应用

```javascript
// 数组方法中的箭头函数
const numbers = [1, 2, 3, 4, 5];

// map
const doubled = numbers.map(n => n * 2);

// filter
const evens = numbers.filter(n => n % 2 === 0);

// reduce
const sum = numbers.reduce((acc, n) => acc + n, 0);

// find / findIndex
const found = numbers.find(n => n > 3);
const index = numbers.findIndex(n => n > 3);

// every / some
const allPositive = numbers.every(n => n > 0);
const hasNegative = numbers.some(n => n < 0);

// 链式调用
const result = numbers
  .filter(n => n % 2 === 0)
  .map(n => n * 2)
  .reduce((a, b) => a + b, 0);
```

## 解构赋值

### 数组解构

```javascript
// 基本用法
const [a, b, c] = [1, 2, 3];
// a = 1, b = 2, c = 3

// 跳过元素
const [first, , third] = [1, 2, 3];
// first = 1, third = 3

// 剩余模式
const [head, ...tail] = [1, 2, 3, 4];
// head = 1, tail = [2, 3, 4]

// 默认值
const [x, y = 10] = [5];
// x = 5, y = 10

// 交换变量
let a = 1, b = 2;
[a, b] = [b, a];
// a = 2, b = 1

// 嵌套解构
const [first, [second, third]] = [1, [2, 3]];

// 忽略返回值
const [, , thirdValue] = getCoordinates();
```

### 对象解构

```javascript
// 基本用法
const { name, age } = { name: 'John', age: 30 };

// 重命名
const { name: userName, age: userAge } = { name: 'John', age: 30 };
// userName = 'John', userAge = 30

// 默认值
const { name, role = 'user' } = { name: 'John' };

// 嵌套解构
const {
  user: {
    profile: { email }
  }
} = {
  user: {
    profile: { email: 'john@example.com' }
  }
};

// 在函数参数中使用
function greet({ name, age }) {
  return `Hello, ${name}! You are ${age} years old.`;
}

greet({ name: 'John', age: 30 });

// 剩余模式
const { a, b, ...rest } = { a: 1, b: 2, c: 3, d: 4 };
// a = 1, b = 2, rest = { c: 3, d: 4 }
```

### 实际应用

```javascript
// 模块导入
// import { Component, useState } from 'react';

// 配置对象
function createUser({ name, age, role = 'user' }) {
  return { name, age, role, createdAt: new Date() };
}

// React Hooks
const [state, setState] = useState(initialState);

// 处理API响应
const { data: { user, posts }, error } = response;
```

## 模板字符串

```javascript
// 基本用法
const name = 'World';
const greeting = `Hello, ${name}!`;

// 多行字符串
const html = `
  <div class="card">
    <h2>${title}</h2>
    <p>${content}</p>
  </div>
`;

// 表达式求值
const a = 5, b = 10;
console.log(`${a} + ${b} = ${a + b}`);

// 调用函数
const formatName = (name) => name.toUpperCase();
console.log(`Hello, ${formatName('world')}`);

// 条件表达式
const status = 'loading';
console.log(`Status: ${status === 'loading' ? '加载中...' : '完成'}`);
```

## Symbol

```javascript
// 创建Symbol
const sym1 = Symbol('description');
const sym2 = Symbol('description');
console.log(sym1 === sym2); // false - 每个Symbol唯一

// Symbol作为对象属性
const obj = {
  [Symbol('id')]: 1,
  name: 'Test'
};

// Symbol.for - 全局Symbol注册表
const globalSym = Symbol.for('shared');
const anotherGlobalSym = Symbol.for('shared');
console.log(globalSym === anotherGlobalSym); // true

// 常用内置Symbol
// Symbol.iterator
const iterable = {
  [Symbol.iterator]() {
    let step = 0;
    return {
      next() {
        step++;
        if (step <= 3) {
          return { value: step, done: false };
        }
        return { value: undefined, done: true };
      }
    };
  }
};

for (const item of iterable) {
  console.log(item); // 1, 2, 3
}

// Symbol.toStringTag
const customObj = {
  [Symbol.toStringTag]: 'MyObject'
};
console.log(customObj.toString()); // [object MyObject]
```

## Set和Map

### Set

```javascript
// 创建Set
const set = new Set([1, 2, 3, 2, 1]);
console.log([...set]); // [1, 2, 3]

// 添加元素
set.add(4);
set.add(2); // 重复元素被忽略

// 删除元素
set.delete(4);

// 检查元素
set.has(2); // true

// 获取大小
set.size; // 3

// 遍历
for (const item of set) {
  console.log(item);
}

set.forEach(value => console.log(value));

// 数组去重
const unique = [...new Set([1, 2, 2, 3, 3, 3])];
```

### Map

```javascript
// 创建Map
const map = new Map([
  ['name', 'John'],
  ['age', 30]
]);

// 设置和获取
map.set('role', 'admin');
map.get('name'); // 'John'

// 检查键
map.has('name'); // true

// 删除
map.delete('age');

// 遍历
for (const [key, value] of map) {
  console.log(`${key}: ${value}`);
}

map.forEach((value, key) => {
  console.log(`${key}: ${value}`);
});

// 对象键的限制 vs Map
// 对象键只能为字符串或Symbol，Map可以是任何类型
const objKey = { id: 1 };
map.set(objKey, 'Object as key');
```

## 类（Class）

```javascript
// 基本类定义
class Person {
  // 构造函数
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
  
  // 实例方法
  greet() {
    return `Hello, I am ${this.name}`;
  }
  
  // Getter
  get info() {
    return `${this.name}, ${this.age} years old`;
  }
  
  // 静态方法
  static create(name) {
    return new Person(name, 0);
  }
}

// 继承
class Student extends Person {
  constructor(name, age, grade) {
    super(name, age); // 调用父类构造函数
    this.grade = grade;
  }
  
  // 重写方法
  greet() {
    return `Hi, I'm ${this.name} in grade ${this.grade}`;
  }
  
  // 新方法
  study() {
    return `${this.name} is studying`;
  }
}

const student = new Student('John', 15, 10);
console.log(student.greet()); // "Hi, I'm John in grade 10"
```

## 模块系统

### export/import

```javascript
// named exports (utils.js)
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
export default multiply = (a, b) => a * b;

// importing named exports
import { add, subtract } from './utils.js';
import multiply from './utils.js';

// 导入时重命名
import { add as addNumbers } from './utils.js';

// 导入所有为对象
import * as utils from './utils.js';
console.log(utils.add(1, 2));
```

### 动态导入

```javascript
// 动态import - 按需加载
async function loadModule() {
  if (condition) {
    const { add } = await import('./utils.js');
    console.log(add(1, 2));
  }
}

// 代码分割
// Webpack等构建工具会自动将动态import的模块分离
```

## Promise 增强

### Promise.allSettled

```javascript
// 即使有失败，也等待所有Promise完成
const results = await Promise.allSettled([
  Promise.resolve(1),
  Promise.reject('error'),
  Promise.resolve(3)
]);

results.forEach((result, index) => {
  if (result.status === 'fulfilled') {
    console.log(`Promise ${index}: ${result.value}`);
  } else {
    console.log(`Promise ${index}: ${result.reason}`);
  }
});
```

### Promise.any

```javascript
// 返回第一个成功的结果
const result = await Promise.any([
  new Promise((_, reject) => setTimeout(() => reject('error1'), 1000)),
  new Promise(resolve => setTimeout(() => resolve('success'), 500)),
  new Promise((_, reject) => setTimeout(() => reject('error2'), 2000))
]);

console.log(result); // "success"
```

## 装饰器（Decorators）

```javascript
// 装饰器函数
function log(target, name, descriptor) {
  const original = descriptor.value;
  
  descriptor.value = function(...args) {
    console.log(`Calling ${name} with`, args);
    const result = original.apply(this, args);
    console.log(`Result:`, result);
    return result;
  };
  
  return descriptor;
}

class Calculator {
  @log
  add(a, b) {
    return a + b;
  }
}

const calc = new Calculator();
calc.add(2, 3);
// Calling add with [2, 3]
// Result: 5
```

## 可选链与空值合并

```javascript
// 可选链（Optional Chaining）
const user = {
  profile: {
    address: null
  }
};

// 安全访问深层属性
const city = user?.profile?.address?.city;
// 如果任何一级为null/undefined，返回undefined

// 方法调用
user?.sayHello?.();

// 动态属性
user?.[key];

// 空值合并（Nullish Coalescing）
const value = null ?? 'default'; // 'default'
const zero = 0 ?? 'default'; // 0 - 只处理null/undefined

// 逻辑空赋值
let obj = {};
obj.name ??= 'default';
```

## BigInt

```javascript
// BigInt字面量
const bigNumber = 9007199254740991n;

// 大整数运算
const result = 100n + 200n; // 300n

// 不能与Number混合运算
// const sum = 1n + 1; // TypeError

// 比较
1n < 2n; // true
1n === 1; // false - 类型不同
1n == 1;  // true - 宽松比较

// 格式化
BigInt(12345678901234567890).toLocaleString();
```

## 顶层 await

```javascript
// ES2022 - 可以在模块顶层使用await
const data = await fetch('/api/data').then(r => r.json());

// 并行加载
const [users, posts] = await Promise.all([
  fetch('/api/users').then(r => r.json()),
  fetch('/api/posts').then(r => r.json())
]);
```

## 总结

ES6+为JavaScript带来了革命性的变化：

1. **let/const**：更安全的变量声明
2. **箭头函数**：更简洁的函数语法，词法this绑定
3. **解构赋值**：优雅的数据提取
4. **类和模块**：更规范的面向对象和代码组织
5. **Promise/async**：现代异步编程
6. **Set/Map**：更强大的数据结构
7. **可选链/空值合并**：更安全的数据访问
8. **装饰器**：元编程能力

掌握这些现代特性，你将能够编写出更加简洁、优雅和高效的JavaScript代码。
