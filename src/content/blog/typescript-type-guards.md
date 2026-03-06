---
title: 'TypeScript 类型守卫完全指南'
description: '深入理解类型守卫机制，掌握自定义类型守卫和联合类型处理'
pubDate: '2024-03-05T00:00:00Z'
tags: ['前端基础']
---

# TypeScript 类型守卫完全指南

类型守卫是 TypeScript 中用于在条件分支中缩小类型范围的机制。它们允许我们在运行时检查类型，从而在特定分支中获得更精确的类型信息。

## 类型守卫基础

### typeof 守卫

```typescript
// 基本 typeof 守卫
function print(value: string | number) {
    if (typeof value === 'string') {
        // TypeScript 知道 value 是 string
        console.log(value.toUpperCase());
    } else {
        // TypeScript 知道 value 是 number
        console.log(value.toFixed(2));
    }
}

// 多个类型
function process(value: string | number | boolean) {
    if (typeof value === 'string') {
        // string
        return value.length;
    } else if (typeof value === 'number') {
        // number
        return value * 2;
    } else {
        // boolean
        return value ? 1 : 0;
    }
}

// typeof 支持的类型检查
const typeChecks = {
    'string': typeof value === 'string',
    'number': typeof value === 'number',
    'boolean': typeof value === 'boolean',
    'function': typeof value === 'function',
    'object': typeof value === 'object',
    'undefined': typeof value === 'undefined'
};
```

### instanceof 守卫

```typescript
// instanceof 守卫
class Animal {
    name: string;
    constructor(name: string) {
        this.name = name;
    }
}

class Dog extends Animal {
    breed: string;
    constructor(name: string, breed: string) {
        super(name);
        this.breed = breed;
    }
}

class Cat extends Animal {
    color: string;
    constructor(name: string, color: string) {
        super(name);
        this.color = color;
    }
}

function makeSound(animal: Animal) {
    if (animal instanceof Dog) {
        // Dog - 有 breed 属性
        console.log(`${animal.name} is a ${animal.breed}`);
    } else if (animal instanceof Cat) {
        // Cat - 有 color 属性
        console.log(`${animal.name} is ${animal.color}`);
    } else {
        // Animal
        console.log(`${animal.name} makes a sound`);
    }
}

// 内置类型的 instanceof
function handleValue(value: Date | Error | RegExp) {
    if (value instanceof Date) {
        console.log(value.getFullYear());
    } else if (value instanceof Error) {
        console.log(value.message);
    } else if (value instanceof RegExp) {
        console.log(value.source);
    }
}
```

## 自定义类型守卫

### in 运算符守卫

```typescript
// 使用 in 运算符
interface Dog {
    kind: 'dog';
    breed: string;
}

interface Cat {
    kind: 'cat';
    color: string;
}

type Pet = Dog | Cat;

function getPetDescription(pet: Pet) {
    if ('breed' in pet) {
        // pet 是 Dog
        return `A ${pet.breed}`;
    } else if ('color' in pet) {
        // pet 是 Cat
        return `A ${pet.color} cat`;
    }
}

// 使用鉴别联合
function processPet(pet: Pet) {
    switch (pet.kind) {
        case 'dog':
            return pet.breed;  // Dog
        case 'cat':
            return pet.color; // Cat
    }
}
```

### 类型谓词（is）

```typescript
// 自定义类型守卫
interface Fish {
    swim(): void;
    fins: number;
}

interface Bird {
    fly(): void;
    wings: number;
}

type Animal = Fish | Bird;

// 类型谓词函数
function isFish(animal: Animal): animal is Fish {
    return (animal as Fish).swim !== undefined;
}

function isBird(animal: Animal): animal is Bird {
    return (animal as Bird).fly !== undefined;
}

// 使用
function move(animal: Animal) {
    if (isFish(animal)) {
        // animal 是 Fish 类型
        animal.swim();
        console.log(`Swimming with ${animal.fins} fins`);
    } else if (isBird(animal)) {
        // animal 是 Bird 类型
        animal.fly();
        console.log(`Flying with ${animal.wings} wings`);
    }
}

// 复杂类型守卫
interface Admin {
    role: 'admin';
    permissions: string[];
}

interface User {
    role: 'user';
    name: string;
}

interface Guest {
    role: 'guest';
    visitCount: number;
}

type Person = Admin | User | Guest;

function isAdmin(person: Person): person is Admin {
    return person.role === 'admin';
}

function isUser(person: Person): person is User {
    return person.role === 'user';
}

function handlePerson(person: Person) {
    if (isAdmin(person)) {
        console.log('Admin with permissions:', person.permissions);
    } else if (isUser(person)) {
        console.log('User:', person.name);
    } else {
        console.log('Guest visit count:', person.visitCount);
    }
}
```

