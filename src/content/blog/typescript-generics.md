---
title: 'TypeScript 泛型完全指南'
description: '深入理解 TypeScript 泛型的核心概念，掌握泛型约束、通配符和高阶类型'
pubDate: '2024-03-01T00:00:00Z'
tags: ['前端基础']
---

# TypeScript 泛型完全指南

泛型是 TypeScript 最强大的特性之一，它允许我们编写可复用、类型安全的代码。通过泛型，我们可以创建支持多种类型同时保持类型检查的组件和函数。

## 泛型基础

### 什么是泛型

```typescript
// 泛型允许创建可复用的组件
// 不使用泛型 - 需要为每种类型创建函数
function identityString(arg: string): string {
    return arg;
}

function identityNumber(arg: number): number {
    return arg;
}

// 使用泛型 - 一个函数支持多种类型
function identity<T>(arg: T): T {
    return arg;
}

// 使用
const str = identity<string>('hello');  // string
const num = identity<number>(42);        // number
const auto = identity('inferred');       // 自动推断为 string

// 类型推断
const result = identity(123);  // result: number
```

### 泛型语法变体

```typescript
// 1. 泛型函数
function fn<T>(arg: T): T {
    return arg;
}

// 2. 泛型箭头函数
const arrowFn = <T>(arg: T): T => arg;

// 3. 泛型接口
interface Container<T> {
    value: T;
    getValue(): T;
}

// 4. 泛型类
class Box<T> {
    constructor(private content: T) {}
    get(): T {
        return this.content;
    }
}

// 5. 泛型别名
type Result<T> = 
    | { success: true; data: T }
    | { success: false; error: string };

// 6. 泛型工具类型
type ArrayOrString<T extends string | string[]> = 
    T extends string[] ? string[] : string;
```

## 泛型约束

### extends 关键字

```typescript
// 基本约束
interface Lengthwise {
    length: number;
}

function logLength<T extends Lengthwise>(arg: T): T {
    console.log(arg.length);
    return arg;
}

// 约束工作
logLength('hello');           // string 有 length
logLength([1, 2, 3]);         // array 有 length
logLength({ length: 10 });    // object 有 length

// 约束失败
// logLength(123);            // Error: number 没有 length

// keyof 约束
function getProperty<T, K extends keyof T>(
    obj: T,
    key: K
): T[K] {
    return obj[key];
}

const person = { name: 'John', age: 30 };
getProperty(person, 'name');   // OK
getProperty(person, 'email'); // Error: 'email' 不在 'name' | 'age' 中

// 多重约束
interface Serializable {
    serialize(): string;
}

interface Deserializable {
    deserialize(value: string): void;
}

class DataHandler<T extends Serializable & Deserializable> {
    process(data: T): string {
        return data.serialize();
    }
    
    restore(data: string, instance: T): void {
        instance.deserialize(data);
    }
}
```

### 泛型默认参数

```typescript
// 默认类型参数
interface ApiResponse<T = any, E = Error> {
    data?: T;
    error?: E;
    status: number;
}

// 使用默认参数
const response: ApiResponse = { status: 200 };

// 覆盖默认参数
const typedResponse: ApiResponse<User, ApiError> = {
    data: { name: 'John' },
    status: 200
};

// 多重默认参数
type MaybePromise<T, IsAsync extends boolean = false> = 
    IsAsync extends true ? Promise<T> : T;

function fetchData<T>(
    url: string,
    async: boolean = false
): MaybePromise<T, typeof async> {
    // 实现
}
```

## 泛型进阶

### 条件类型

```typescript
// 基础条件类型
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;  // true
type B = IsString<number>;   // false

// 提取元素类型
type ArrayElement<T> = T extends Array<infer E> ? E : never;

type E1 = ArrayElement<string[]>;  // string
type E2 = ArrayElement<number[]>;  // number
type E3 = ArrayElement<string>;     // never

// 分布式条件类型
type ToArray<T> = T extends any ? T[] : never;

type StrOrNum = ToArray<string | number>;  
// string[] | number[]

// 排除 null 和 undefined
type NonNullable<T> = T extends null | undefined ? never : T;

type T1 = NonNullable<string | null | undefined>;  // string

// 提取返回类型
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type R1 = ReturnType<() => string>;    // string
type R2 = ReturnType<() => void>;      // void
```

### 映射类型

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

interface User {
    name: string;
    age: number;
    email: string;
}

type ReadonlyUser = Readonly<User>;
type PartialUser = Partial<User>;

// 带修饰符的映射
type Mutable<T> = {
    -readonly [P in keyof T]: T[P];
};

