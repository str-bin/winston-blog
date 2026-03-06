---
title: 'JavaScript 内存泄漏排查与实践'
description: '深入理解内存泄漏的原理，掌握 Chrome DevTools 定位和修复内存问题'
pubDate: '2024-02-18T00:00:00Z'
tags: ['性能']
---

# JavaScript 内存泄漏排查与实践

内存泄漏是 Web 应用中常见但难以发现的问题。当应用持续运行时，未释放的内存会逐渐累积，最终导致页面变卡甚至崩溃。本文将深入探讨内存泄漏的原理、检测方法和修复策略。

## 内存管理基础

### JavaScript 内存分配

```javascript
// 内存分配示例
function allocateMemory() {
    // 堆内存分配
    const obj = { name: 'test', data: new Array(10000) };
    
    // 闭包 - 常见泄漏源
    const closure = (() => {
        const largeData = new Array(100000);
        return () => largeData; // 引用无法释放
    })();
    
    // 全局变量 - 不会被垃圾回收
    window.globalData = new Array(100000);
    
    // 定时器
    const timer = setInterval(() => {
        console.log('Running');
    }, 1000);
    
    return { obj, closure, timer };
}
```

### 垃圾回收机制

```javascript
// JavaScript 垃圾回收
const garbageCollection = {
    // 引用计数 - 无法处理循环引用
    referenceCounting: `
        let obj = { ref: null };
        obj.ref = obj; // 循环引用
        obj = null; // 仍被引用，无法回收
    `,
    
    // 标记清除 - 主流算法
    markAndSweep: `
        1. 标记阶段: 从根对象开始标记所有可达对象
        2. 清除阶段: 清除未标记的对象
        3. 整理阶段: 移动对象减少内存碎片
    `,
    
    // V8 分代回收
    generational: `
        新生代: 快速但频繁
        老生代: 慢但较少
        大对象区: 单独处理
    `
};
```

## 常见内存泄漏场景

### 1. 全局变量

```javascript
// 意外的全局变量
function leak1() {
    leakedData = new Array(100000); // 未声明的全局变量
}

// 解决方法
function noLeak1() {
    'use strict';
    const data = new Array(100000);
}

// this 指向全局对象
function leak2() {
    this.data = new Array(100000); // window.data
}

// 解决方法
function noLeak2() {
    'use strict';
    const data = new Array(100000);
}
```

### 2. 闭包

```javascript
// 闭包泄漏
function createLeak() {
    const largeData = new Array(100000);
    
    // 定时器未清理
    setInterval(() => {
        console.log(largeData.length);
    }, 1000);
    
    return function() {
        return largeData; // 闭包持有引用
    };
}

// 正确做法
function noLeak() {
    const largeData = new Array(100000);
    
    const cache = new Map();
    
    return function() {
        if (!cache.has('data')) {
            cache.set('data', largeData.slice(0, 10)); // 只保留需要的数据
        }
        return cache.get('data');
    };
}
```

### 3. 事件监听器

```javascript
// 事件监听器泄漏
class LeakyComponent {
    constructor() {
        this.data = new Array(10000);
        
        // 未移除的事件监听
        window.addEventListener('resize', this.handleResize);
        window.addEventListener('scroll', this.handleScroll);
        
        // DOM 引用
        this.element = document.getElementById('heavy-element');
    }
    
    handleResize = () => {
        console.log(this.data);
    }
    
    handleScroll = () => {
        console.log(this.element);
    }
    
    // 组件销毁时必须清理
    destroy() {
        window.removeEventListener('resize', this.handleResize);
        window.removeEventListener('scroll', this.handleScroll);
        this.element = null;
        this.data = null;
    }
}

// React 中的正确做法
class SafeComponent extends React.Component {
    componentDidMount() {
        window.addEventListener('resize', this.handleResize);
    }
    
    componentWillUnmount() {
        window.removeEventListener('resize', this.handleResize);
    }
}
```

### 4. DOM 引用

```javascript
// DOM 引用泄漏
const elements = [];

function addElement() {
    const div = document.createElement('div');
    div.innerHTML = 'Content';
    document.body.appendChild(div);
    elements.push(div); // 保存引用
}

// 正确做法
function removeElement(index) {
    const element = elements[index];
    if (element) {
        element.remove();
        elements.splice(index, 1); // 移除引用
    }
}

// 清理所有
function clearAll() {
    elements.forEach(el => el.remove());
    elements.length = 0;
}
```

