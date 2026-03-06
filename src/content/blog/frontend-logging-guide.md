---
title: '前端日志规范：让日志真正发挥作用'
description: '前端日志系统设计：日志规范、收集、分析、监控告警完整指南'
pubDate: '2024-01-22'
tags: ['软技能']
---

# 前端日志规范：让日志真正发挥作用

## 场景引入

用户反馈："页面打不开！"
你："能复现吗？什么浏览器？"
用户："不知道..."
你打开控制台，一堆undefined报错，不知道从哪来...
你排查了3小时，最后发现是某个CDN资源加载失败了...

如果有一套完善的日志系统，上述问题只需要1分钟就能定位。**前端日志**不是console.log，而是完整的可观测性方案。

---

## 一、日志基础

### 1.1 日志级别

```javascript
// 日志级别定义
const LogLevel = {
  DEBUG: 0,   // 调试信息，开发环境
  INFO: 1,    // 一般信息
  WARN: 2,    // 警告
  ERROR: 3,   // 错误
  FATAL: 4    // 致命错误
};

// 级别使用场景
console.debug('变量值:', data);      // 开发调试
console.info('用户登录成功');        // 业务记录
console.warn('API响应慢', url);      // 性能警告
console.error('请求失败', error);    // 错误信息
```

### 1.2 结构化日志

```javascript
// ❌ 不推荐：字符串拼接
console.log('用户' + userId + '在' + time + '访问了' + url);

// ✅ 推荐：结构化日志
console.log(JSON.stringify({
  level: 'info',
  event: 'page_view',
  userId: '1001',
  page: '/products/123',
  timestamp: new Date().toISOString(),
  ua: navigator.userAgent,
  url: window.location.href
}));

// 输出格式
{
  "level": "info",
  "event": "page_view",
  "userId": "1001",
  "page": "/products/123",
  "timestamp": "2024-01-22T10:30:00.000Z",
  "ua": "Mozilla/5.0...",
  "url": "https://example.com/products/123"
}
```

---

## 二、日志收集系统

### 2.1 基础日志SDK

```javascript
// logger.js - 日志SDK
class Logger {
  constructor(config) {
    this.endpoint = config.endpoint;
    this.appId = config.appId;
    this.env = config.env;
    this.level = config.level || 'info';
    this.queue = [];
    this.maxQueue = 10;
  }

  log(level, event, data = {}) {
    // 过滤低级别日志
    if (this.shouldSkip(level)) return;

    const log = {
      id: this.generateId(),
      timestamp: new Date().      level,
      event,
      apptoISOString(),
Id: this.appId,
      env: this.env,
      data: {
        ...data,
        // 自动收集基础信息
        url: window.location.href,
        ua: navigator.userAgent,
        screen: `${window.innerWidth}x${window.innerHeight}`,
        referrer: document.referrer
      }
    };

    // 本地开发打印
    if (this.env === 'development') {
      console.log(`[${level.toUpperCase()}] ${event}`, log);
    }

    // 加入队列
    this.queue.push(log);
    if (this.queue.length >= this.maxQueue) {
      this.flush();
    }
  }

  shouldSkip(level) {
    const levels = ['debug', 'info', 'warn', 'error', 'fatal'];
    const currentLevel = levels.indexOf(this.level);
    const msgLevel = levels.indexOf(level);
    return msgLevel < currentLevel;
  }

  async flush() {
    if (this.queue.length === 0) return;

    const logs = [...this.queue];
    this.queue = [];

    try {
      await fetch(this.endpoint, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ logs }),
        keepalive: true
      });
    } catch (error) {
      // 失败时存入localStorage
      this.persistToStorage(logs);
    }
  }

  persistToStorage(logs) {
    const existing = JSON.parse(localStorage.getItem('pending_logs') || '[]');
    const updated = [...existing, ...logs].slice(-100); // 最多存100条
    localStorage.setItem('pending_logs', JSON.stringify(updated));
  }

  generateId() {
    return `${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
  }

  // 便捷方法
  debug(event, data) { this.log('debug', event, data); }
  info(event, data) { this.log('info', event, data); }
  warn(event, data) { this.log('warn', event, data); }
  error(event, data) { this.log('error', event, data); }
  fatal(event, data) { this.log('fatal', event, data); }
}

// 初始化
window.logger = new Logger({
  endpoint: '/api/logs',
  appId: 'my-app',
  env: process.env.NODE_ENV
});
```

### 2.2 页面访问日志

```javascript
// page-logger.js
class PageLogger {
  constructor(logger) {
    this.logger = logger;
    this.init();
  }

  init() {
    // 页面加载
    this.logger.info('page_view', {
      page: window.location.pathname,
      title: document.title,
      loadTime: performance.timing.loadEventEnd - performance.timing.navigationStart
    });

    // PV统计
    this.logger.info('page_pv', {
      referrer: document.referrer
    });

    // 路由变化（单页应用）
    this.trackRouterChange();

    // 页面卸载
    this.trackPageUnload();
  }

