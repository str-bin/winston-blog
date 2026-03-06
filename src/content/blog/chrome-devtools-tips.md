---
title: 'Chrome DevTools 高级使用技巧'
description: '掌握 Chrome 开发者工具的高级功能，提升前端调试和问题排查效率'
pubDate: '2024-01-29T00:00:00Z'
tags: ['性能']
---

# Chrome DevTools 高级使用技巧

Chrome DevTools 是前端开发者最重要的调试工具，本文介绍一些高级技巧。

## Elements 面板

### 快捷操作

```javascript
// 在 Elements 面板中：
// Ctrl+F / Cmd+F - 搜索 DOM 元素
// Ctrl+Shift+P / Cmd+Shift+P - 命令面板
// h - 隐藏元素
// Delete - 删除元素
// dd - 拖放元素
// 拖动调整元素大小
```

### 强制状态

```css
/* 在 Elements 面板的 Styles 面板中： */
/* 强制元素状态 */
:hov
// 勾选：
// :hover
// :active  
// :focus
// :focus-within
// :visited
```

## Console 高级用法

```javascript
// 1. 选择器 API
$$('div')  // 返回所有 div 元素
$('div')   // 返回第一个 div 元素
$x('//div')  // XPath 选择

// 2. 格式化输出
console.log('%cHello World', 'color: red; font-size: 20px');
console.log('%cSuccess', 'color: green', 'data:', {a: 1});
console.log('%cWarning', 'color: orange', 'data:', {a: 1});
console.log('%cError', 'color: red', 'data:', {a: 1});

// 表格输出
console.table([
  { name: 'John', age: 30 },
  { name: 'Jane', age: 25 }
]);

// 分组输出
console.group('User Info');
console.log('Name: John');
console.log('Age: 30');
console.groupEnd();

// 计时
console.time('loop');
for (let i = 0; i < 100000; i++) {}
console.timeEnd('loop');

// 条件断点
// 在代码中添加
debugger;

// 或右键添加条件断点
```

## Network 面板

```javascript
// 1. 过滤请求
// domain:example.com - 特定域名
// has-response-header:content-type - 响应头
// method:POST - 请求方法
// status-code:200 - 状态码
// larger-than:1000 - 大于某大小
// -domain:example.com - 排除

// 2. 复制请求
// 右键 Copy -> Copy as cURL

// 3. 重新发送请求
// 右键 -> Replay XHR / Fetch

// 4. 模拟慢速网络
// Network 面板 -> Throttling -> 选择预设
```

## Sources 面板

```javascript
// 1. 断点类型
// 行断点 - 代码行
// 条件断点 - 右键行号 -> Add conditional breakpoint
// DOM 断点 - Elements -> 右键元素 -> Break on
// XHR/Fetch 断点 - Network -> 右键 -> Break on
// 异常断点 - Pause on exceptions

// 2. 调试技巧
// scope 变量查看
// watch 表达式
// Call Stack 调用栈
// 异步堆栈追踪

// 3. 代码覆盖率
// Command Palette -> Coverage
// 点击 Record 按钮
// 刷新页面
// 查看绿色（使用）/红色（未使用）代码
```

## Application 面板

```javascript
// 1. Storage
// Local Storage - 本地存储
// Session Storage - 会话存储
// Cookies - Cookie
// IndexedDB - 索引数据库
// Web SQL - Web SQL（已废弃）

// 2. Cache
// Cache Storage
// Application Cache

// 3. Service Workers
// 离线应用
// 后台同步
// 推送通知
```

## 性能优化

```javascript
// 1. Performance 面板
// 录制页面加载过程
// 分析 FPS
// 识别长任务
// 查找布局抖动

// 2. Lighthouse
// 性能审计
// 最佳实践
// SEO
// 可访问性
// PWA

// 3. Memory 面板
// 堆快照分析
// 内存泄漏检测
// 对比快照
```

## 命令面板

```javascript
// Ctrl+Shift+P / Cmd+Shift+P

// 常用命令
// Show Sensors - 传感器面板
// Show Animations - 动画检查器
// Show Coverage - 代码覆盖率
// Show Performance Monitor - 性能监控
// Clear Cookies - 清除 Cookie
// Disable JavaScript - 禁用 JS
// Theme: Dark - 切换主题
// Rendering - 渲染设置
```

## 移动端调试

```javascript
// 1. 设备模式
// Ctrl+Shift+M / Cmd+Shift+M

// 2. 传感器模拟
// More options -> More settings -> Sensors
// 位置模拟
// 触屏模拟
// 网络节流

// 3. 远程调试
// chrome://inspect/#devices
// USB 调试 Android
// Safari 调试 iOS
```
