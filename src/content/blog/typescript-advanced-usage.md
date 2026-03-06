---
title: 'TypeScript高级用法：类型系统进阶'
description: 'TypeScript高级类型：Conditional Types、Mapped Types、Template Literal Types实战'
pubDate: '2024-01-23'
tags: ['前端基础']
---

# TypeScript高级用法：类型系统进阶

## 场景引入

你写过这样的代码吗？

```typescript
type DeepPartial<T> = {
  [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};

type Readonly<T> = {
  readonly [P in keyof T]: T[P];
};

type Pick<T, K extends keyof T> = {
  [P in K]: T[P];
};
```

这些是什么语法？！TypeScript的类型系统远比你想的强大。本文将带你深入TypeScript类型世界。

---

## 一、Conditional Types条件类型

### 1.1 基础语法

```typescript
// 条件类型语法
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;  // true
type B = IsString<number>;  // false

// 实际场景：提取数组元素类型
type ArrayElement<T> = T extends (infer U)[] ? U : never;

type Elem = ArrayElement<string[]>;  // string
type Elem2 = ArrayElement<number[]>;  // number
```

### 1.2 分布式条件类型

```typescript
// 联合类型会分发
type ToArray<T> = T extends any ? T[] : never;

type StrOrNum = ToArray<string | number>;
// 相当于: string[] | number[]

// 实际场景：移除类型
type Exclude<T, U> = T extends U ? never : T;

type NotNull = Exclude<string | null | undefined, null | undefined>;
// type = string
```

### 1.3 实用案例

```typescript
// 获取函数返回类型
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

function getData() { return { id: 1 }; }
type DataType = ReturnType<typeof getData>;  // { id: number }

// 获取函数参数类型
type Parameters<T> = T extends (...args: infer P) => any ? P : never;

type Params = Parameters<(name: string, age: number) => void>;
// [string, number]
```

---

## 二、Mapped Types映射类型

### 2.1 基础语法

```typescript
// 基本映射
type Person = { name: string; age: number; email: string };

// 所有属性变为可选
type PartialPerson = Partial<Person>;
// { name?: string; age?: number; email?: string }

// 所有属性变为只读
type ReadonlyPerson = Readonly<Person>;
// { readonly name: string; readonly age: number; }

// Pick: 选择部分属性
type PersonPreview = Pick<Person, 'name' | 'age'>;
```

### 2.2 自定义映射

```typescript
// 全部属性变为可选
type MyPartial<T> = {
  [P in keyof T]?: T[P];
};

// 全部属性变为必填
type MyRequired<T> = {
  [P in keyof T]-?: T[P];
};

// 全部属性变为只读
type MyReadonly<T> = {
  readonly [P in keyof T]: T[P];
};

// 移除readonly
type Mutable<T> = {
  -readonly [P in keyof T]: T[P];
};
```

### 2.3 键名映射

```typescript
// 添加前缀
type Prefixed<T, Prefix extends string> = {
  [P in keyof T as `${Prefix}${P & string}`]: T[P];
};

type PersonWithPrefix = Prefixed<Person, 'user_'>;
// { user_name: string; user_age: number; user_email: string }

// 键名转换大写
type UppercaseKeys<T> = {
  [P in keyof T as Uppercase<P & string>]: T[P];
};
```

### 2.4 条件映射

```typescript
// 只保留函数类型
type FunctionKeys<T> = {
  [P in keyof T]: T[P] extends Function ? P : never;
}[keyof T];

type F = FunctionKeys<{ foo: () => void; bar: string }>;
// 'foo'

// 移除函数类型
type NonFunctionKeys<T> = {
  [P in keyof T]: T[P] extends Function ? never : P;
}[keyof T];

type NF = NonFunctionKeys<{ foo: () => void; bar: string }>;
// 'bar'
```

---

## 三、Template Literal Types

### 3.1 基础语法

```typescript
// 字符串字面量类型
type EventName = 'click' | 'focus' | 'blur';

// 模板字符串
type Command = `cmd:${string}`;

type ClickHandler = `on${Capitalize<EventName>}`;
// 'onClick' | 'onFocus' | 'onBlur'
```

### 3.2 实战案例