  trackRouterChange() {
    // 监听popstate
    window.addEventListener('popstate', () => {
      this.logger.info('route_change', {
        from: window.location.pathname
      });
    });

    // 如果有SPA框架的router，调用此方法
    // history.pushState = function() {
    //   originalPushState.apply(this, arguments);
    //   this.logger.info('route_change', { to: arguments[2] });
    // };
  }

  trackPageUnload() {
    window.addEventListener('beforeunload', () => {
      const perfData = performance.getEntriesByType('navigation')[0];
      this.logger.info('page_exit', {
        duration: Date.now() - perfData.startTime,
        type: perfData.type
      });
    });
  }
}
```

### 2.3 错误收集

```javascript
// error-logger.js
class ErrorLogger {
  constructor(logger) {
    this.logger = logger;
    this.init();
  }

  init() {
    // JS运行时错误
    window.addEventListener('error', (event) => {
      this.logger.error('js_error', {
        message: event.message,
        filename: event.filename,
        lineno: event.lineno,
        colno: event.colno,
        stack: event.error?.stack
      });
    });

    // Promise未捕获错误
    window.addEventListener('unhandledrejection', (event) => {
      this.logger.error('unhandled_rejection', {
        reason: event.reason?.message || event.reason,
        stack: event.reason?.stack
      });
    });

    // 资源加载失败
    window.addEventListener('error', (event) => {
      if (event.target !== window) {
        this.logger.warn('resource_error', {
          src: event.target.src || event.target.href,
          tag: event.target.tagName
        });
      }
    }, true);

    // Vue/React错误边界
    this.setupFrameworkError();
  }

  setupFrameworkError() {
    // Vue错误处理
    if (window.Vue) {
      Vue.config.errorHandler = (err, vm, info) => {
        this.logger.error('vue_error', {
          message: err.message,
          stack: err.stack,
          info
        });
      };
    }

    // React错误边界
    // class ErrorBoundary extends React.Component {
    //   componentDidCatch(error, info) {
    //     this.logger.error('react_error', {
    //       message: error.message,
    //       stack: error.stack,
    //       info
    //     });
    //   }
    // }
  }
}
```

---

## 三、性能日志

### 3.1 性能指标收集

```javascript
// performance-logger.js
class PerformanceLogger {
  constructor(logger) {
    this.logger = logger;
    this.init();
  }

  init() {
    // 页面加载完成
    window.addEventListener('load', () => {
      this.logCoreWebVitals();
      this.logNavigationTiming();
    });
  }

  logCoreWebVitals() {
    // LCP - 最大内容绘制
    new PerformanceObserver((list) => {
      const entries = list.getEntries();
      const lastEntry = entries[entries.length - 1];
      this.logger.info('lcp', { value: lastEntry.renderTime });
    }).observe({ type: 'largest-contentful-paint', buffered: true });

    // FID - 首次输入延迟
    new PerformanceObserver((list) => {
      const entries = list.getEntries();
      const firstEntry = entries[0];
      this.logger.info('fid', { value: firstEntry.processingTime - firstEntry.startTime });
    }).observe({ type: 'first-input', buffered: true });

    // CLS - 累积布局偏移
    let clsValue = 0;
    new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        if (!entry.hadRecentInput) {
          clsValue += entry.value;
        }
      }
      this.logger.info('cls', { value: clsValue });
    }).observe({ type: 'layout-shift', buffered: true });
  }

  logNavigationTiming() {
    const [nav] = performance.getEntriesByType('navigation');
    this.logger.info('navigation_timing', {
      dns: nav.domainLookupEnd - nav.domainLookupStart,
      tcp: nav.connectEnd - nav.connectStart,
      ssl: nav.secureConnectionStart > 0 
        ? nav.connectEnd - nav.secureConnectionStart : 0,
      ttfb: nav.responseStart - nav.requestStart,
      download: nav.responseEnd - nav.responseStart,
      total: nav.loadEventEnd - nav.startTime
    });
  }
}
```

### 3.2 API请求日志

```javascript
// api-logger.js - 拦截fetch和XMLHttpRequest
class APILogger {
  constructor(logger) {
    this.logger = logger;
    this.init();
  }

  init() {
    this.hookFetch();
    this.hookXHR();
  }

  hookFetch() {
    const originalFetch = window.fetch;
    window.fetch = async (...args) => {
      const [url, options] = args;
      const startTime = Date.now();
      
      try {
        const response = await originalFetch(...args);
        const duration = Date.now() - startTime;
        
        this.logger.info('api_request', {
          method: options?.method || 'GET',
          url: url.toString(),
          status: response.status,
          duration,
          ok: response.ok
        });
        
        return response;
      } catch (error) {
        this.logger.error('api_error', {
          method: options?.method || 'GET',
          url: url.toString(),
          error: error.message,
          duration: Date.now() - startTime
        });
        throw error;
      }
    };
  }

