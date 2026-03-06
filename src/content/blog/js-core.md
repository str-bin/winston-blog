---
title: 'JavaScript核心概念：数据类型、变量与执行机制'
description: '深入理解JavaScript的核心概念，包括数据类型、变量作用域、闭包、原型链等关键知识。'
pubDate: '2024-01-18'
tags: ['前端基础']
---

# JavaScript核心概念：数据类型、变量与执行机制

JavaScript作为Web开发的核心语言，其核心概念的理解程度直接决定了开发者能否编写高质量的代码。本文将深入探讨JavaScript的核心概念，包括数据类型系统、变量与作用域、执行机制等。

## 数据类型系统

JavaScript的数据类型分为原始类型和对象类型两大类。

### 原始类型（Primitive Types）

```javascript
// 7种原始类型
let undefinedType = undefined;      // 未定义
let nullType = null;                 // 空值
let booleanType = true;              // 布尔值
let numberType = 42;                 // 数字
let bigIntType = 9007199254740991n;  // 大整数
let stringType = 'Hello';            // 字符串
let symbolType = Symbol('id');       // 唯一标识符

// typeof 操作符
console.log(typeof undefined);     // "undefined"
console.log(typeof null);          // "object" - 历史bug
console.log(typeof true);          // "boolean"
console.log(typeof 42);            // "number"
console.log(typeof 42n);            // "bigint"
console.log(typeof 'Hello');        // "string"
console.log(typeof Symbol('id'));   // "symbol"
```

### 类型转换

```javascript
// 隐式类型转换
console.log(1 + '2');        // "12" - 数字转为字符串
console.log('5' - 2);        // 3 - 字符串转为数字
console.log(Boolean([]));    // true - 空数组转为true
console.log(Boolean('));   // false - 空字符串转为false
console.log(Boolean(null)); // false

// 显式类型转换
// 转字符串
String(123);           // "123"
(123).toString();     // "123"
123 + ';             // "123"

// 转数字
Number('123');        // 123
parseInt('123px');    // 123
parseFloat('3.14');  // 3.14
+'123';               // 123

// 转布尔值
Boolean(1);           // true
!!123;                // true
Boolean(0);          // false

// 特殊转换规则
Number(');           // 0
Number(' ');          // 0
Number(null);        // 0
Number(undefined);   // NaN
Number([]);           // 0
Number([1]);          // 1
Number([1, 2]);       // NaN
Number({});           // NaN

// 相等运算符
console.log(1 == '1');   // true - 宽松相等
console.log(1 === '1');  // false - 严格相等
console.log(NaN === NaN); // false
```

### 对象类型

```javascript
// 对象创建
const obj = new Object();
const objLiteral = {};

// 数组
const arr = [1, 2, 3];
console.log(arr.length);      // 3
console.log(Array.isArray(arr)); // true

// 函数
function greet(name) {
  return `Hello, ${name}`;
}
console.log(typeof greet);    // "function"

// 常用内置对象
const date = new Date();
const regex = /abc/i;
const map = new Map();
const set = new Set();
const promise = new Promise(() => {});
```

## 变量与作用域

### 变量声明

```javascript
// var - 函数作用域，可重复声明，存在变量提升
var functionScoped = 'I am function scoped';
var functionScoped = 'I can be redeclared'; // 不会报错

// let - 块级作用域，不可重复声明，不存在变量提升（暂时性死区）
let blockScoped = 'I am block scoped';
// let blockScoped = 'Error'; // SyntaxError

// const - 块级作用域，声明时必须赋值，不可重新赋值
const constant = 'I cannot be reassigned';
// constant = 'Error'; // TypeError

// 最佳实践
// 1. 默认使用const
// 2. 需要重新赋值时使用let
// 3. 避免使用var
```

### 作用域链

```javascript
// 全局作用域
const globalVar = 'I am global';

function outer() {
  // 外部函数作用域
  const outerVar = 'I am outer';
  
  function inner() {
    // 内部函数作用域
    const innerVar = 'I am inner';
    
    // 可以访问所有上层变量
    console.log(globalVar);  // ✓
    console.log(outerVar);  // ✓
    console.log(innerVar);  // ✓
  }
  
  // innerVar 在这里不可访问
}

// 块级作用域
if (true) {
  let blockVar = 'I am in block';
  const blockConst = 'Me too';
  var functionVar = 'I leak out'; // 不会报错，会泄漏到函数作用域
}

// blockVar 和 blockConst 在这里不可访问
console.log(functionVar); // "I leak out"
```

### 变量提升（Hoisting）

```javascript
// var 的变量提升
console.log(hoistedVar); // undefined - 变量声明被提升
var hoistedVar = 'I am hoisted';

// 编译后相当于：
var hoistedVar;
console.log(hoistedVar); // undefined
hoistedVar = 'I am hoisted';

// let 和 const 的暂时性死区（Temporal Dead Zone）
// console.log(tdzVar); // ReferenceError
let tdzVar = 'I am in TDZ';

// function 的完整提升
console.log(hoistedFunc()); // "I am hoisted function"
function hoistedFunc() {
  return 'I am hoisted function';
}

// 函数表达式的提升
// console.log(hoistedExpression()); // TypeError
const hoistedExpression = function() {
  return 'I am function expression';
};
```

## 闭包（Closure）

