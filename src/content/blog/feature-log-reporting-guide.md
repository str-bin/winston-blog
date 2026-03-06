---
title: '前端安全完全指南'
description: '全面解析前端日志上报系统设计，包含pv、uv、点击、曝光、自定义事件等数据采集方案，以及技术实现与最佳实践'
pubDate: '2026-03-02'
tags: ['软技能']
---

在产品迭代和运营过程中，了解用户行为至关重要。日志上报系统就是我们了解用户的"眼睛"。今天分享一下我是如何设计并实现一个完整的前端日志上报系统的。

在实际项目中，我们团队曾经遇到过这样的困境：产品上线后，用户说"不好用"，但具体哪里不好用、什么时候离开的、点击了哪个按钮后离开的，我们一无所知。后来搭建了完整的日志上报系统，才真正开始理解用户的行为模式。

## 什么是日志上报？

日志上报是指在前端收集用户行为数据，并发送到服务端进行存储和分析的过程。简单来说，就是把用户在页面上的各种操作"记录下来"，然后发送给服务器保存。

通过这些数据，我们可以：

- **产品优化** - 了解用户如何使用产品，哪些功能受欢迎
- **转化分析** - 优化产品体验和转化漏斗，找出用户流失的原因
- **问题排查** - 排查线上问题和用户轨迹，快速定位问题
- **数据驱动** - 为数据驱动的决策提供支撑，用数据说话

我建议从项目一开始就规划好日志上报，而不是事后补做。因为很多数据（比如用户第一次访问的来源）是过期不候的。

---

## 需要采集哪些数据？

### 1. 基础数据

**PV（页面浏览量）**

最基础也是最重要的数据，记录用户访问了哪些页面。这是所有分析的基础，没有 PV 就无法计算后续的任何指标。

```javascript
{
  type: 'pageview',
  path: '/blog/frontend-security-guide',
  title: '前端安全完全指南',
  referrer: 'https://google.com',
  timestamp: 1706745600000
}
```

这里说明一下每个字段的意义：
- `path` 是页面的路径，建议用路径而不是完整 URL，方便后续统计和过滤
- `referrer` 可以帮我们了解用户从哪里来，是搜索引擎、外部链接还是直接访问
- `timestamp` 一定要用时间戳，方便后续按时间分析

**UV（独立访客）**

通过设备或用户标识区分不同访客。UV 是判断产品真实用户规模的核心指标。

```javascript
{
  type: 'pageview',
  userId: 'uuid-xxxx-xxxx',    // 登录用户 ID，未登录时为空
  deviceId: 'device-xxxx-xxxx', // 设备指纹，未登录时用来识别用户
  firstVisitTime: 1706745600000  // 首次访问时间，用于判断新老用户
}
```

> 💡 **小贴士**：deviceId 可以用 UUID 生成算法创建并存储在 localStorage 中。但要注意，隐私法规越来越严格，这种做法可能需要用户授权。

### 2. 行为数据

如果说 PV 是"谁来了"，那行为数据就是"做了什么"。这是我们深入了解用户的核心。

**点击事件**

用户点击了某个元素。这是转化分析的基础，比如我们想知道用户最常点击哪个按钮、购买按钮的点击率如何，都需要用到点击事件。

```javascript
{
  type: 'click',
  element: 'buy-button',      // 元素名称，建议用语义化的名字
  elementPath: '#app > header > .buy-btn',  // CSS 选择器路径，方便定位
  page: '/product/123',      // 所在页面
  timestamp: 1706745600000
}
```

> 💡 **实践经验**：给重要元素添加 `data-log` 属性，而不是依赖 CSS 选择器，这样更可靠。比如 `<button data-log="buy-vip">`。

**曝光事件**

某个元素被用户看到。这对于评估广告、展示位的效果非常重要。用户没看到的内容，曝光再多次也没用。