```typescript
// CSS属性类型
type CSSProperty = string;

type CSSValue = string | number;

type CSSStyle = {
  [K in CSSProperty]?: CSSValue;
};

// API路径类型
type HttpMethod = 'get' | 'post' | 'put' | 'delete';
type ApiPath = '/users' | '/posts' | '/comments';

type APIEndpoint = `${HttpMethod}:${ApiPath}`;
// 'get:/users' | 'post:/users' | ...

// 带参数的路径
type PathWithParams<T extends string> = 
  T extends `${infer Rest}/${infer Param}/${infer _}` 
    ? Rest | PathWithParams<Rest> 
    : T;

type UserPath = '/users' | '/users/:id' | '/users/:id/posts';
// 生成: '/users/:id' | '/users/:id/posts'
```

---

## 四、工具类型实现

### 4.1 Deep Partial/Required

```typescript
// 深度Partial
type DeepPartial<T> = {
  [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};

// 深度Required
type DeepRequired<T> = {
  [P in keyof T]-?: T[P] extends object ? DeepRequired<T[P]> : T[P];
};

// 使用
type User = {
  name: string;
  profile: {
    bio: string;
    social: {
      twitter: string;
    };
  };
};

type PartialUser = DeepPartial<User>;
// {
//   name?: string;
//   profile?: {
//     bio?: string;
//     social?: {
//       twitter?: string;
//     }
//   };
// }
```

### 4.2 Deep Readonly

```typescript
// 深度只读
type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends object 
    ? T[P] extends Function 
      ? T[P] 
      : DeepReadonly<T[P]> 
    : T[P];
};

// 使用
type ReadonlyUser = DeepReadonly<User>;
// 所有嵌套属性都变为readonly
```

### 4.3 Nullable/NonNullable

```typescript
// 全部属性可null
type Nullable<T> = {
  [P in keyof T]: T[P] | null;
};

// 移除null和undefined
type MyNonNullable<T> = T extends null | undefined ? never : T;
```

### 4.4 ValueOf/Entries

```typescript
// 获取对象所有值的类型
type ValueOf<T> = T[keyof T];

// 类似Object.entries
type Entries<T> = {
  [K in keyof T]: [K, T[K]];
}[keyof T];

type UserEntries = Entries<{ name: string; age: number }>;
// ['name', string] | ['age', number]
```

---

## 五、综合实战

### 5.1 API类型自动生成

```typescript
// 定义API接口
interface APISchema {
  'GET:/users': {
    params: {};
    query: { page?: number; limit?: number };
    response: { users: User[]; total: number };
  };
  'POST:/users': {
    params: {};
    query: {};
    body: CreateUserDTO;
    response: User;
  };
  'GET:/users/:id': {
    params: { id: string };
    query: {};
    response: User;
  };
}

// 自动生成API客户端类型
type ExtractMethod<T extends string> = T extends `${infer M}:${string}` ? M : never;
type ExtractPath<T extends string> = T extends `${string}:${infer P}` ? P : never;

type APIEndpoints = keyof APISchema;

type APIHandler<T extends APIEndpoints> = (
  params: APISchema[T]['params'],
  query: APISchema[T]['query'],
  body: APISchema[T]['body']
) => Promise<APISchema[T]['response']>;

// 使用
type GetUsers = APIHandler<'GET:/users'>;
type GetUserById = APIHandler<'GET:/users/:id'>;
```

### 5.2 表单验证类型

```typescript
// 表单字段定义
interface FormField<T = string> {
  value: T;
  error?: string;
  touched: boolean;
  dirty: boolean;
}

interface LoginForm {
  username: FormField<string>;
  password: FormField<string>;
}

// 从Form类型提取原始类型
type FormValues<T> = {
  [K in keyof T]: T[K] extends FormField<infer V> ? V : never;
};

type LoginValues = FormValues<LoginForm>;
// { username: string; password: string }

// 表单错误类型
type FormErrors<T> = Partial<{
  [K in keyof T]: string;
}>;
```

---

## 总结

| 类型技术 | 用途 |
|----------|------|
| **Conditional Types** | 根据条件返回不同类型 |
| **Mapped Types** | 批量转换属性 |
| **Template Literal** | 字符串类型组合 |
| **infer** | 类型推导 |

**我的思考：**

TypeScript类型系统非常强大，但我的建议是：

1. **先用好基础类型** - 泛型、联合、交叉足够了
2. **再学高级类型** - 工作中遇到复杂场景再深入
3. **不要过度工程** - 类型是为了安全，不是炫技
4. **类型即文档** - 好的类型定义本身就是最好的文档

记住：**代码可读性 > 类型技巧**。

---

## 扩展阅读

- [TypeScript泛型详解](/blog/typescript-generics-v2)
- [TypeScript类型守卫](/blog/typescript-type-guards)
- [TypeScript装饰器](/blog/typescript-decorators)

---

**有问题评论区见！点赞 👍**