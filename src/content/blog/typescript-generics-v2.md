---
title: 'TypeScript 泛型完全指南：从入门到实战'
description: '深入理解 TypeScript 泛型的核心概念，掌握泛型约束、通配符和高阶类型。'
pubDate: '2024-03-01'
tags: ['前端基础']
---

> 面试官："请你说说 TypeScript 的泛型？"  
> 你："泛型就是... 那个... 可以让一个类型支持多种类型？"  
> 面试官："那你说说 `<T extends keyof U>` 是什么意思？"  
> 你："..."

泛型是 TypeScript 最强大的特性，也是面试必问的重点。这篇文章，帮你彻底搞懂。

## 1. 泛型是什么？

### 1.1 为什么需要泛型？

```typescript
// ❌ 问题：any 丢失类型信息
function identity(arg: any): any {
  return arg;
}
const num = identity(42);        // type: any
const str = identity('hello');  // type: any
// 丧失了类型安全性！

// ✅ 泛型：保留类型信息
function identity<T>(arg: T): T {
  return arg;
}
const num = identity(42);        // type: number
const str = identity('hello');  // type: string
```

### 1.2 泛型的本质

```typescript
// 泛型就是"类型参数"
function identity<T>(arg: T): T
            ↑  ↑        ↑
            │  │        │
            │  │        └── 返回类型也是 T
            │  │
            │  └─────── 参数类型是 T
            │
            └──────── 泛型参数 T
```

> **我的理解**：泛型就像**函数的参数**——函数参数是值，泛型是**类型参数**。

---

## 2. 基础泛型语法

### 2.1 函数泛型

```typescript
// 方式 1: 类型参数放函数名前
function identity<T>(arg: T): T {
  return arg;
}

// 方式 2: 调用时指定类型
const result = identity<string>('hello');

// 方式 3: 类型推断（常用）
const result = identity('hello'); // 自动推断为 string
```

### 2.2 接口泛型

```typescript
interface Container<T> {
  value: T;
  getValue(): T;
}

const strContainer: Container<string> = {
  value: 'hello',
  getValue() { return this.value; }
};

const numContainer: Container<number> = {
  value: 42,
  getValue() { return this.value; }
};
```

### 2.3 类泛型

```typescript
class Box<T> {
  constructor(private value: T) {}
  
  getValue(): T {
    return this.value;
  }
  
  setValue(value: T): void {
    this.value = value;
  }
}

const box = new Box<string>('apple');
box.getValue(); // 'apple'
box.setValue('banana');
```

---

## 3. 泛型约束

### 3.1 extends 约束

```typescript
// 约束：T 必须有 length 属性
function logLength<T extends { length: number }>(arg: T): void {
  console.log(arg.length);
}

logLength('hello');     // ✅ 5
logLength([1, 2, 3]); // ✅ 3
logLength({ length: 0 }); // ✅ 0
logLength(123);         // ❌ Error: number 没有 length
```

### 3.2 keyof 约束

```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const person = { name: 'Tom', age: 18 };
getProperty(person, 'name'); // ✅ 'Tom'
getProperty(person, 'age');  // ✅ 18
getProperty(person, 'xxx');  // ❌ Error: 'xxx' 不在 keyof person 中
```

### 3.3 泛型默认值

```typescript
interface ApiResponse<T = string> {
  data: T;
  status: number;
}

// 使用默认类型
const resp1: ApiResponse = { data: 'ok', status: 200 };
// 指定类型
const resp2: ApiResponse<User> = { data: { name: 'Tom' }, status: 200 };
```

---

## 4. 实用泛型模式

### 4.1 Partial / Required / Readonly

```typescript
interface User {
  name: string;
  age: number;
}

// 所有属性变成可选
type PartialUser = Partial<User>;
// { name?: string; age?: number; }

// 所有属性变成必填
type RequiredUser = Required<User>;

// 所有属性变成只读
type ReadonlyUser = Readonly<User>;
```

### 4.2 Pick / Omit

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
}

// 只取需要的字段
type UserPreview = Pick<User, 'id' | 'name'>;
// { id: number; name: string; }

// 排除不需要的字段
type PublicUser = Omit<User, 'password'>;
// { id: number; name: string; email: string; createdAt: Date; }
```

### 4.3 Record

```typescript
// 快速创建对象类型
type UserRoles = Record<string, 'admin' | 'user' | 'guest'>;

const roles: UserRoles = {
  tom: 'admin',
  jerry: 'user',
  spike: 'guest'
};
```

---

## 5. 条件类型与推断

### 5.1 基础条件类型

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;  // true
type B = IsString<number>; // false
```

### 5.2 infer 推断

```typescript
// 提取数组元素的类型
type ArrayElement<T> = T extends (infer U)[] ? U : never;

type Str = ArrayElement<string[]>;  // string
type Num = ArrayElement<number[]>;  // number

// 提取函数返回类型
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type R = ReturnType<() => string>; // string
```

---

## 6. 我的几点思考

1. **泛型让类型复用成为可能** — 以前 copy/paste 类型定义，现在一套泛型搞定

2. **约束比泛型本身更重要** — `extends keyof`、`extends { length: number }` 这些约束才是实际开发中的高频用法

3. **类型体操要适可而止** — 面试可以炫技，生产代码要写给人看的

4. **用内置工具类型起步** — `Partial`、`Pick`、`Omit` 足够解决 90% 的问题

5. **泛型是 TS 的灵魂** — 不会泛型 = 不会 TypeScript

---

## 总结

1. **泛型本质** — 类型参数，类似函数的参数
2. **约束** — `extends` 限制泛型范围
3. **工具类型** — Partial、Pick、Omit、Record
4. **条件类型** — `? :` 实现类型逻辑

> 现在你能回答面试官的问题了吗？

---

**扩展阅读**：
- TypeScript 官方泛型文档
- utility-types 库

有问题评论区见 👍