```javascript
{
  type: 'exposure',
  element: 'banner-home-top',
  elementPath: '#app > .banner',
  page: '/',
  duration: 3000,  // 曝光时长（毫秒）
  timestamp: 1706745600000
}
```

曝光事件的核心是判断"用户是否真的看到了"。通常使用 IntersectionObserver，当元素进入可视区域超过 50% 且停留一定时间（比如 1 秒）才算一次有效曝光。

**停留时长**

用户在页面或元素上的停留时间。这个指标直接反映页面的吸引力，停留时间越长，说明内容越吸引人。

```javascript
{
  type: 'stay',
  page: '/blog/frontend-security-guide',
  duration: 45000,  // 停留 45 秒
  scrollDepth: 75,  // 滚动深度 75%
  timestamp: 1706745600000
}
```

> 💡 **注意**：停留时长的计算通常是在用户离开页面时（`beforeunload` 或 `visibilitychange`）用当前时间减去进入时间来计算。

### 3. 自定义事件

业务相关的特定行为。每个产品都有自己的核心指标，比如电商的"下单成功"、社交的"发布动态"、教育的"完成课程"等。这些业务特定的行为就需要用自定义事件来采集。

```javascript
{
  type: 'custom',
  event: 'purchase_success',
  properties: {
    productId: 'prod-123',
    productName: 'VIP会员',
    amount: 99,
    paymentMethod: 'wechat'
  },
  timestamp: 1706745600000
}
```

### 4. 环境数据

帮助分析用户画像的基础信息。这些数据看似简单，但对于理解我们的用户群体非常重要。比如：

- 如果发现大部分用户用 iOS，说明我们可能需要优先优化 iOS 体验
- 如果发现很多用户在弱网环境下使用，可能需要考虑离线功能
- 屏幕分辨率信息可以帮助我们做响应式适配的决策

```javascript
{
  // 设备信息
  device: 'iPhone 15 Pro',
  os: 'iOS 17.2',
  browser: 'Safari',
  browserVersion: '17.2',
  screenWidth: 393,
  screenHeight: 852,
  devicePixelRatio: 3,

  // 网络信息
  networkType: 'wifi',
  effectiveType: '4g',

  // 地理位置（需要用户授权）
  country: 'China',
  province: 'Beijing',
  city: 'Beijing',

  // 应用信息
  appVersion: '1.2.3',
  channel: 'appstore',
  platform: 'ios'
}
```

> 💡 **建议**：环境数据在用户首次访问时采集一次就够了，不需要每次上报都重复采集。可以存在 localStorage 或内存中。

---

## 技术实现

说了这么多要采集的数据，接下来看看怎么实现。首先，我们要封装一个基础的 SDK，这是整个日志上报系统的核心。

### 1. 基础 SDK 设计

```javascript
class LogReporter {
  constructor(options = {}) {
    this.endpoint = options.endpoint || '/api/log';
    this.appId = options.appId;
    this.enableDebug = options.enableDebug || false;

    // 用户和设备标识
    this.userId = this.getUserId();
    this.deviceId = this.getDeviceId();

    // 调试模式
    if (this.enableDebug) {
      console.log('[LogReporter] initialized');
    }
  }

  // 生成或获取设备 ID
  getDeviceId() {
    let deviceId = localStorage.getItem('device_id');
    if (!deviceId) {
      deviceId = 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(
        /[xy]/g,
        c => {
          const r = Math.random() * 16 | 0;
          const v = c === 'x' ? r : (r & 0x3 | 0x8);
          return v.toString(16);
        }
      );
      localStorage.setItem('device_id', deviceId);
    }
    return deviceId;
  }

  // 获取用户 ID（登录后）
  getUserId() {
    return localStorage.getItem('user_id') || ';
  }

  // 设置用户 ID
  setUserId(userId) {
    this.userId = userId;
    localStorage.setItem('user_id', userId);
  }

  // 发送日志
  send(data) {
    const logData = {
      ...data,
      appId: this.appId,
      userId: this.userId,
      deviceId: this.deviceId,
      timestamp: Date.now(),
      url: window.location.href,
      title: document.title
    };

    // 调试模式
    if (this.enableDebug) {
      console.log('[LogReporter]', logData);
    }

    // 发送数据
    this.sendToServer(logData);
  }

  // 发送到服务端
  sendToServer(data) {
    // 方式1：使用 Image 发送（不阻塞主线程）
    const img = new Image();
    img.src = `${this.endpoint}?data=${encodeURIComponent(JSON.stringify(data))}`;

    // 方式2：使用 Beacon API（更可靠）
    // navigator.sendBeacon(this.endpoint, JSON.stringify(data));

    // 方式3：使用 fetch/axios
    // fetch(this.endpoint, {
    //   method: 'POST',
    //   headers: { 'Content-Type': 'application/json' },
    //   body: JSON.stringify(data),
    //   keepalive: true
    // });
  }
}

// 导出单例
window.logReporter = new LogReporter({
  appId: 'my-blog',
  enableDebug: false
});
```