type Optional<T> = {
    [P in keyof T]?: T[P];
};

// 键名转换
type Getters<T> = {
    [P in keyof T as `get${Capitalize<string & P>}`]: () => T[P];
};

type UserGetters = Getters<User>;
// { getName: () => string; getAge: () => number; getEmail: () => string; }

// 过滤属性
type StripProperties<T, K extends keyof T> = {
    [P in keyof T as P extends K ? never : P]: T[P];
};

type UserWithoutEmail = StripProperties<User, 'email'>;
```

### 泛型工具类型实现

```typescript
// Pick - 选择属性
type MyPick<T, K extends keyof T> = {
    [P in K]: T[P];
};

type UserPick = MyPick<User, 'name' | 'age'>;

// Omit - 排除属性
type MyOmit<T, K extends keyof T> = {
    [P in keyof T as P extends K ? never : P]: T[P];
};

type UserOmit = MyOmit<User, 'email'>;

// Record - 构造对象类型
type MyRecord<K extends keyof any, T> = {
    [P in K]: T;
};

type RolePermissions = MyRecord<'admin' | 'user' | 'guest', string[]>;

// Extract - 提取类型
type MyExtract<T, U> = T extends U ? T : never;

type T = Extract<'a' | 'b' | 'c', 'a' | 'f'>;  // 'a'

// Exclude - 排除类型
type MyExclude<T, U> = T extends U ? never : T;

type E = Exclude<'a' | 'b' | 'c', 'a'>;  // 'b' | 'c'
```

## 泛型实战

### API 数据处理

```typescript
// 泛型 API 客户端
class ApiClient<T = unknown> {
    private baseUrl: string;
    
    constructor(baseUrl: string) {
        this.baseUrl = baseUrl;
    }
    
    async get<R = T>(endpoint: string): Promise<R> {
        const response = await fetch(`${this.baseUrl}${endpoint}`);
        return response.json();
    }
    
    async post<R = T, B = unknown>(
        endpoint: string, 
        body: B
    ): Promise<R> {
        const response = await fetch(`${this.baseUrl}${endpoint}`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(body)
        });
        return response.json();
    }
}

// 使用
interface User {
    id: number;
    name: string;
    email: string;
}

const userApi = new ApiClient<User>('https://api.example.com');

async function loadUser(id: number): Promise<User> {
    return userApi.get(`/users/${id}`);
}

async function createUser(data: Omit<User, 'id'>): Promise<User> {
    return userApi.post<User>('/users', data);
}
```

### 状态管理

```typescript
// 泛型 Redux Store
interface Action<T = any> {
    type: string;
    payload?: T;
}

type Reducer<S, A extends Action> = (
    state: S,
    action: A
) => S;

function createStore<S, A extends Action>(
    reducer: Reducer<S, A>,
    initialState: S
) {
    let state = initialState;
    
    return {
        getState: () => state,
        dispatch: (action: A) => {
            state = reducer(state, action);
        }
    };
}

// 使用
interface CounterState {
    count: number;
}

type CounterAction = 
    | Action<{ type: 'INCREMENT' }>
    | Action<{ type: 'DECREMENT' }>
    | Action<{ type: 'RESET' }>;

const counterReducer: Reducer<CounterState, CounterAction> = (
    state, 
    action
) => {
    switch (action.type) {
        case 'INCREMENT':
            return { count: state.count + 1 };
        case 'DECREMENT':
            return { count: state.count - 1 };
        case 'RESET':
            return { count: 0 };
        default:
            return state;
    }
};

const store = createStore(counterReducer, { count: 0 });
```

### 表单验证

```typescript
// 泛型表单验证器
interface ValidationRule<T> {
    validate(value: T): boolean;
    message: string;
}

class Validator<T> {
    private rules: Array<ValidationRule<T>> = [];
    
    addRule(rule: ValidationRule<T>): this {
        this.rules.push(rule);
        return this;
    }
    
    required(message = 'Required'): this {
        this.rules.push({
            validate: (value) => value !== null && value !== undefined,
            message
        });
        return this;
    }
    
    minLength(min: number, message?: string): this {
        this.rules.push({
            validate: (value: any) => String(value).length >= min,
            message: message || `Minimum length is ${min}`
        });
        return this;
    }
    
    pattern(regex: RegExp, message?: string): this {
        this.rules.push({
            validate: (value: any) => regex.test(String(value)),
            message: message || 'Invalid format'
        });
        return this;
    }
    
    validate(value: T): { valid: boolean; errors: string[] } {
        const errors = this.rules
            .filter(rule => !rule.validate(value))
            .map(rule => rule.message);
        
        return {
            valid: errors.length === 0,
            errors
        };
    }
}

