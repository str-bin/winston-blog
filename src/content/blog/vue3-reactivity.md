---
title: 'Vue3响应式系统：深入理解Proxy与Ref'
description: '全面解析Vue3的响应式系统，理解Proxy、Reflect、Ref、Reactive的工作原理和最佳实践。'
pubDate: '2024-01-22'
tags: ['框架']
---

# Vue3响应式系统：深入理解Proxy与Ref

Vue3重写了响应式系统，从Object.defineProperty升级为基于Proxy的新实现。本文将深入剖析Vue3响应式的核心机制，帮助你理解数据变化如何自动触发视图更新。

## 响应式基础

### Vue2 vs Vue3

```javascript
// Vue2: Object.defineProperty
// 缺点：
// 1. 无法监听数组下标变化
// 2. 需要递归遍历所有属性
// 3. 无法监听新增/删除属性

// Vue3: Proxy
// 优点：
// 1. 直接代理整个对象
// 2. 支持数组下标监听
// 3. 自动监听新增属性
// 4. 更好的性能
```

### 基本响应式示例

```javascript
import { reactive, ref, computed, watch, effect } from 'vue';

// reactive - 创建响应式对象
const state = reactive({
  count: 0,
  user: {
    name: 'John',
    age: 30
  }
});

// 修改值触发更新
state.count++; // 自动更新视图

// ref - 创建响应式引用
const countRef = ref(0);

// 访问值需要 .value
countRef.value++;

// 在模板中自动解包
// <div>{{ countRef }}</div> // 无需 .value

// computed - 计算属性
const doubleCount = computed(() => {
  return state.count * 2;
});
```

## Proxy深度解析

### Proxy基本用法

```javascript
// Proxy语法
const proxy = new Proxy(target, handler);

// 基本拦截
const obj = { name: 'John' };

const proxy = new Proxy(obj, {
  // 读取属性
  get(target, property, receiver) {
    console.log(`读取 ${property}`);
    return Reflect.get(target, property, receiver);
  },
  
  // 设置属性
  set(target, property, value, receiver) {
    console.log(`设置 ${property} = ${value}`);
    return Reflect.set(target, property, value, receiver);
  },
  
  // 删除属性
  deleteProperty(target, property) {
    console.log(`删除 ${property}`);
    return Reflect.deleteProperty(target, property);
  },
  
  // 属性存在检查
  has(target, property) {
    console.log(`检查 ${property}`);
    return Reflect.has(target, property);
  },
  
  // 获取原型
  getPrototypeOf(target) {
    return Object.getPrototypeOf(target);
  }
});

proxy.name;      // 触发 get
proxy.name = 22; // 触发 set
delete proxy.name; // 触发 deleteProperty
'name' in proxy; // 触发 has
```

### Vue3响应式实现

```javascript
// 简化的Vue3响应式实现
function reactive(target) {
  // 如果已经是响应式，直接返回
  if (isReactive(target)) {
    return target;
  }
  
  // 创建Proxy
  return new Proxy(target, {
    get(target, key, receiver) {
      // 收集依赖
      track(target, key);
      
      const result = Reflect.get(target, key, receiver);
      
      // 如果是对象，递归响应式
      if (isObject(result)) {
        return reactive(result);
      }
      
      return result;
    },
    
    set(target, key, value, receiver) {
      const oldValue = target[key];
      const result = Reflect.set(target, key, value, receiver);
      
      // 触发更新
      if (oldValue !== value) {
        trigger(target, key, value, oldValue);
      }
      
      return result;
    },
    
    deleteProperty(target, key) {
      const oldValue = target[key];
      const result = Reflect.deleteProperty(target, key);
      
      if (result) {
        trigger(target, key, undefined, oldValue);
      }
      
      return result;
    }
  });
}
```

## 依赖收集与触发

### 依赖收集系统