这个 SDK 看起来很简单，但每个部分都有讲究：

- **`appId`**：用来区分不同应用，如果你有多个产品线（比如 APP、小程序、Web），可以通过 appId 区分数据
- **`deviceId`**：用 UUID 算法生成，存储在 localStorage 中，这样用户下次访问还能识别为同一设备
- **`userId`**：用户登录后调用 `setUserId()` 设置，用于关联登录用户的行为
- **`enableDebug`**：开发环境可以打开，方便调试，上线后关闭

关于数据发送方式的选择：
- **Image 方式**：最常用，利用 1x1 像素的图片发起请求，优点是不阻塞 JS，缺点是只能 GET 请求
- **Beacon API**：更现代的方式，即使页面关闭也能保证数据发送成功，IE 不支持
- **fetch/axios**：最灵活，可以发送 POST、携带复杂数据，但要注意使用 `keepalive` 参数

> 💡 **实践经验**：`keepalive` 是个很有用的参数，它允许请求在页面关闭后继续发送，特别适合做"用户离开"这种场景的上报。

### 2. 自动 PV 采集

```javascript
// 页面加载时自动发送 PV
window.addEventListener('load', () => {
  logReporter.send({
    type: 'pageview',
    path: window.location.pathname,
    referrer: document.referrer
  });
});

// 支持 SPA 路由变化
let lastPath = window.location.pathname;
setInterval(() => {
  if (window.location.pathname !== lastPath) {
    lastPath = window.location.pathname;
    logReporter.send({
      type: 'pageview',
      path: lastPath,
      referrer: window.location.href
    });
  }
}, 1000);
```

### 3. 点击事件采集

点击事件有两种采集方式：**手动埋点**和**自动采集**。

**手动埋点**适合重要的业务按钮，比如"购买"、"提交"、"支付"等。这种方式精确可控，但需要改代码。

```javascript
// 手动埋点
document.querySelector('.buy-btn')?.addEventListener('click', function() {
  logReporter.send({
    type: 'click',
    element: 'buy-button',
    elementText: this.textContent.trim()
  });
});
```

**自动采集**更省力，通过事件委托在根节点监听所有点击，然后看被点击的元素是否有 `data-log` 属性。这种方式适合大量通用按钮的采集。

```javascript
// 自动采集（通过事件委托）
document.addEventListener('click', (e) => {
  const target = e.target;
  const dataset = target.dataset;

  // 只采集带有 data-log 属性的元素
  if (dataset.log) {
    logReporter.send({
      type: 'click',
      element: dataset.log,
      elementText: target.textContent?.trim(),
      elementPath: getElementPath(target)
    });
  }
});

// 获取元素路径
function getElementPath(el) {
  const path = [];
  while (el && el !== document.body) {
    let selector = el.tagName.toLowerCase();
    if (el.id) {
      selector += '#' + el.id;
      path.unshift(selector);
      break;
    } else if (el.className) {
      selector += '.' + el.className.split(' ').join('.');
    }
    path.unshift(selector);
    el = el.parentElement;
  }
  return path.join(' > ');
}
```

