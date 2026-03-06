---
title: 'TypeScript 装饰器完全指南'
description: '深入理解 TypeScript 装饰器，学习类、方法、属性装饰器的使用和高级技巧'
pubDate: '2024-01-31T00:00:00Z'
tags: ['前端基础']
---

# TypeScript 装饰器完全指南

装饰器是 TypeScript 强大的元编程特性，用于修改类、方法、属性的行为。

## 启用装饰器

```json
// tsconfig.json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

## 类装饰器

```typescript
// 基础类装饰器
function Logger(target: Function) {
  console.log('Class created:', target.name);
}

@Logger
class User {
  name: string;
  
  constructor(name: string) {
    this.name = name;
  }
}

// 装饰器工厂
function Logger2(message: string) {
  return function(target: Function) {
    console.log(`${message}: ${target.name}`);
  };
}

@Logger2('Creating class')
class Product {
  name: string;
}

// 修改类
function Freeze(target: Function) {
  Object.freeze(target);
  Object.freeze(target.prototype);
}

@Freeze
class Config {
  static instance: Config;
}

// 单例模式装饰器
function Singleton(target: Function) {
  const original = target;
  
  function construct(...args: any[]) {
    if (Config.instance) {
      return Config.instance;
    }
    Config.instance = original.apply(null, args);
    return Config.instance;
  }
  
  construct.prototype = original.prototype;
  return construct;
}

@Singleton
class Database {
  constructor() {}
}
```

## 方法装饰器

```typescript
// 方法装饰器
function Log(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  
  descriptor.value = function(...args: any[]) {
    console.log(`Calling ${propertyKey} with`, args);
    const result = original.apply(this, args);
    console.log(`Result:`, result);
    return result;
  };
}

class Calculator {
  @Log
  add(a: number, b: number): number {
    return a + b;
  }
}

// 计时装饰器
function Timer(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  
  descriptor.value = function(...args: any[]) {
    const start = performance.now();
    const result = original.apply(this, args);
    const end = performance.now();
    console.log(`${propertyKey} took ${end - start}ms`);
    return result;
  };
}

class DataService {
  @Timer
  fetchData() {
    // 模拟请求
    return new Promise(resolve => setTimeout(() => resolve({}), 100));
  }
}

// 缓存装饰器
function Cache(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const cache = new Map();
  const original = descriptor.value;
  
  descriptor.value = function(...args: any[]) {
    const key = JSON.stringify(args);
    
    if (cache.has(key)) {
      console.log('Returning cached result');
      return cache.get(key);
    }
    
    const result = original.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

class MathService {
  @Cache
  expensiveCalculation(n: number): number {
    console.log('Computing...');
    return n * n;
  }
}
```

## 属性装饰器

```typescript
// 属性装饰器
function ReadOnly(target: any, propertyKey: string) {
  Object.defineProperty(target, propertyKey, {
    writable: false,
    configurable: false
  });
}

class User {
  @ReadOnly
  name = 'John';
}

// 验证装饰器
function Validate(validator: (value: any) => boolean) {
  return function(target: any, propertyKey: string) {
    let value: any;
    
    Object.defineProperty(target, propertyKey, {
      get: () => value,
      set: (newValue) => {
        if (!validator(newValue)) {
          throw new Error(`Invalid value for ${propertyKey}`);
        }
        value = newValue;
      }
    });
  };
}

class Person {
  @Validate(age => age > 0 && age < 150)
  age: number;
}
```

## 装饰器组合

```typescript
// 组合多个装饰器
function First() {
  return function(target: any, key: string, descriptor: PropertyDescriptor) {
    console.log('First');
    return descriptor;
  };
}

function Second() {
  return function(target: any, key: string, descriptor: PropertyDescriptor) {
    console.log('Second');
    return descriptor;
  };
}

class Example {
  @First()
  @Second()
  method() {}
}
// 输出: Second, First（从下到上执行）
```

## 实际应用

```typescript
// 自动路由注册
function Route(path: string) {
  return function(target: any, propertyKey: string) {
    if (!Reflect.hasMetadata('routes', target.constructor)) {
      Reflect.defineMetadata('routes', [], target.constructor);
    }
    const routes = Reflect.getMetadata('routes', target.constructor);
    routes.push({ path, method: propertyKey });
  };
}

class Router {
  @Route('/users')
  getUsers() {}
  
  @Route('/users/:id')
  getUser() {}
}

// 获取路由信息
function getRoutes(target: any) {
  return Reflect.getMetadata('routes', target) || [];
}

// 自定义事件
function Event(eventName: string) {
  return function(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    const original = descriptor.value;
    
    descriptor.value = function(...args: any[]) {
      const result = original.apply(this, args);
      
      // 触发自定义事件
      this.dispatchEvent(new CustomEvent(eventName, {
        detail: { args, result }
      }));
      
      return result;
    };
  };
}
```
