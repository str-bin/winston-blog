---
title: 'TypeScript 进阶：类型系统完全指南'
description: '深入理解 TypeScript 高级类型，包括联合类型、交叉类型、映射类型、条件类型等'
pubDate: '2024-01-21T00:00:00Z'
tags: ['前端基础']
---

# TypeScript 进阶：类型系统完全指南

TypeScript 的类型系统非常强大，掌握高级类型可以让你的代码更加类型安全。

## 基础类型回顾

```typescript
// 原始类型
let name: string = 'TypeScript';
let age: number = 10;
let isActive: boolean = true;

// 数组
let numbers: number[] = [1, 2, 3];
let names: Array<string> = ['a', 'b', 'c'];

// 对象
interface User {
  id: number;
  name: string;
  email?: string; // 可选属性
  readonly createdAt: Date; // 只读
}

// 元组
let point: [number, number] = [10, 20];

// 枚举
enum Role {
  Admin = 'ADMIN',
  User = 'USER',
  Guest = 'GUEST'
}
```

## 联合类型与类型守卫

```typescript
// 联合类型
type StringOrNumber = string | number;

// 类型守卫
function printId(id: string | number): void {
  // typeof 类型守卫
  if (typeof id === 'string') {
    console.log(id.toUpperCase()); // string 方法
  } else {
    console.log(id.toFixed(2)); // number 方法
  }
}

// 自定义类型守卫
interface Fish {
  swim(): void;
}

interface Bird {
  fly(): void;
}

function isFish(pet: Fish | Bird): pet is Fish {
  return (pet as Fish).swim !== undefined;
}

function move(pet: Fish | Bird): void {
  if (isFish(pet)) {
    pet.swim();
  } else {
    pet.fly();
  }
}

// in 操作符类型守卫
function move2(pet: Fish | Bird): void {
  if ('swim' in pet) {
    pet.swim();
  } else {
    pet.fly();
  }
}
```

## 交叉类型

```typescript
interface Person {
  name: string;
  age: number;
}

interface Contact {
  email: string;
  phone: string;
}

// 交叉类型：组合多个类型
type PersonContact = Person & Contact;

const person: PersonContact = {
  name: '张三',
  age: 25,
  email: 'zhangsan@example.com',
  phone: '13800138000'
};

// 交叉类型的应用：Mixin
function extend<T extends object, U extends object>(
  first: T, 
  second: U
): T & U {
  const result = {} as T & U;
  
  for (const key in first) {
    (result as any)[key] = first[key];
  }
  
  for (const key in second) {
    (result as any)[key] = second[key];
  }
  
  return result;
}

const x = extend({ a: 1 }, { b: 2 });
// x: { a: number; b: number }
```

## 映射类型

```typescript
// 基础映射类型
type Readonly<T> = {
  readonly [P in keyof T]: T[P];
};

type Partial<T> = {
  [P in keyof T]?: T[P];
};

type Required<T> = {
  [P in keyof T]-?: T[P];
};

// 使用示例
interface User {
  id: number;
  name: string;
  email: string;
}

type ReadonlyUser = Readonly<User>;
type PartialUser = Partial<User>;
type RequiredUser = Required<PartialUser>>;

// 高级映射：添加修饰符
type Pick<T, K extends keyof T> = {
  [P in K]: T[P];
};

type Omit<T, K extends keyof T> = {
  [P in Exclude<keyof T, K>]: T[P];
};

// 实际应用
type UserPreview = Pick<User, 'id' | 'name'>;
type UserWithoutEmail = Omit<User, 'email'>;

// 映射类型转换
type Nullable<T> = {
  [P in keyof T]: T[P] | null;
};

type NullableUser = Nullable<User>;
// { id: number | null; name: string | null; email: string | null }

// 包装类型
type Wrapped<T> = {
  [P in keyof T]: [T[P]];
};

type WrappedUser = Wrapped<User>;
// { id: [number]; name: [string]; email: [string] }
```

## 条件类型

```typescript
// 基础条件类型
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;  // true
type B = IsString<number>;  // false

// 提取元素类型
type ElementOf<T> = T extends Array<infer E> ? E : never;

type Elem = ElementOf<string[]>; // string

// 提取函数返回类型
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

function getData() {
  return { id: 1, name: 'test' };
}

type DataType = ReturnType<typeof getData>;
// { id: number; name: string }

// 提取函数参数类型
type Parameters<T> = T extends (...args: infer P) => any ? P : never;

type Params = Parameters<(name: string, age: number) => void>;
// [string, number]
```

## 实用类型实现