### 可辨识联合

```typescript
// 可辨识联合基础
type Action =
    | { type: 'increment'; payload: number }
    | { type: 'decrement'; payload: number }
    | { type: 'reset' };

function reducer(state: number, action: Action): number {
    switch (action.type) {
        case 'increment':
            return state + action.payload;
        case 'decrement':
            return state - action.payload;
        case 'reset':
            return 0;
    }
}

// 嵌套可辨识联合
type ApiStatus<T> =
    | { status: 'loading' }
    | { status: 'success'; data: T }
    | { status: 'error'; error: Error };

function handleStatus<T>(result: ApiStatus<T>) {
    if (result.status === 'loading') {
        return 'Loading...';
    } else if (result.status === 'success') {
        return result.data;  // data: T
    } else {
        return result.error; // error: Error
    }
}

// 完整示例
interface LoadingState {
    status: 'loading';
}

interface SuccessState<T> {
    status: 'success';
    data: T;
}

interface ErrorState {
    status: 'error';
    error: string;
}

type AsyncState<T> = LoadingState | SuccessState<T> | ErrorState;

class DataFetcher<T> {
    state: AsyncState<T> = { status: 'loading' };
    
    setLoading() {
        this.state = { status: 'loading' };
    }
    
    setSuccess(data: T) {
        this.state = { status: 'success', data };
    }
    
    setError(error: string) {
        this.state = { status: 'error', error };
    }
    
    getData(): T | undefined {
        if (this.state.status === 'success') {
            return this.state.data;
        }
        return undefined;
    }
}
```

## 高级类型守卫

### never 类型与穷尽检查

```typescript
// 穷尽检查
type Shape = 
    | { kind: 'circle'; radius: number }
    | { kind: 'square'; side: number }
    | { kind: 'triangle'; base: number; height: number };

function getArea(shape: Shape): number {
    switch (shape.kind) {
        case 'circle':
            return Math.PI * shape.radius ** 2;
        case 'square':
            return shape.side ** 2;
        case 'triangle':
            return 0.5 * shape.base * shape.height;
        default:
            // 穷尽检查 - 如果有新的 Shape 类型，编译会报错
            const exhaustiveCheck: never = shape;
            throw new Error(`Unhandled shape: ${exhaustiveCheck}`);
    }
}

// 辅助函数实现穷尽检查
function assertExhaustive(value: never): never {
    throw new Error(`Unhandled case: ${value}`);
}

function getArea2(shape: Shape): number {
    switch (shape.kind) {
        case 'circle':
            return Math.PI * shape.radius ** 2;
        case 'square':
            return shape.side ** 2;
        case 'triangle':
            return 0.5 * shape.base * shape.height;
        default:
            return assertExhaustive(shape);
    }
}
```

### 类型守卫组合

```typescript
// 组合多个类型守卫
interface StringRecord {
    [key: string]: string;
}

interface NumberRecord {
    [key: string]: number;
}

type Record = StringRecord | NumberRecord;

function isStringRecord(record: Record): record is StringRecord {
    const values = Object.values(record);
    return values.every(v => typeof v === 'string');
}

function isNumberRecord(record: Record): record is NumberRecord {
    const values = Object.values(record);
    return values.every(v => typeof v === 'number');
}

function processRecord(record: Record) {
    if (isStringRecord(record)) {
        // StringRecord
        Object.values(record).forEach(v => console.log(v.toUpperCase()));
    } else if (isNumberRecord(record)) {
        // NumberRecord
        Object.values(record).forEach(v => console.log(v.toFixed(2)));
    }
}

// 链式类型守卫
function isNonNullable<T>(value: T): value is NonNullable<T> {
    return value !== null && value !== undefined;
}

function filterAndProcess<T>(
    array: (T | null | undefined)[],
    processor: (value: T) => void
) {
    array
        .filter(isNonNullable)
        .forEach(processor);
}
```