### 5. 定时器和回调

```javascript
// setInterval 泄漏
class TimerLeak {
    start() {
        this.timer = setInterval(() => {
            this.processData();
        }, 100);
    }
    
    processData() {
        this.cache = new Array(1000);
    }
    
    destroy() {
        clearInterval(this.timer);
        this.timer = null;
    }
}

// Promise 和回调泄漏
class AsyncLeak {
    async load() {
        this.data = new Array(100000);
        
        // 未取消的请求
        this.fetch = fetch('/api/data').then(res => res.json());
    }
    
    destroy() {
        // AbortController 可以取消请求
        if (this.abortController) {
            this.abortController.abort();
        }
    }
}
```

## 检测内存泄漏

### Chrome DevTools 内存分析

```javascript
// 内存分析步骤
const memoryAnalysis = {
    // 1. 记录堆快照
    heapSnapshot: `
        DevTools > Memory > Heap Snapshot
        1. 点击 "Take heap snapshot"
        2. 执行操作
        3. 再拍一张快照
        4. 对比两张快照
    `,
    
    // 2. 分配时间线
    allocationTimeline: `
        DevTools > Memory > Allocation instrumentation on timeline
        1. 开始录制
        2. 执行操作
        3. 停止录制
        4. 查看蓝色条 - 未释放的内存
    `,
    
    // 3. 内存分配采样
    sampling: `
        DevTools > Memory > Allocation sampling
        1. 开始录制
        2. 执行操作
        3. 停止录制
        4. 查看调用栈
    `
};
```

### 内存监控代码

```javascript
// 手动监控内存
class MemoryMonitor {
    constructor() {
        this.samples = [];
    }
    
    start() {
        this.interval = setInterval(() => {
            const memory = performance.memory;
            this.samples.push({
                timestamp: Date.now(),
                usedJSHeapSize: memory.usedJSHeapSize,
                totalJSHeapSize: memory.totalJSHeapSize,
                jsHeapSizeLimit: memory.jsHeapSizeLimit
            });
        }, 1000);
    }
    
    stop() {
        clearInterval(this.interval);
    }
    
    report() {
        const max = Math.max(...this.samples.map(s => s.usedJSHeapSize));
        const min = Math.min(...this.samples.map(s => s.usedJSHeapSize));
        console.log(`Memory: ${(min/1024/1024).toFixed(2)}MB - ${(max/1024/1024).toFixed(2)}MB`);
    }
}

// 使用
const monitor = new MemoryMonitor();
monitor.start();

// 执行操作后
// monitor.stop();
// monitor.report();
```

### 自动化内存测试

```javascript
// Puppeteer 内存泄漏检测
const { puppeteer } = require('puppeteer');

async function detectMemoryLeak() {
    const browser = await puppeteer.launch();
    const page = await browser.newPage();
    
    const memorySnapshots = [];
    
    // 多次执行操作
    for (let i = 0; i < 10; i++) {
        await page.goto('http://localhost:3000');
        await page.click('#button'); // 执行操作
        
        const metrics = await page.metrics();
        memorySnapshots.push(metrics.JSHeapUsedSize);
        
        await page.waitForTimeout(1000);
    }
    
    // 检测趋势
    const growth = memorySnapshots[memorySnapshots.length - 1] - memorySnapshots[0];
    const growthRate = growth / memorySnapshots[0];
    
    if (growthRate > 0.1) {
        console.error(`Memory leak detected! Growth rate: ${(growthRate * 100).toFixed(2)}%`);
    }
    
    await browser.close();
}
```

## 修复策略

### 使用 WeakMap 和 WeakSet

```javascript
// 使用 WeakMap 避免泄漏
const cache = new WeakMap();

function processData(element) {
    if (cache.has(element)) {
        return cache.get(element);
    }
    
    const result = heavyComputation(element);
    cache.set(element, result);
    return result;
}

// WeakSet 存储临时对象
const observers = new WeakSet();

function addObserver(element) {
    observers.add(element);
}

function hasObserver(element) {
    return observers.has(element);
}
```

### 缓存清理机制

