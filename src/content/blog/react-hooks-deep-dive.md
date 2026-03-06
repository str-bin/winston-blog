---
title: 'React Hooks 深入理解与最佳实践'
description: '全面掌握 React Hooks，包括 useState、useEffect、自定义 Hook 的使用和常见问题'
pubDate: '2024-01-27T00:00:00Z'
tags: ['框架']
---

# React Hooks 深入理解与最佳实践

Hooks 是 React 16.8 引入的新特性，让我们可以在函数组件中使用状态和其他 React 特性。

## useState 深入

```javascript
import { useState, useCallback } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  
  // 函数式更新
  const increment = () => setCount(c => c + 1);
  
  // 对象状态
  const [form, setForm] = useState({
    name: ',
    email: ',
    age: 0
  });
  
  // 单独更新字段
  const updateField = useCallback((field, value) => {
    setForm(prev => ({ ...prev, [field]: value }));
  }, []);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
      
      <input
        value={form.name}
        onChange={e => updateField('name', e.target.value)}
      />
    </div>
  );
}

// 惰性初始化
const expensiveInitialState = () => {
  // 只在首次渲染时执行
  const data = computeExpensiveValue();
  return data;
};

const [data] = useState(expensiveInitialState);

// 或使用 useMemo
const [state, setState] = useState(() => {
  const initial = window.localStorage.getItem('key');
  return initial ? JSON.parse(initial) : defaultValue;
});
```

## useEffect 详解

```javascript
import { useState, useEffect, useRef } from 'react';

function DataFetcher({ url }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    let cancelled = false;
    
    const fetchData = async () => {
      setLoading(true);
      setError(null);
      
      try {
        const response = await fetch(url);
        const json = await response.json();
        
        if (!cancelled) {
          setData(json);
        }
      } catch (err) {
        if (!cancelled) {
          setError(err);
        }
      } finally {
        if (!cancelled) {
          setLoading(false);
        }
      }
    };
    
    fetchData();
    
    // 清理函数
    return () => {
      cancelled = true;
    };
  }, [url]);  // 依赖项
  
  // ...
}

// 订阅示例
function Subscription({ channelId }) {
  const [messages, setMessages] = useState([]);
  
  useEffect(() => {
    const subscription = subscribe(channelId, (message) => {
      setMessages(prev => [...prev, message]);
    });
    
    // 清理订阅
    return () => {
      subscription.unsubscribe();
    };
  }, [channelId]);
  
  return <MessageList messages={messages} />;
}

// 事件监听
function EventComponent() {
  const handleClick = use  useEffect(() => {
    document.addEventListener('keydown', handleRef(null);
  
KeyDown);
    
    return () => {
      document.removeEventListener('keydown', handleKeyDown);
    };
  }, []);
  
  function handleKeyDown(e) {
    console.log('Key pressed:', e.key);
  }
  
  return <button ref={handleClick}>Click me</button>;
}
```

## useCallback 与 useMemo

```javascript
import { useMemo, useCallback, useState } from 'react';

function ExpensiveComponent({ data, onItemClick }) {
  // useMemo - 缓存计算结果
  const processedData = useMemo(() => {
    console.log('Computing...');
    return data.map(item => ({
      ...item,
      computed: expensiveComputation(item)
    }));
  }, [data]);  // 依赖项
  
  // useCallback - 缓存函数
  const handleClick = useCallback((id) => {
    console.log('Clicked:', id);
    onItemClick(id);
  }, [onItemClick]);  // 依赖项
  
  return (
    <ul>
      {processedData.map(item => (
        <li key={item.id} onClick={() => handleClick(item.id)}>
          {item.computed}
        </li>
      ))}
    </ul>
  );
}

// 避免不必要的渲染
function Parent() {
  const [count, setCount] = useState(0);
  
  // 每次渲染都会创建新函数
  const handleClick = () => {
    console.log(count);
  };
  
  // 使用 useCallback 缓存
  const memoizedHandleClick = useCallback(() => {
    console.log(count);
  }, [count]);
  
  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>
        Count: {count}
      </button>
      {/* 如果 Child 使用 React.memo，需要用 useCallback */}
      <Child onClick={memoizedHandleClick} />
    </div>
  );
}
```

## 自定义 Hook

```javascript
// useLocalStorage
function useLocalStorage(key, initialValue) {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(error);
      return initialValue;
    }
  });
  
  const setValue = (value) => {
    try {
      const valueToStore = value instanceof Function 
        ? value(storedValue) 
        : value;
      
      setStoredValue(valueToStore);
      window.localStorage.setItem(key, JSON.stringify(valueToStore));
    } catch (error) {
      console.error(error);
    }
  };
  
  return [storedValue, setValue];
}

// 使用
function App() {
  const [name, setName] = useLocalStorage('name', ');
  
  return (
    <input
      value={name}
      onChange={e => setName(e.target.value)}
    />
  );
}

// useFetch
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    const fetchData = async () => {
      setLoading(true);
      
      try {
        const response = await fetch(url);
        const json = await response.json();
        setData(json);
      } catch (err) {
        setError(err);
      } finally {
        setLoading(false);
      }
    };
    
    fetchData();
  }, [url]);
  
  return { data, loading, error };
}

// useDebounce
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);
    
    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);
  
  return debouncedValue;
}

// 使用防抖
function SearchComponent() {
  const [query, setQuery] = useState(');
  const debouncedQuery = useDebounce(query, 300);
  
  useEffect(() => {
    if (debouncedQuery) {
      searchAPI(debouncedQuery);
    }
  }, [debouncedQuery]);
  
  return (
    <input
      value={query}
      onChange={e => setQuery(e.target.value)}
    />
  );
}
```

## Hooks 规则

```javascript
// ❌ 错误的用法
function BadComponent() {
  if (condition) {
    const [state, setState] = useState(0);  // 错误：不能在条件语句中使用
  }
  
  for (let i = 0; i < 10; i++) {
    useEffect(() => {}, []);  // 错误：不能在循环中使用
  }
  
  return <div>{useState()}</div>;  // 错误：不能在 JSX 中使用
}

// ✅ 正确的用法
function GoodComponent() {
  const [state, setState] = useState(0);
  
  useEffect(() => {
    // 副作用逻辑
  }, [state]);  // 依赖项
  
  return <div>{state}</div>;
}

// 使用 ESLint 插件强制规则
// npm install eslint-plugin-react-hooks

// .eslintrc.js
module.exports = {
  plugins: ['react-hooks'],
  rules: {
    'react-hooks/rules-of-hooks': 'error',
    'react-hooks/exhaustive-deps': 'warn'
  }
};
```