闭包是JavaScript最强大的特性之一，它允许函数访问并操作外部函数的变量。

### 闭包的基本概念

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
console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.getCount());  // 2
console.log(counter.count);       // undefined - 私有变量无法直接访问
```

### 闭包的应用场景

```javascript
// 1. 数据私有化
function createPrivateData(initialValue) {
  let value = initialValue;
  
  return {
    get() {
      return value;
    },
    set(newValue) {
      value = newValue;
    }
  };
}

// 2. 函数工厂
function multiply(factor) {
  return function(number) {
    return number * factor;
  };
}

const double = multiply(2);
const triple = multiply(3);
console.log(double(5)); // 10
console.log(triple(5)); // 15

// 3. 记忆化/缓存
function memoize(fn) {
  const cache = {};
  
  return function(...args) {
    const key = JSON.stringify(args);
    if (key in cache) {
      return cache[key];
    }
    const result = fn.apply(this, args);
    cache[key] = result;
    return result;
  };
}

// 4. 柯里化
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function(...args2) {
      return curried.apply(this, args.concat(args2));
    };
  };
}

const add = (a, b) => a + b;
const curriedAdd = curry(add);
console.log(curriedAdd(1)(2)); // 3
```

### 闭包与循环

```javascript
// 经典问题：循环中的闭包
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 输出: 3, 3, 3

// 解决方案1：使用let
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 输出: 0, 1, 2

// 解决方案2：使用闭包创建新作用域
for (var i = 0; i < 3; i++) {
  ((index) => {
    setTimeout(() => console.log(index), 100);
  })(i);
}
// 输出: 0, 1, 2

// 解决方案3：使用forEach
[0, 1, 2].forEach((item, index) => {
  setTimeout(() => console.log(index), 100);
});
// 输出: 0, 1, 2
```

## 原型与继承

### 原型链

```javascript
// 每个对象都有一个原型（prototype）
const obj = {};
console.log(obj.__proto__);           // Object.prototype
console.log(Object.prototype.__proto__); // null

// 原型链示例
function Animal(name) {
  this.name = name;
}

Animal.prototype.speak = function() {
  return `${this.name} makes a sound`;
};

function Dog(name, breed) {
  Animal.call(this, name);
  this.breed = breed;
}

// 原型继承
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function() {
  return `${this.name} barks`;
};

const dog = new Dog('Buddy', 'Golden Retriever');
console.log(dog.name);    // "Buddy"
console.log(dog.speak()); // "Buddy makes a sound"
console.log(dog.bark());  // "Buddy barks"
```

### ES6类语法

```javascript
class Animal {
  constructor(name) {
    this.name = name;
  }
  
  speak() {
    return `${this.name} makes a sound`;
  }
  
  static create(name) {
    return new Animal(name);
 Dog extends Animal {
  constructor(name, breed) {
     }
}

class super(name);
    this.breed = breed;
  }
  
  speak() {
    return `${this.name} barks`;
  }
  
  get info() {
    return `${this.name} is a ${this.breed}`;
  }
}

const dog = new Dog('Buddy', 'Golden Retriever');
console.log(dog.speak()); // "Buddy barks"
console.log(dog.info);    // "Buddy is a Golden Retriever"
```

## 执行机制

### 事件循环（Event Loop）

```javascript
// 事件循环示例
console.log('1: Start');

setTimeout(() => {
  console.log('2: Timeout');
}, 0);

Promise.resolve().then(() => {
  console.log('3: Promise');
});

console.log('4: End');

// 输出顺序：
// 1: Start
// 4: End
// 3: Promise
// 2: Timeout

// 解释：
// 1. 同步代码执行
// 2. 微任务（Promise）执行
// 3. 宏任务（setTimeout）执行
```

### 任务队列与微任务队列

```javascript
// 微任务
Promise.resolve()
  .then(() => console.log('Promise 1'))
  .then(() => console.log('Promise 2'));

queueMicrotask(() => {
  console.log('queueMicrotask');
});

// 宏任务
setTimeout(() => console.log('setTimeout'), 0);

// 输出：
// queueMicrotask
// Promise 1
// Promise 2
// setTimeout

// 注意：async/await
async function asyncExample() {
  console.log('1');
  await Promise.resolve();
  console.log('2');
}

asyncExample();
console.log('3');

// 输出：
// 1
// 3
// 2
```

### 执行上下文

```javascript
// 全局执行上下文
const globalContext = {
  this: window,
  lexicalEnvironment: { ... },
  variableEnvironment: { ... }
};

function outer() {
  // 外部函数执行上下文
  const outerVar = 'outer';
  
  function inner() {
    // 内部函数执行上下文
    const innerVar = 'inner';
    console.log(outerVar); // 可以访问外部变量
  }
  
  inner();
}

outer();
```

## 总结

JavaScript的核心概念是构建复杂应用的基础：

1. **数据类型**：理解原始类型和对象类型的区别，掌握类型转换规则
2. **作用域**：区分全局、函数、块级作用域，理解变量提升
3. **闭包**：掌握闭包的工作原理，这是JavaScript最强大的特性
4. **原型**：理解原型链和继承机制，这是JavaScript对象系统的基础
5. **执行机制**：理解事件循环、微任务、宏任务，才能写出正确的异步代码

深入理解这些核心概念，你将能够编写出更加健壮和优雅的JavaScript代码。