使用方式非常简单，只需要在 HTML 中添加 `data-log` 属性：

```html
<button data-log="buy-vip">购买VIP</button>
```

> 💡 **建议**：重要业务用手动埋点（可以附带更多业务参数），通用按钮用自动采集（省时省力）。

使用方式：

```html
<button data-log="buy-vip">购买VIP</button>
```

### 4. 曝光事件采集

曝光事件是很多场景下的核心指标：广告的展示次数、推荐内容的曝光、关键区域的可见性等。但"用户看到"不等于"用户看到了"，我们需要用 `IntersectionObserver` API 来判断。

这个 API 非常强大，可以**异步观察元素与视口的交叉状态**，而且性能很好，不会引起重排。

```javascript
class ExposureTracker {
  constructor() {
    this.observer = new IntersectionObserver(
      this.handleIntersection.bind(this),
      {
        threshold: [0.5],  // 50% 可见时触发
        rootMargin: '0px'
      }
    );
    this.exposedElements = new Set();
  }

  // 监听元素
  observe(element, name) {
    this.observer.observe(element);
    this.exposedElements.add(name);
  }

  // IntersectionObserver 回调
  handleIntersection(entries) {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const name = entry.target.dataset.log;
        if (name && this.exposedElements.has(name)) {
          logReporter.send({
            type: 'exposure',
            element: name,
            timestamp: Date.now()
          });
          // 只曝光一次
          this.exposedElements.delete(name);
          this.observer.unobserve(entry.target);
        }
      }
    });
  }
}

// 使用
const tracker = new ExposureTracker();
document.querySelectorAll('[data-exposure]').forEach(el => {
  tracker.observe(el, el.dataset.exposure);
});
```

使用方式：

```html
<div data-exposure="banner-top">这是顶部横幅</div>
```

> 💡 **小技巧**：如果你想知道用户看了多久，可以记录 `entry.time`（开始交叉的时间），然后在离开时计算差值。

### 5. 性能数据采集

页面性能直接影响用户体验。通过 `performance.timing` API，我们可以获取各种性能指标：

- **loadTime**：页面完全加载时间
- **domReady**：DOM 解析完成时间
- **firstPaint**：首次绘制时间
- **TTFB (Time To First Byte)**：首字节接收时间，反映服务器响应速度

```javascript
// 页面性能
window.addEventListener('load', () => {
  setTimeout(() => {
    const perfData = performance.timing;
    const loadTime = perfData.loadEventEnd - perfData.navigationStart;
    const domReady = perfData.domContentLoadedEventEnd - perfData.navigationStart;
    const firstPaint = performance.getEntriesByType('paint')[0]?.startTime;

    logReporter.send({
      type: 'performance',
      metrics: {
        loadTime,
        domReady,
        firstPaint,
       TTFB: perfData.responseStart - perfData.requestStart
      }
    });
  }, 0);
});
```

> ⚠️ 注意：为什么要用 `setTimeout(() => {}, 0)`？因为 `load` 事件触发时，部分资源可能还在加载中，用 `setTimeout` 可以确保拿到完整的 timing 数据。

### 6. 错误采集

**JavaScript 运行时错误**：

```javascript
window.addEventListener('error', (e) => {
  logReporter.send({
    type: 'error',
    subType: 'javascript',
    message: e.message,
    filename: e.filename,
    lineno: e.lineno,
    colno: e.colno,
    stack: e.error?.stack
  });
});
```

**Promise 未捕获错误**（很容易被忽略）：

```javascript
window.addEventListener('unhandledrejection', (e) => {
  logReporter.send({
    type: 'error',
    subType: 'unhandledrejection',
    message: e.reason?.message || String(e.reason),
    stack: e.reason?.stack
  });
});
```