### 条件类型与类型守卫

```typescript
// 条件类型实现类型守卫
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;  // true
type B = IsString<number>;   // false

// 提取类型
type ExtractType<T, U> = T extends U ? T : never;

type Strings = ExtractType<string | number | boolean, string>;  // string

// 实现过滤函数
type FilterNullable<T> = {
    [K in keyof T]: T[K] extends null | undefined ? never : T[K]
};

type NonNullable<T> = {
    [K in keyof T as T[K] extends null | undefined ? never : K]: T[K]
};

// 使用
interface User {
    id: number;
    name: string | null;
    email: string | undefined;
    age?: number;
}

type CleanUser = NonNullable<User>;
// { id: number; name: string; email: string; age?: number }
```

## 实践技巧

### 类型守卫性能

```typescript
// 缓存类型守卫结果
const cachedTypeGuards = <T>(cache: WeakMap<T, boolean>) => 
    (guard: (value: T) => boolean) => 
        (value: T): boolean => {
            if (cache.has(value)) {
                return cache.get(value)!;
            }
            const result = guard(value);
            cache.set(value, result);
            return result;
        };

// 使用缓存
const cache = new WeakMap<object, boolean>();

function heavyGuard(obj: object): boolean {
    // 复杂计算...
    return true;
}

const cachedGuard = cachedTypeGuards(cache)(heavyGuard);
```

### JSON 类型守卫

```typescript
// JSON 解析类型守卫
type JSONValue = 
    | string 
    | number 
    | boolean 
    | null 
    | JSONObject 
    | JSONValue[];

interface JSONObject {
    [key: string]: JSONValue;
}

function isJSONObject(value: JSONValue): value is JSONObject {
    return typeof value === 'object' && value !== null && !Array.isArray(value);
}

function isString(value: JSONValue): value is string {
    return typeof value === 'string';
}

function isNumber(value: JSONValue): value is number {
    return typeof value === 'number';
}

function parseJSON<T>(json: string): T | null {
    try {
        const parsed = JSON.parse(json);
        return parsed as T;
    } catch {
        return null;
    }
}

// 安全获取嵌套属性
function getNested(
    obj: JSONObject, 
    path: string
): JSONValue | undefined {
    const keys = path.split('.');
    let current: JSONValue = obj;
    
    for (const key of keys) {
        if (isJSONObject(current) && key in current) {
            current = current[key];
        } else {
            return undefined;
        }
    }
    
    return current;
}
```

### 表单验证

```typescript
// 表单值类型守卫
type FormFieldValue = string | number | boolean | File;

interface ValidationRule<T> {
    validate(value: T): boolean;
    message: string;
}

function isNonEmpty(value: string): boolean {
    return value.trim().length > 0;
}

function isEmail(value: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
}

function isMinLength(min: number) {
    return (value: string) => value.length >= min;
}

function isMaxLength(max: number) {
    return (value: string) => value.length <= max;
}

function isNumber(value: FormFieldValue): value is number {
    return typeof value === 'number';
}

function isPositive(value: number): boolean {
    return value > 0;
}

// 验证器实现
class FormValidator<T extends Record<string, FormFieldValue>> {
    private errors: Record<string, string[]> = {};
    
    validate(
        data: T,
        rules: Record<string, ValidationRule<FormFieldValue>[]>
    ): boolean {
        this.errors = {};
        
        for (const [field, fieldRules] of Object.entries(rules)) {
            const value = data[field];
            const fieldErrors: string[] = [];
            
            for (const rule of fieldRules) {
                if (!rule.validate(value)) {
                    fieldErrors.push(rule.message);
                }
            }
            
            if (fieldErrors.length > 0) {
                this.errors[field] = fieldErrors;
            }
        }
        
        return Object.keys(this.errors).length === 0;
    }
    
    getErrors(): Record<string, string[]> {
        return this.errors;
    }
}

// 使用
interface LoginForm {
    email: string;
    password: string;
}

const validator = new FormValidator<LoginForm>();
const isValid = validator.validate(
    { email: 'invalid', password: '123' },
    {
        email: [
            { validate: isNonEmpty, message: 'Email is required' },
            { validate: isEmail, message: 'Invalid email format' }
        ],
        password: [
            { validate: isNonEmpty, message: 'Password is required' },
            { validate: isMinLength(6), message: 'Password must be at least 6 characters' }
        ]
    }
);
```

