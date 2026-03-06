---
title: 'Vue3 组合式 API 完全指南：深入理解 reactive 与 ref'
description: '深入理解 Vue3 组合式 API 的原理与最佳实践，掌握 reactive、ref、computed 等核心 API。'
pubDate: '2024-01-22'
tags: ['框架']
---

> Vue3 的 Composition API 刚出来时，很多人觉得"这不就是 React Hooks 吗"。  
> 其实差别挺大的。

这篇文章，帮你深入理解 Vue3 的组合式 API。

## 1. 为什么需要组合式 API？

### 1.1 Options API 的问题

```javascript
// ❌ 逻辑分散
export default {
  data() { return { count: 0 } },
  methods: { 
    increment() { this.count++ } 
  },
  computed: {
    doubled() { return this.count * 2 }
  },
  mounted() {
    console.log('mounted');
  }
}
```

当组件变复杂时，**逻辑分散**在 data、methods、computed、mounted...

### 1.2 组合式 API 解决

```javascript
// ✅ 逻辑相关代码放一起
import { ref, computed, onMounted } from 'vue';

export function useCounter() {
  const count = ref(0);
  const doubled = computed(() => count.value * 2);
  
  function increment() {
    count.value++;
  }
  
  onMounted(() => {
    console.log('mounted');
  });
  
  return { count, doubled, increment };
}
```

> **我的理解**：组合式 API 就像把"相关功能"打包成一个**use 模块**，哪里用哪里引。

---

## 2. 响应式系统

### 2.1 ref vs reactive

```javascript
import { ref, reactive } from 'vue';

// ref: 基础类型（推荐）
const count = ref(0);
count.value = 1; // 改值需要 .value
console.log(count.value); // 读取

// reactive: 对象类型
const state = reactive({
  name: 'Tom',
  age: 18
});
state.name = 'Jerry'; // 直接改
console.log(state.name); // 直接读

// ❌ ref 不能这样用
// const obj = ref({ name: 'Tom' });
// obj.name = 'Jerry'; // 错！
// obj.value.name = 'Jerry'; // 对
```

### 2.2 响应式原理

```javascript
// Vue3 用 Proxy 实现响应式
const reactive = (target) => {
  return new Proxy(target, {
    get(target, key) {
      track(target, key); // 收集依赖
      return Reflect.get(target, key);
    },
    set(target, key, value) {
      trigger(target, key); // 触发更新
      return Reflect.set(target, key, value);
    }
  });
};
```

---

## 3. computed 和 watch

### 3.1 computed

```javascript
import { ref, computed } from 'vue';

const firstName = ref('Tom');
const lastName = ref('Lee');

// 计算属性：自动缓存
const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`;
});

firstName.value = 'Jerry';
console.log(fullName.value); // "Jerry Lee" - 自动更新
```

### 3.2 watch

```javascript
import { ref, watch } from 'vue';

const count = ref(0);

// 监听 ref
watch(count, (newVal, oldVal) => {
  console.log(`count 变了: ${oldVal} -> ${newVal}`);
});

count.value = 1; // 输出: count 变了: 0 -> 1

// 监听多个
watch(
  [count, () => count.value * 2],
  ([newCount, newDoubled]) => {
    console.log(newCount, newDoubled);
  }
);
```

---

## 4. 生命周期

### 4.1 对应关系

| Options API | Composition API |
|------------|------------------|
| created | onMounted |
| mounted | onMounted |
| updated | onUpdated |
| unmounted | onUnmounted |
| errorCaptured | onErrorCaptured |

```javascript
import { 
  onMounted, 
  onUpdated, 
  onUnmounted 
} from 'vue';

onMounted(() => {
  console.log('组件挂载完成');
});

onUpdated(() => {
  console.log('组件更新了');
});

onUnmounted(() => {
  console.log('组件销毁了');
});
```

---

## 5. 组件通信

### 5.1 props 和 emit

```vue
<!-- Parent.vue -->
<template>
  <Child 
    :name="name" 
    @update="handleUpdate" 
  />
</template>

<script setup>
import { ref } from 'vue';
import Child from './Child.vue';

const name = ref('Tom');

function handleUpdate(newName) {
  name.value = newName;
}
</script>

<!-- Child.vue -->
<template>
  <button @click="$emit('update', 'Jerry')">
    改名
  </button>
</template>

<script setup>
defineProps({
  name: String
});

defineEmits(['update']);
</script>
```

### 5.2 provide / inject

```javascript
// 祖先组件
import { provide, ref } from 'vue';
const theme = ref('dark');
provide('theme', theme);

// 后代组件
import { inject } from 'vue';
const theme = inject('theme');
```

---

## 6. 自定义 Hook

### 6.1 封装逻辑

```javascript
// useMouse.js
import { ref, onMounted, onUnmounted } from 'vue';

export function useMouse() {
  const x = ref(0);
  const y = ref(0);
  
  function update(e) {
    x.value = e.pageX;
    y.value = e.pageY;
  }
  
  onMounted(() => window.addEventListener('mousemove', update));
  onUnmounted(() => window.removeEventListener('mousemove', update));
  
  return { x, y };
}

// 使用
import { useMouse } from './useMouse';
const { x, y } = useMouse();
```

---

## 7. 我的几点思考

1. **ref vs reactive 选择** — 简单用 ref，对象用 reactive，别混用

2. **Vue3 比 React Hooks 简单** — 没有闭包陷阱，不用关心调用顺序

3. **Hooks 模式是未来** — 逻辑复用更灵活，代码更好组织

4. **不要滥用 composable** — 小项目不必强行用，Options API 也能写得很好

5. **响应式是 Vue 的灵魂** — 理解原理才能更好debug

---

## 总结

1. **ref vs reactive** — ref 包装基础类型，reactive 对象
2. **computed** — 自动缓存的计算属性
3. **watch** — 监听数据变化
4. **生命周期** — onMounted 等
5. **自定义 Hook** — 逻辑复用

> Vue3 的 Composition API，你学会了吗？

---

有问题评论区见 👍