```javascript
// 依赖收集器
class Dep {
  constructor() {
    this.subscribers = new Set();
  }
  
  // 添加依赖
  depend() {
    if (activeEffect) {
      this.subscribers.add(activeEffect);
    }
  }
  
  // 触发更新
  notify() {
    this.subscribers.forEach(effect => effect());
  }
}

// 全局变量存储当前活跃的effect
let activeEffect = null;

// effect函数
function effect(fn) {
  activeEffect = fn;
  fn(); // 执行一次，触发get，收集依赖
  activeEffect = null;
}

// 使用示例
const data = reactive({ count: 0 });
const dep = new Dep();

effect(() => {
  console.log('count is:', data.count);
  dep.depend();
});

data.count = 1; // 触发notify，输出: count is: 1
```

### 完整的依赖系统

```javascript
// targetMap: WeakMap<target, Map<key, Dep>>
const targetMap = new WeakMap();

function track(target, key) {
  // 获取target对应的depsMap
  let depsMap = targetMap.get(target);
  if (!depsMap) {
    depsMap = new Map();
    targetMap.set(target, depsMap);
  }
  
  // 获取key对应的dep
  let dep = depsMap.get(key);
  if (!dep) {
    dep = new Dep();
    depsMap.set(key, dep);
  }
  
  // 收集依赖
  dep.depend();
}

function trigger(target, key, value, oldValue) {
  const depsMap = targetMap.get(target);
  if (!depsMap) return;
  
  const dep = depsMap.get(key);
  if (dep) {
    dep.notify();
  }
}
```

## Ref与Reactive

### ref实现原理

```javascript
// ref实现
class RefImpl {
  constructor(value) {
    this._value = isObject(value) ? reactive(value) : value;
    this.dep = new Dep();
  }
  
  get value() {
    // 收集依赖
    this.dep.depend();
    return this._value;
  }
  
  set value(newValue) {
    // 触发更新
    this._value = isObject(newValue) ? reactive(newValue) : newValue;
    this.dep.notify();
  }
}

// ref工厂函数
function ref(value) {
  return new RefImpl(value);
}

// 自动解包
// 在模板中访问ref不需要.value
// 但在脚本中需要
```

### reactive的边界情况

```javascript
// reactive的限制
const state = reactive({});

// 重新赋值会丢失响应性
state.user = { name: 'John' }; // ❌ 失去响应式

// 应该使用扩展运算符
state.user = { ...state.user, name: 'John' };

// 或者完全替换
state.user = reactive({ name: 'John' });

// 数组问题
const arr = reactive([1, 2, 3]);

// 使用索引赋值
arr[0] = 100; // ✓ Vue3支持

// 使用数组方法
arr.push(4);  // ✓ Vue3支持

// 替换整个数组
arr = reactive([4, 5, 6]); // ✗ 失去响应式
```

### toRef和toRefs

```javascript
import { reactive, toRef, toRefs } from 'vue';

const state = reactive({
  name: 'John',
  age: 30
});

// toRef - 创建单个响应式引用
const nameRef = toRef(state, 'name');
nameRef.value = 'Jane'; // 也会更新state
state.name = 'Jane';    // 也会更新nameRef.value

// toRefs - 批量创建响应式引用
const { name, age } = toRefs(state);
// name.value 和 age.value 都是响应式的

// 用途：解构响应式对象时保持响应性
function useUser() {
  const state = reactive({ name: 'John', age: 30 });
  
  // 解构后失去响应式
  // const { name, age } = state; // ❌
  
  // 使用toRefs保持响应式
  return toRefs(state); // ✓ 返回 { name: Ref, age: Ref }
}
```

## Computed与Watch

### computed实现

```javascript
class ComputedRefImpl {
  constructor(getter) {
    this.getter = getter;
    this.dep = new Dep();
    this.dirty = true;
    this._value = undefined;
  }
  
  get value() {
    // 收集依赖
    this.dep.depend();
    
    // 缓存值，dirty为true时重新计算
    if (this.dirty) {
      this._value = this.getter();
      this.dirty = false;
    }
    
    return this._value;
  }
}

// computed setter
const count = ref(0);
const computedCount = computed({
  get: () => count.value * 2,
  set: (val) => { count.value = val / 2; }
});
```