```typescript
// 1. DeepReadonly - 深度只读
type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends object 
    ? DeepReadonly<T[P]> 
    : T[P];
};

interface Config {
  db: {
    host: string;
    port: number;
  };
  api: {
    url: string;
    key: string;
  };
}

type ReadonlyConfig = DeepReadonly<Config>;
// 所有嵌套属性都变为 readonly

// 2. DeepPartial - 深度可选
type DeepPartial<T> = {
  [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};

// 3. DeepRequired - 深度必需
type DeepRequired<T> = {
  [P in keyof T]-?: T[P] extends object ? DeepRequired<T[P]> : T[P];
};

// 4. Flatten - 扁平化数组类型
type Flatten<T> = T extends Array<infer E> ? E : T;

type FlattenString = Flatten<string[]>;    // string
type FlattenNumber = Flatten<number[]>;    // number

// 5. UnwrapPromise - 提取 Promise 类型
type UnwrapPromise<T> = T extends Promise<infer R> ? R : T;

type PromiseResult = UnwrapPromise<Promise<string>>;  // string

// 6. Nullable - 可空类型
type Nullable<T> = T | null;

type NullableString = Nullable<string>;  // string | null
```

## 模板字面量类型

```typescript
// 模板字面量类型
type World = 'world';
type Greeting = `hello ${World}`;
// type Greeting = "hello world"

// 应用场景
type EventName = 'click' | 'focus' | 'blur';
type EventHandler = `on${Capitalize<EventName>}`;
// type EventHandler = "onClick" | "onFocus" | "onBlur"

// 动态路径类型
type Path = 'users' | 'posts' | 'comments';
type Method = 'get' | 'post' | 'put' | 'delete';
type Route = `${Method}/${Path}`;

// 完整的 API 路由类型
type APIRoute = 
  | 'get/users'
  | 'post/users'
  | 'get/users/:id'
  | 'put/users/:id'
  | 'delete/users/:id'
  | 'get/posts'
  | 'post/posts';

// 自动补全函数名
type HandlerName<T extends string> = `handle${Capitalize<T>}`;

type ClickHandler = HandlerName<'click'>;
// type ClickHandler = "handleClick"
```

## 分布式条件类型

```typescript
// 分布式条件类型
type ToArray<T> = T extends any ? T[] : never;

type StrArrOrNumArr = ToArray<string | number>;
// 分布式：(string[] | number[])
// 实际：(string[] | number[])

// 应用：Exclude 和 Extract
type Exclude<T, U> = T extends U ? never : T;
type Extract<T, U> = T extends U ? T : never;

type T1 = Exclude<'a' | 'b' | 'c', 'a'>;  // 'b' | 'c'
type T2 = Extract<'a' | 'b' | 'c', 'a'>;   // 'a'

// NonNullable - 移除 null 和 undefined
type NonNullable<T> = T extends null | undefined ? never : T;

type T3 = NonNullable<string | null | undefined>;  // string
```

## 类型断言与类型守卫进阶

```typescript
// as 断言
const value: unknown = 'hello';
const str = value as string;

// 双重断言
const num = 42 as unknown as string;

// const 断言
const arr = [1, 2, 3] as const;
// readonly [1, 2, 3]

const obj = { 
  name: 'TypeScript',
  version: 5 
} as const;
// readonly { readonly name: "TypeScript"; readonly version: 5 }

// 类型断言注意事项
function assert(condition: unknown, message: string): asserts condition {
  if (!condition) {
    throw new Error(message);
  }
}

function processData(data: unknown) {
  assert(Array.isArray(data), 'Data must be array');
  // 推断：data is any[] - 已确认为数组
  data.forEach(item => console.log(item));
}

// never 类型的使用
type Route = 
  | { type: 'home'; path: '/' }
  | { type: 'about'; path: '/about' }
  | { type: 'user'; path: '/user/:id' };

function handleRoute(route: Route) {
  switch (route.type) {
    case 'home':
      return route.path;
    case 'about':
      return route.path;
    case 'user':
      return route.path;
    default:
      // 永远不能到达 - 确保覆盖所有情况
      const _exhaustive: never = route;
      throw new Error(`Unknown route: ${_exhaustive}`);
  }
}
```

## 总结

TypeScript 高级类型是构建类型安全代码的利器：

1. **联合类型**：表示多种可能
2. **交叉类型**：组合多个类型
3. **映射类型**：批量生成属性
4. **条件类型**：根据条件生成类型
5. **模板字面量**：字符串类型的模式匹配
6. **分布式条件类型**：联合类型的特殊处理

掌握这些类型技术，可以让 TypeScript 代码更加健壮和可维护。