**资源加载失败**（图片、脚本、样式表等）：

```javascript
window.addEventListener('error', (e) => {
  if (e.target !== window) {
    logReporter.send({
      type: 'error',
      subType: 'resource',
      url: e.target.src || e.target.href,
      tagName: e.target.tagName,
      timestamp: Date.now()
    });
  }
}, true);
```

**栈溢出检测**（递归死循环）：

```javascript
(function() {
  const MAX_STACK_DEPTH = 50;
  let stackDepth = 0;

  const originalError = Error;
  window.Error = function(...args) {
    stackDepth++;
    if (stackDepth > MAX_STACK_DEPTH) {
      logReporter.send({
        type: 'error',
        subType: 'stackoverflow',
        message: 'Maximum call stack size exceeded',
        stackDepth
      });
    }
    return new originalError(...args);
  };
})();
```

> 💡 **重要**：错误采集的 `stack` 字段对于快速定位问题至关重要，一定要想办法获取到。

### 7. Web Vitals 采集

Google 的 Web Vitals 是衡量用户体验的核心指标，比我们自己定义的性能指标更权威，也更有参考价值。

**Web Vitals 包括：**

- **LCP (Largest Contentful Paint)**：最大内容绘制，衡量加载性能。好的体验 < 2.5秒
- **FID (First Input Delay)**：首次输入延迟，衡量交互性。好的体验 < 100毫秒
- **CLS (Cumulative Layout Shift)**：累积布局偏移，衡量页面稳定性。好的体验 < 0.1
- **INP (Interaction to Next Paint)**：交互到下次绘制，衡量整体响应性。好的体验 < 200毫秒

```javascript
// 使用 web-vitals 库
import { onCLS, onFID, onLCP, onINP } from 'web-vitals';

function sendToAnalytics({ name, value, id }) {
  logReporter.send({
    type: 'web_vitals',
    metric: name,
    value: Math.round(name === 'CLS' ? value * 1000 : value),
    id: id  // 用于关联同一会话的指标
  });
}

// 各指标上报
onCLS(sendToAnalytics);
onFID(sendToAnalytics);
onLCP(sendToAnalytics);
onINP(sendToAnalytics);
```

> 💡 **注意**：Web Vitals 需要在生产环境采集，因为开发和生产环境的性能差异很大。建议用 `import()` 动态导入，避免影响首屏加载。

### 8. Console 错误捕获

```javascript
// 劫持 console.error
const originalConsoleError = console.error;
console.error = function(...args) {
  logReporter.send({
    type: 'console',
    level: 'error',
    message: args.map(arg =>
      typeof arg === 'object' ? JSON.stringify(arg) : String(arg)
    ).join(' '),
    timestamp: Date.now()
  });
  originalConsoleError.apply(console, args);
};

// 劫持 console.warn
const originalConsoleWarn = console.warn;
console.warn = function(...args) {
  logReporter.send({
    type: 'console',
    level: 'warn',
    message: args.map(arg =>
      typeof arg === 'object' ? JSON.stringify(arg) : String(arg)
    ).join(' '),
    timestamp: Date.now()
  });
  originalConsoleWarn.apply(console, args);
};
```

### 3. API 请求错误拦截