## 常见模式

### Option 类型

```typescript
// Option 类型实现
type Option<T> = Some<T> | None;

interface Some<T> {
    readonly _tag: 'Some';
    readonly value: T;
}

interface None {
    readonly _tag: 'None';
}

function some<T>(value: T): Option<T> {
    return { _tag: 'Some', value };
}

function none<T>(): Option<T> {
    return { _tag: 'None' };
}

function isSome<T>(option: Option<T>): option is Some<T> {
    return option._tag === 'Some';
}

function isNone<T>(option: Option<T>): option is None {
    return option._tag === 'None';
}

// Option 工具函数
function map<T, U>(option: Option<T>, fn: (value: T) => U): Option<U> {
    if (isSome(option)) {
        return some(fn(option.value));
    }
    return none();
}

function flatMap<T, U>(
    option: Option<T>, 
    fn: (value: T) => Option<U>
): Option<U> {
    if (isSome(option)) {
        return fn(option.value);
    }
    return none();
}

function getOrElse<T>(option: Option<T>, defaultValue: T): T {
    if (isSome(option)) {
        return option.value;
    }
    return defaultValue;
}

// 使用
function findUser(id: number): Option<User> {
    const user = userDatabase.find(id);
    return user ? some(user) : none();
}

const user = findUser(123);
const name = isSome(user) ? user.value.name : 'Guest';
```

### Result 类型

```typescript
// Result 类型实现
type Result<T, E> = Ok<T> | Err<E>;

interface Ok<T> {
    readonly _tag: 'Ok';
    readonly value: T;
}

interface Err<E> {
    readonly _tag: 'Err';
    readonly error: E;
}

function ok<T, E>(value: T): Result<T, E> {
    return { _tag: 'Ok', value };
}

function err<T, E>(error: E): Result<T, E> {
    return { _tag: 'Err', error };
}

function isOk<T, E>(result: Result<T, E>): result is Ok<T> {
    return result._tag === 'Ok';
}

function isErr<T, E>(result: Result<T, E>): result is Err<E> {
    return result._tag === 'Err';
}

// Result 工具函数
function map<T, U, E>(result: Result<T, E>, fn: (value: T) => U): Result<U, E> {
    if (isOk(result)) {
        return ok(fn(result.value));
    }
    return result;
}

function mapErr<T, E, F>(result: Result<T, E>, fn: (error: E) => F): Result<T, F> {
    if (isErr(result)) {
        return err(fn(result.error));
    }
    return result;
}

function flatMap<T, U, E>(
    result: Result<T, E>, 
    fn: (value: T) => Result<U, E>
): Result<U, E> {
    if (isOk(result)) {
        return fn(result.value);
    }
    return result;
}

// 使用
function divide(a: number, b: number): Result<number, string> {
    if (b === 0) {
        return err('Cannot divide by zero');
    }
    return ok(a / b);
}

const result = divide(10, 2);
if (isOk(result)) {
    console.log(result.value);  // 5
} else {
    console.error(result.error);
}
```

## 总结

类型守卫是 TypeScript 类型系统的核心组成部分：

1. **typeof/instanceof**：基础类型检查
2. **自定义守卫**：使用 `is` 谓词
3. **可辨识联合**：最佳实践
4. **never 穷尽检查**：保证类型安全
5. **组合守卫**：处理复杂类型

掌握这些技巧可以写出更安全、更可维护的 TypeScript 代码。