```javascript
// LRU 缓存实现
class LRUCache {
    constructor(maxSize = 100) {
        this.maxSize = maxSize;
        this.cache = new Map();
    }
    
    get(key) {
        if (!this.cache.has(key)) return null;
        
        const value = this.cache.get(key);
        this.cache.delete(key);
        this.cache.set(key, value);
        
        return value;
    }
    
    set(key, value) {
        if (this.cache.has(key)) {
            this.cache.delete(key);
        } else if (this.cache.size >= this.maxSize) {
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        
        this.cache.set(key, value);
    }
    
    clear() {
        this.cache.clear();
    }
}

// 定时清理缓存
class AutoCleanupCache extends LRUCache {
    constructor(maxSize = 100, ttl = 60000) {
        super(maxSize);
        this.ttl = ttl;
        this.timestamps = new Map();
        
        setInterval(() => this.cleanup(), ttl / 2);
    }
    
    set(key, value) {
        super.set(key, value);
        this.timestamps.set(key, Date.now());
    }
    
    cleanup() {
        const now = Date.now();
        for (const [key, time] of this.timestamps) {
            if (now - time > this.ttl) {
                this.cache.delete(key);
                this.timestamps.delete(key);
            }
        }
    }
}
```

### React 内存管理

```javascript
// React 组件中的内存管理
class SafeReactComponent extends React.Component {
    constructor(props) {
        super(props);
        this.cache = new Map();
        this.abortController = null;
    }
    
    componentDidMount() {
        this.fetchData();
    }
    
    componentWillUnmount() {
        // 清理所有资源
        this.cache.clear();
        
        if (this.abortController) {
            this.abortController.abort();
        }
        
        // 清理定时器
        if (this.timer) {
            clearInterval(this.timer);
        }
        
        // 移除事件监听
        window.removeEventListener('resize', this.handleResize);
    }
    
    fetchData = async () => {
        this.abortController = new AbortController();
        
        try {
            const response = await fetch('/api/data', {
                signal: this.abortController.signal
            });
            const data = await response.json();
            this.setState({ data });
        } catch (error) {
            if (error.name !== 'AbortError') {
                console.error(error);
            }
        }
    };
}

// Hooks 方式
function useDataFetcher(url) {
    const [data, setData] = useState(null);
    const abortControllerRef = useRef(null);
    
    useEffect(() => {
        abortControllerRef.current = new AbortController();
        
        fetch(url, { signal: abortControllerRef.current.signal })
            .then(res => res.json())
            .then(setData);
        
        return () => abortControllerRef.current?.abort();
    }, [url]);
    
    return data;
}
```

## 内存优化技巧

### 对象池

```javascript
// 对象池模式
class ObjectPool {
    constructor(factory, initialSize = 10) {
        this.factory = factory;
        this.pool = [];
        
        for (let i = 0; i < initialSize; i++) {
            this.pool.push(this.factory());
        }
    }
    
    acquire() {
        return this.pool.pop() || this.factory();
    }
    
    release(obj) {
        if (this.pool.length < 100) {
            this.pool.push(obj);
        }
    }
    
    clear() {
        this.pool = [];
    }
}

// 使用示例
const vectorPool = new ObjectPool(() => ({ x: 0, y: 0 }));

function getVector() {
    return vectorPool.acquire();
}

function returnVector(v) {
    v.x = 0;
    v.y = 0;
    vectorPool.release(v);
}
```

### 懒加载大对象

```javascript
// 懒加载大型数据
class LazyLoader {
    constructor() {
        this.cache = new Map();
    }
    
    getData(key, loader) {
        if (this.cache.has(key)) {
            return this.cache.get(key);
        }
        
        const data = loader();
        this.cache.set(key, data);
        
        return data;
    }
    
    clear() {
        this.cache.clear();
    }
}

// 分片处理大型数组
function processLargeArray(arr, chunkSize = 1000) {
    const results = [];
    
    for (let i = 0; i < arr.length; i += chunkSize) {
        const chunk = arr.slice(i, i + chunkSize);
        results.push(...processChunk(chunk));
        
        // 让出主线程
        if (i + chunkSize < arr.length) {
            yield Promise.resolve();
        }
    }
    
    return results;
}
```

## 最佳实践总结

1. **避免全局变量**：使用 let/const，启用严格模式
2. **清理事件监听**：组件销毁时移除所有监听器
3. **清理定时器**：clearInterval/clearTimeout
4. **清理 DOM 引用**：移除不再需要的 DOM 引用
5. **使用 WeakMap**：临时存储对象引用
6. **实现缓存清理**：防止缓存无限增长
7. **定期监控内存**：使用 DevTools 检测泄漏
8. **编写测试**：自动化内存泄漏检测

通过系统性的内存管理，可以构建更稳定、性能更好的 Web 应用。