// 使用
const userValidator = new Validator<User>()
    .required()
    .minLength(2)
    .addRule({
        validate: (u) => u.email.includes('@'),
        message: 'Invalid email'
    });

const result = userValidator.validate({
    name: 'John',
    email: 'john@example.com'
});
```

## 泛型模式

### 工厂模式

```typescript
// 泛型工厂
interface Factory<T> {
    create(): T;
}

class UserFactory implements Factory<User> {
    create(): User {
        return {
            id: Date.now(),
            name: ',
            email: '
        };
    }
}

function createInstance<T>(FactoryClass: new () => T): T {
    return new FactoryClass();
}

// 注册工厂
class Container {
    private factories = new Map<string, any>();
    
    register<T>(key: string, factory: Factory<T>): void {
        this.factories.set(key, factory);
    }
    
    resolve<T>(key: string): T {
        const factory = this.factories.get(key);
        if (!factory) throw new Error(`Factory ${key} not found`);
        return factory.create();
    }
}
```

### 装饰器模式

```typescript
// 泛型装饰器
function logger<T extends (...args: any[]) => any>(
    target: T,
    propertyKey: string,
    descriptor: PropertyDescriptor
) {
    const original = descriptor.value;
    
    descriptor.value = function(...args: Parameters<T>) {
        console.log(`Calling ${propertyKey} with:`, args);
        const result = original.apply(this, args);
        console.log(`Result:`, result);
        return result;
    };
    
    return descriptor;
}

// 使用
class Calculator {
    @logger
    add(a: number, b: number): number {
        return a + b;
    }
}
```

### 订阅发布模式

```typescript
// 泛型事件系统
type EventHandler<T = any> = (data: T) => void;

class EventEmitter<Events extends Record<string, any>> {
    private handlers: {
        [K in keyof Events]?: Set<EventHandler<Events[K]>>
    } = {};
    
    on<K extends keyof Events>(
        event: K,
        handler: EventHandler<Events[K]>
    ): () => void {
        if (!this.handlers[event]) {
            this.handlers[event] = new Set();
        }
        this.handlers[event]!.add(handler);
        
        return () => this.off(event, handler);
    }
    
    off<K extends keyof Events>(
        event: K,
        handler: EventHandler<Events[K]>
    ): void {
        this.handlers[event]?.delete(handler);
    }
    
    emit<K extends keyof Events>(
        event: K,
        data: Events[K]
    ): void {
        this.handlers[event]?.forEach(handler => handler(data));
    }
}

// 使用
interface AppEvents {
    userLoggedIn: { userId: string; timestamp: Date };
    dataLoaded: { data: unknown[] };
    error: Error;
}

const emitter = new EventEmitter<AppEvents>();

emitter.on('userLoggedIn', ({ userId }) => {
    console.log('User logged in:', userId);
});

emitter.emit('userLoggedIn', { 
    userId: '123', 
    timestamp: new Date() 
});
```

## 最佳实践

### 泛型命名约定

```typescript
// 常用泛型名称
type CommonGenerics = {
    // T - Type
    T: '通用类型',
    
    // K - Key
    K: '键类型',
    
    // V - Value
    V: '值类型',
    
    // E - Element
    E: '元素类型',
    
    // R - Return
    R: '返回类型',
    
    // S, U, V - 其他类型
    S: '第二个类型',
    U: '第三个类型'
};

// 示例
function map<T, R>(array: T[], fn: (item: T) => R): R[];
function get<K extends keyof T, T>(obj: T, key: K): T[K];
function merge<T extends object, U extends object>(a: T, b: U): T & U;
```

### 性能考虑

```typescript
// 避免过度泛型化
// ❌ 过度泛型
function processAnything<T>(input: T): T {
    // 实际只用于特定类型
}

// ✅ 适当泛型
function processUser(input: User): User {
    return input;
}

// 合理使用约束
// ❌ 过宽约束
function getAnything<T extends object>(val: T): T {
    // 只使用 toString
    console.log(val.toString());
    return val;
}

// ✅ 适当约束
interface ToString {
    toString(): string;
}

function getStringable<T extends ToString>(val: T): string {
    return val.toString();
}
```

## 总结

泛型是 TypeScript 强大的类型系统的核心：

1. **类型安全**：编译时检查类型错误
2. **代码复用**：创建可复用的组件和函数
3. **类型推断**：减少显式类型标注
4. **条件类型**：实现高级类型逻辑
5. **映射类型**：转换和操作类型

掌握泛型是进阶 TypeScript 的关键。