```javascript
// 拦截 fetch 错误
const originalFetch = window.fetch;
window.fetch = async function(...args) {
  const startTime = Date.now();
  try {
    const response = await originalFetch.apply(this, args);

    if (!response.ok) {
      logReporter.send({
        type: 'api',
        subType: 'http_error',
        url: response.url,
        method: args[0]?.method || 'GET',
        status: response.status,
        statusText: response.statusText,
        duration: Date.now() - startTime
      });
    }

    return response;
  } catch (error) {
    logReporter.send({
      type: 'api',
      subType: 'network_error',
      url: args[0]?.url || args[0],
      method: args[0]?.method || 'GET',
      error: error.message,
      duration: Date.now() - startTime
    });
    throw error;
  }
};

// 拦截 XMLHttpRequest 错误
const originalXHROpen = XMLHttpRequest.prototype.open;
const originalXHRSend = XMLHttpRequest.prototype.send;

XMLHttpRequest.prototype.open = function(method, url) {
  this._logData = { method, url, startTime: Date.now() };
  originalXHROpen.apply(this, arguments);
};

XMLHttpRequest.prototype.send = function() {
  this.addEventListener('load', () => {
    if (!this.responseURL.startsWith('http')) return;

    if (this.status >= 400) {
      logReporter.send({
        type: 'api',
        subType: 'xhr_error',
        url: this._logData.url,
        method: this._logData.method,
        status: this.status,
        duration: Date.now() - this._logData.startTime
      });
    }
  });

  this.addEventListener('error', () => {
    logReporter.send({
      type: 'api',
      subType: 'xhr_error',
      url: this._logData.url,
      method: this._logData.method,
      error: 'Network Error',
      duration: Date.now() - this._logData.startTime
    });
  });

  originalXHRSend.apply(this, arguments);
};
```

### 4. React 错误边界

```javascript
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    logReporter.send({
      type: 'error',
      subType: 'react_boundary',
      message: error.message,
      stack: error.stack,
      componentStack: errorInfo.componentStack,
      timestamp: Date.now()
    });
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || <h1>出错了</h1>;
    }
    return this.props.children;
  }
}

// 使用
<ErrorBoundary>
  <MyComponent />
</ErrorBoundary>
```

### 5. 长任务监控

```javascript
// 监控长任务（阻塞主线程超过 50ms 的任务）
if ('PerformanceObserver' in window) {
  const longTaskObserver = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      logReporter.send({
        type: 'performance',
        subType: 'long_task',
        duration: entry.duration,
        startTime: entry.startTime,
        timestamp: Date.now()
      });
    }
  });

  longTaskObserver.observe({ type: 'longtask', buffered: true });
}
```

### 6. 内存泄漏检测

```javascript
// 定期检查内存使用情况（仅 Chrome 有效）
if (performance.memory) {
  setInterval(() => {
    const memory = performance.memory;
    logReporter.send({
      type: 'performance',
      subType: 'memory',
      jsHeapSizeLimit: memory.jsHeapSizeLimit,
      totalJSHeapSize: memory.totalJSHeapSize,
      usedJSHeapSize: memory.usedJSHeapSize,
      usagePercent: (memory.usedJSHeapSize / memory.jsHeapSizeLimit) * 100,
      timestamp: Date.now()
    });
  }, 60000);  // 每分钟检查一次
}
```

---

## 数据上报策略

数据采集只是第一步，如何高效、可靠地把数据发送到服务端同样重要。这一步没做好，可能会影响页面性能，甚至丢失重要数据。

### 1. 批量上报

这是最基础的优化。如果每次用户点击都发一个 HTTP 请求，第一用户体验会变差（网络请求会占用资源），第二服务端压力也会很大。

所以我们改成**批量上报**：先把数据存到队列里，积累一定数量（比如 10 条）或者超过一定时间（比如 5 秒）后，再一次性发送。

```javascript
class BatchReporter {
  constructor(options = {}) {
    this.maxQueueSize = options.maxQueueSize || 10;
    this.flushInterval = options.flushInterval || 5000;
    this.queue = [];

    // 定时批量发送
    this.timer = setInterval(() => this.flush(), this.flushInterval);
  }

  add(data) {
    this.queue.push(data);

    if (this.queue.length >= this.maxQueueSize) {
      this.flush();
    }
  }

  flush() {
    if (this.queue.length === 0) return;

    const batch = [...this.queue];
    this.queue = [];

    logReporter.sendToServer({
      type: 'batch',
      data: batch
    });
  }

  destroy() {
    clearInterval(this.timer);
    this.flush();
  }
}
```

### 2. 离线缓存