### watch实现

```javascript
import { watch, watchEffect, ref } from 'vue';

const count = ref(0);

// 监听单个ref
watch(count, (newVal, oldVal) => {
  console.log(`count changed: ${oldVal} -> ${newVal}`);
});

// 监听多个ref
watch([count, () => count.value * 2], ([newCount, newDouble]) => {
  console.log(count, newDouble);
});

// 监听对象
const state = reactive({ name: 'John', age: 30 });
watch(
  () => state.name,
  (newName, oldName) => {
    console.log(`name changed: ${oldName} -> ${newName}`);
  }
);

// 深度监听
watch(
  () => state,
  (newState, oldState) => {
    console.log('state changed');
  },
  { deep: true, immediate: true }
);

// watchEffect - 立即执行，自动收集依赖
watchEffect(() => {
  console.log(`count is: ${count.value}`);
  // 自动追踪count.value的变化
});
```

## 响应式进阶

### readonly和shallowReactive

```javascript
import { readonly, shallowReactive, shallowRef, triggerRef } from 'vue';

// readonly - 只读响应式
const original = reactive({ count: 0 });
const readOnly = readonly(original);

readOnly.count = 1; // 警告！无法修改
original.count = 1; // 正常工作

// shallowReactive - 浅层响应式
const shallow = shallowReactive({
  level1: {
    level2: {
      deep: 'value'
    }
  }
});

shallow.level1.level2.deep = 'changed'; // ✗ 不会触发更新
shallow.level1 = { level2: { deep: 'changed' } }; // ✓ 触发更新

// shallowRef - 浅层ref
const shallow = shallowRef({ count: 0 });
shallow.value.count = 1; // ✗ 不会触发更新
shallow.value = { count: 1 }; // ✓ 触发更新

// 手动触发更新
triggerRef(shallow);
```

### customRef自定义响应式

```javascript
import { customRef } from 'vue';

// 自定义ref - 防抖示例
function useDebouncedRef(value, delay = 200) {
  let timeout;
  
  return customRef((track, trigger) => {
    return {
      get() {
        track(); // 收集依赖
        return value;
      },
      set(newValue) {
        clearTimeout(timeout);
        timeout = setTimeout(() => {
          value = newValue;
          trigger(); // 触发更新
        }, delay);
      }
    };
  });
}

// 使用
const debouncedSearch = useDebouncedRef(');
```

## 性能优化实践

### 避免不必要的响应式

```javascript
// ❌ 过度响应式
const hugeData = reactive(generateHugeData());

// ✓ 只响应需要的数据
const { id, name } = props;
const localState = ref(initialValue);

// 使用shallowRef处理大型数据
const hugeList = shallowRef([]);
// 需要时手动触发
hugeList.value = newList;
triggerRef(hugeList);
```

### 响应式与性能

```javascript
// computed缓存
const cached = computed(() => {
  // 只在依赖变化时重新计算
  return expensiveOperation(count.value);
});

// v-memo优化列表
<div v-for="item in items" :key="item.id" v-memo="[item.selected]">
  <!-- 只有selected变化时才重新渲染 -->
</div>
```

## 总结

Vue3响应式系统的核心要点：

1. **Proxy vs defineProperty**：Proxy更强大，可以监听数组和新增属性
2. **依赖收集**：通过track收集依赖，trigger触发更新
3. **Ref vs Reactive**：Ref用于原始类型，Reactive用于对象
4. **computed**：缓存计算结果，只在依赖变化时重新计算
5. **watch**：监听响应式数据变化，执行副作用

深入理解响应式系统，你将能够：
- 更高效地使用Vue3
- 避免常见的响应式陷阱
- 自定义响应式行为
- 优化应用性能
