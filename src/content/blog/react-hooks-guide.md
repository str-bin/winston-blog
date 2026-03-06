---
title: 'React Hooks完全指南：深入理解useState/useEffect'
description: 'React Hooks完全指南：状态管理、副作用、useState、useEffect、自定义Hooks'
pubDate: '2024-02-06'
tags: ['框架']
---

# React Hooks完全指南

## 场景引入

"为什么useEffect会无限循环？"
"useState怎么更新不了？"
"这个组件怎么这么难懂！"

Hooks是React最重要的特性之一，本文帮你彻底理解它。

---

## 一、useState

### 1.1 基础用法

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

### 1.2 函数式更新

```jsx
// ❌ 错误
setCount(count + 1);

// ✅ 正确
setCount(prev => prev + 1);
```

---

## 二、useEffect

### 2.1 基础用法

```jsx
useEffect(() => {
  // 每次渲染后执行
  console.log('渲染了');
});

useEffect(() => {
  // 仅首次渲染执行
  fetchData();
}, []);

useEffect(() => {
  // count变化时执行
  document.title = `Count: ${count}`;
}, [count]);
```

### 2.2 清理函数

```jsx
useEffect(() => {
  const subscription = api.subscribe(data);
  
  return () => {
    subscription.unsubscribe();
  };
}, []);
```

---

## 三、自定义Hooks

### 3.1 useLocalStorage

```jsx
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const item = localStorage.getItem(key);
    return item ? JSON.parse(item) : initialValue;
  });
  
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);
  
  return [value, setValue];
}
```

---

## 总结

Hooks让组件逻辑更清晰！

**有问题评论区见！点赞 👍**