除了批量上报，还要考虑网络不稳定的情况。用户可能在地铁里、电梯中，这时候网络可能时好时坏。如果网络断了就直接丢弃数据，可能会丢失重要信息。

所以我们加了**离线缓存**：检测到网络断开时，先把数据存到 localStorage，等网络恢复后再发送。这就像一个"数据蓄水池"，确保不会因为网络问题丢失数据。

```javascript
class OfflineReporter {
  constructor() {
    this.storageKey = 'log_offline_queue';
    this.online = navigator.onLine;

    window.addEventListener('online', () => this.sync());
    window.addEventListener('offline', () => this.save());
  }

  add(data) {
    if (this.online) {
      logReporter.sendToServer(data);
    } else {
      this.save([...this.getQueue(), data]);
    }
  }

  getQueue() {
    try {
      return JSON.parse(localStorage.getItem(this.storageKey) || '[]');
    } catch {
      return [];
    }
  }

  save(queue) {
    localStorage.setItem(this.storageKey, JSON.stringify(queue));
  }

  async sync() {
    const queue = this.getQueue();
    if (queue.length === 0) return;

    for (const data of queue) {
      await logReporter.sendToServer(data);
    }

    localStorage.removeItem(this.storageKey);
  }
}
```

---

## 隐私合规

最后但最重要的一点：数据采集必须在合法合规的前提下进行。随着 GDPR、CCPA 等隐私法规的实施，我们在采集用户数据时必须谨慎。

> ⚠️ **血的教训**：我之前有同事因为没有做好隐私合规，被用户投诉到工信部，最后公司被罚款。所以这块一定不能马虎！

### 1. 用户授权

```javascript
// 获取位置需要授权
async function getLocation() {
  if (!navigator.geolocation) return null;

  return new Promise((resolve) => {
    navigator.geolocation.getCurrentPosition(
      position => resolve({
        lat: position.coords.latitude,
        lng: position.coords.longitude
      }),
      () => resolve(null),
      { enableHighAccuracy: false, timeout: 3000 }
    );
  });
}

// 使用前检查是否已授权
async function reportWithLocation(data) {
  const location = await getLocation();
  if (location) {
    logReporter.send({ ...data, location });
  }
}
```

### 2. 数据脱敏

```javascript
function sanitizeData(data) {
  const sensitiveFields = ['password', 'token', 'creditCard', 'phone', 'idCard'];

  return JSON.parse(
    JSON.stringify(data),
    (key, value) => {
      if (sensitiveFields.some(field => key.toLowerCase().includes(field))) {
        return '***';
      }
      return value;
    }
  );
}
```

### 3. 遵守法规

- 遵循 GDPR、CCPA 等隐私法规
- 提供隐私政策说明
- 提供用户删除数据的选项

---

## 其他值得采集的数据

除了上面提到的，还有一些值得关注的日志类型：

### 9. 用户轨迹追踪

```javascript
// 记录用户在页面的完整操作轨迹
class UserTrail {
  constructor(maxLength = 50) {
    this.trail = [];
    this.maxLength = maxLength;
  }

  add(action, data = {}) {
    this.trail.push({
      action,
      data,
      timestamp: Date.now(),
      url: window.location.href
    });

    if (this.trail.length > this.maxLength) {
      this.trail.shift();
    }
  }

  // 用户离开时上报
  report() {
    if (this.trail.length > 0) {
      logReporter.send({
        type: 'user_trail',
        trail: this.trail
      });
      this.trail = [];
    }
  }
}

const userTrail = new UserTrail();

// 记录关键操作
document.querySelector('.btn-buy')?.addEventListener('click', () => {
  userTrail.add('click_buy');
});

document.querySelector('.btn-register')?.addEventListener('click', () => {
  userTrail.add('click_register');
});

// 页面离开时上报
window.addEventListener('beforeunload', () => {
  userTrail.report();
});
```

### 10. 路由变化追踪（SPA）