  hookXHR() {
    const originalOpen = XMLHttpRequest.prototype.open;
    const originalSend = XMLHttpRequest.prototype.send;
    
    XMLHttpRequest.prototype.open = function(method, url) {
      this._log = { method, url, startTime: Date.now() };
      originalOpen.apply(this, arguments);
    };
    
    XMLHttpRequest.prototype.send = function(body) {
      this.addEventListener('load', () => {
        const duration = Date.now() - this._log.startTime;
        this.logger.info('api_request', {
          method: this._log.method,
          url: this._log.url,
          status: this.status,
          duration,
          ok: this.status >= 200 && this.status < 300
        });
      });
      
      originalSend.apply(this, arguments);
    };
  }
}
```

---

## 四、Sentry集成

### 4.1 Sentry基础配置

```javascript
// sentry.js
import * as Sentry from '@sentry/browser';

Sentry.init({
  dsn: 'YOUR_SENTRY_DSN',
  environment: process.env.NODE_ENV,
  release: 'my-app@1.0.0',
  
  // 采样率（生产环境可以降低）
  sampleRate: 1.0,
  
  // 过滤事件
  beforeSend(event) {
    // 过滤敏感信息
    if (event.request?.cookies) {
      delete event.request.cookies;
    }
    return event;
  },
  
  // 自定义标签
  tags: {
    app_version: '1.0.0'
  },
  
  // 用户信息
  initialScope: {
    user: {
      id: getCurrentUserId(),
      email: getCurrentUserEmail()
    }
  }
});

// 捕获错误
try {
  riskyOperation();
} catch (error) {
  Sentry.captureException(error);
}

// 手动上报
Sentry.captureMessage('Something went wrong', 'warning');
```

### 4.2 性能监控

```javascript
// 启用性能监控
Sentry.init({
  tracesSampleRate: 0.1, // 10%采样
  integrations: [
    new Sentry.BrowserTracing({
      // 路由追踪
      routingInstrumentation: Sentry.reactRouterV6Instrumentation(
        ReactDOM.render,
        Router,
        rootDomElement
      )
    })
  ]
});

// 自定义事务
async function myOperation() {
  const transaction = Sentry.startTransaction({
    op: 'task',
    name: 'my-operation'
  });
  
  try {
    await doWork();
    transaction.setStatus('ok');
  } catch (e) {
    transaction.setStatus('internal_error');
    throw e;
  } finally {
    transaction.finish();
  }
}
```

---

## 五、日志分析

### 5.1 日志面板设计

```
┌─────────────────────────────────────────────────────────┐
│                    日志分析面板                            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [时间选择] [环境筛选] [关键词搜索] [日志级别]            │
│                                                         │
│  ┌──────────────────────────────────────────────────┐ │
│  │ 错误趋势图                                        │ │
│  │ █                                               │ │
│  │ █ █ █     █ █                                   │ │
│  │ █ █ █ █ █ █ █ █ █ █ 10:00 - 12:00              │ │
│  └──────────────────────────────────────────────────┘ │
│                                                         │
│  ┌──────────────────────────────────────────────────┐ │
│  │ 错误列表                                          │ │
│  │ ───────────────────────────────────────────────  │ │
│  │ 时间    │ 级别 │ 事件        │ 数量 │ 用户      │ │
│  │ ───────────────────────────────────────────────  │ │
│  │ 10:30   │ ERROR│ js_error    │  5   │ user_001  │ │
│  │ 10:28   │ WARN │ api_slow    │ 12   │ -         │ │
│  │ 10:25   │ INFO │ page_view   │ 100  │ -         │ │
│  └──────────────────────────────────────────────────┘ │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 5.2 告警规则

```yaml
# 告警配置示例
rules:
  # 错误率告警
  - name: error-rate
    condition: error_count / total_request > 0.05
    window: 5m
    level: critical
    message: "错误率超过5%"
    
  # 慢请求告警
  - name: slow-request
    condition: p95_latency > 2000
    window: 5m
    level: warning
    message: "P95响应时间超过2秒"
    
  # JS错误告警
  - name: js-error
    condition: js_error_count > 10
    window: 1m
    level: critical
    message: "JS错误数量激增"
```

---

## 总结

| 模块 | 内容 |
|------|------|
| **日志SDK** | 结构化、队列、持久化 |
| **页面日志** | PV、UV、路由变化 |
| **错误日志** | JS错误、资源错误 |
| **性能日志** | Core Web Vitals、API耗时 |
| **监控工具** | Sentry集成 |
| **分析告警** | 趋势分析、自动告警 |

**我的思考：**

前端日志系统看似简单，但要做好很难：

1. **数据质量** - 结构化、规范化的日志才有分析价值
2. **采样平衡** - 太高影响性能，太低可能漏掉问题
3. **隐私合规** - 用户信息要脱敏，遵守GDPR等法规
4. **成本控制** - 日志量大了存储成本很高

建议：**先从Sentry开始，它是免费开源的，基本能满足中小项目需求**。

---

## 扩展阅读

- [Chrome DevTools完全指南](/blog/chrome-devtools-complete-guide)
- [前端内存泄漏排查](/blog/memory-leak-debugging)
- [性能优化实战](/blog/performance-optimization-guide)

---

**有问题评论区见，点赞 👍 支持**