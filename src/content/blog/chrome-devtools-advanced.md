---
title: 'Chrome DevTools 高级使用技巧：开发者必备神器'
description: '掌握 Chrome DevTools 高级功能，提升调试效率和性能优化能力。'
pubDate: '2024-01-28'
tags: ['性能']
---

> 你还在用 `console.log` 调试？
> 人家用 DevTools 3 分钟定位的问题，你花了 3 小时。

DevTools 是前端开发者最重要的工具。这篇文章，帮你彻底掌握它。

## 1. Elements 面板

### 1.1 快速定位元素

```javascript
// 快捷键
// Mac: Cmd + Shift + P
// Windows: Ctrl + Shift + P

// 在 DevTools 中输入 ">hide" 可以隐藏选中元素
// 输入 ">capture node screenshot" 可以截图
```

### 1.2 编辑样式

```css
/* 直接双击 CSS 属性值可以修改 */
element.style.color = 'red'

/* 右键选择 "Edit as HTML" 可以直接编辑 DOM */
```

### 1.3 事件监听

```javascript
// 在 Elements 面板
// 选中元素 → 右侧 Event Listeners

// 查看某个事件是否绑定
// 点击箭头可以跳转到源代码
```

---

## 2. Console 面板

### 2.1 高级输出

```javascript
// ✅ 格式化输出
console.log('Hello %s', 'World'); // Hello World

// ✅ 表格输出
console.table([
  { name: 'Tom', age: 18 },
  { name: 'Jerry', age: 20 }
]);

// ✅ 分组输出
console.group('User Info');
console.log('Name: Tom');
console.log('Age: 18');
console.groupEnd();

// ✅ 计时
console.time('fetch');
fetch('/api').then(() => console.timeEnd('fetch'));
```

### 2.2 常用 API

```javascript
// $0 - 当前选中元素
$0.style.border = '1px solid red';

// $1 - 上一个选中元素
// $_ - 上一个表达式的结果

// 常用选择器
$$('div') // 返回 NodeList
$x('//div') // XPath
```

---

## 3. Network 面板

### 3.1 常用功能

```javascript
// 1. 过滤请求
// - domain:example.com 只看某个域名
// - status-code:200 只看成功请求
// - larger:100KB 只看大于 100KB 的

// 2. 禁用缓存
// ✓ Disable cache（开发时保持勾选）

// 3. 模拟慢速网络
// Network 面板 → Throttling → Fast 3G
```

### 3.2 查看请求详情

```javascript
// Headers - 请求头、响应头
// Preview - 预览响应（JSON、图片等）
// Response - 原始响应
// Timing - 请求耗时分析

// Waterfall - 看出哪些请求在等待
```

---

## 4. Performance 面板

### 4.1 性能分析

```javascript
// 1. 开始录制
// 点击 Record → 做操作 → Stop

// 2. 关键指标
// - FPS: 60 以上流畅
// - CPU: 看哪些任务占用高
// - Network: 请求耗时

// 3. 查看帧率
// 按 ↑ ↓ 可以看到每帧的详情
```

### 4.2 Memory 面板

```javascript
// 内存泄漏排查
// 1. 录制一段时间的操作
// 2. 做垃圾回收（点击 trash 图标）
// 3. 对比快照

// 查看内存分布
// Summary: 按构造函数分组
// Comparison: 对比两个快照
// Containment: 查看对象结构
// Statistics: 内存占用饼图
```

---

## 5. Application 面板

### 5.1 Cookie 和 Storage

```javascript
// 查看
// Application → Storage → Cookies / Local Storage / Session Storage

// 增删改
// 直接双击编辑
```

### 5.2 Service Workers

```javascript
// 查看 SW 状态
// Application → Service Workers
// - 红色 offline 表示离线
// - 绿色表示正在运行
```

---

## 6. 快捷键大全

| 功能 | Mac | Windows |
|------|-----|---------|
| 快速切换面板 | Cmd + 1-8 | Ctrl + 1-8 |
| 搜索文件 | Cmd + P | Ctrl + P |
| 全局搜索 | Cmd + Shift + F | Ctrl + Shift + F |
| 快速定位元素 | Cmd + Shift + C | Ctrl + Shift + C |
| 清空 Console | Cmd + K | Ctrl + L |

---

## 7. 我的几点思考

1. **快捷键是效率关键** — 记住常用快捷键，效率翻倍

2. **Network 面板最重要** — 90% 的问题都能在这里定位

3. **Performance 不是摆设** — 页面卡顿，先录一段看看

4. **Console 不只是 log** — `$0`、`$_`、`console.table` 很好用

5. **移动端调试** — 用 Device Mode + Network 限速，能复现大部分用户问题

---

## 总结

1. **Elements** — DOM 和样式调试
2. **Console** — JavaScript 输出和交互
3. **Network** — 网络请求分析
4. **Performance** — 性能分析
5. **Memory** — 内存泄漏排查

> 记住：多用 DevTools，少用 console.log

---

有问题评论区见 👍