```javascript
// 监听 hash 变化
window.addEventListener('hashchange', () => {
  logReporter.send({
    type: 'route_change',
    from: location.hash,
    to: location.hash
  });
});

// 监听 popstate
window.addEventListener('popstate', () => {
  logReporter.send({
    type: 'route_change',
    method: 'popstate',
    path: location.pathname
  });
});
```

### 11. 页面可见性变化

```javascript
// 用户切走/切回页面
document.addEventListener('visibilitychange', () => {
  logReporter.send({
    type: 'visibility_change',
    state: document.visibilityState,
    hidden: document.hidden,
    timestamp: Date.now()
  });
});
```

### 10. 表单交互追踪

```javascript
// 记录表单填写进度
document.querySelectorAll('form').forEach(form => {
  const fields = Array.from(form.elements).map(el => el.name);
  let filledFields = new Set();

  form.addEventListener('input', (e) => {
    if (e.target.name) {
      filledFields.add(e.target.name);

      logReporter.send({
        type: 'form_progress',
        form: form.action || form.id,
        progress: (filledFields.size / fields.length) * 100,
        fields: Array.from(filledFields),
        timestamp: Date.now()
      });
    }
  });

  form.addEventListener('submit', () => {
    logReporter.send({
      type: 'form_submit',
      form: form.action || form.id,
      totalFields: fields.length,
      filledFields: filledFields.size,
      timestamp: Date.now()
    });
  });
});
```

### 11. 页面卡顿检测

```javascript
// 使用 requestAnimationFrame 检测帧率
let lastTime = performance.now();
let frameCount = 0;
let fps = 60;

function measureFPS() {
  const currentTime = performance.now();
  frameCount++;

  if (currentTime - lastTime >= 1000) {
    fps = Math.round((frameCount * 1000) / (currentTime - lastTime));

    // FPS 过低时上报
    if (fps < 30) {
      logReporter.send({
        type: 'performance',
        subType: 'low_fps',
        fps,
        timestamp: Date.now()
      });
    }

    frameCount = 0;
    lastTime = currentTime;
  }

  requestAnimationFrame(measureFPS);
}

requestAnimationFrame(measureFPS);
```

### 12. 用户登录状态追踪

```javascript
// 监听登录状态变化
function trackAuthState() {
  const token = localStorage.getItem('token');
  const userId = localStorage.getItem('user_id');

  logReporter.send({
    type: 'auth_state',
    isLoggedIn: !!token,
    userId: userId || null,
    timestamp: Date.now()
  });
}

// 初始状态
trackAuthState();

// 登录成功
window.addEventListener('login-success', () => {
  trackAuthState();
});

// 登出
window.addEventListener('logout', () => {
  trackAuthState();
});
```

---

## 最佳实践总结

做了这么多，最后总结一下我认为最重要的几点经验：

1. **按需采集** - 只采集必要的数据，避免过度收集。数据越多，存储成本越高，分析难度也越大
2. **命名规范** - 事件名称清晰统一，建议用 `功能_动作` 的格式，如 `click_buy`、`exposure_banner`，方便后续分析和维护
3. **分层管理** - 把基础 SDK（通用能力）和业务埋点（具体事件）分开，这样 SDK 可以复用，埋点也更容易维护
4. **性能优先** - 使用 Image 或 Beacon API 发送日志，不阻塞主线程，不影响用户体验
5. **容错处理** - 离线缓存、网络重试、批量上报，确保数据不丢失
6. **隐私合规** - 脱敏处理、用户授权、法规遵循，这是一条红线，绝对不能碰

---

日志上报是一个看起来简单但实际需要考虑很多细节的系统。从采集、传输、存储到分析，每个环节都有优化空间。

我们团队从最初的"随便记录一下"，到现在的"完整的上报系统"，踩了无数的坑。希望这篇文章能帮你少走弯路。

如果有任何问题，欢迎在评论区讨论。我们下期再见！
