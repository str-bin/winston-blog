---
title: 'CSP 内容安全策略完全指南'
description: '深入理解 Content Security Policy (CSP) 如何防止 XSS 和数据注入攻击，构建安全的 Web 应用'
pubDate: '2024-01-20T00:00:00Z'
tags: ['安全']
---

# CSP 内容安全策略完全指南

内容安全策略（Content Security Policy，CSP）是一种额外的安全层，用于检测并削弱某些特定类型的攻击，包括跨站脚本（XSS）和数据注入攻击等。CSP 是一种白名单机制，开发者可以明确告诉浏览器哪些外部资源可以加载和执行。

## 为什么需要 CSP？

传统的 Web 安全依赖于同源策略（Same-Origin Policy），但这远远不够。攻击者可以通过多种方式注入恶意代码：

- 反射型 XSS：恶意链接诱导用户点击
- 存储型 XSS：恶意代码存储在服务器端
- DOM 操作：利用 JavaScript 动态修改页面

CSP 的核心理念是**纵深防御**：即使 XSS 漏洞存在，攻击者也无法加载外部脚本或执行任意代码。

## CSP 基础语法

### 基本配置

CSP 通过 HTTP 响应头或 `<meta>` 标签进行配置：

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'
```

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' https://cdn.example.com;">
```

### 指令详解

| 指令 | 说明 | 示例 |
|------|------|------|
| default-src | 默认加载策略 | `default-src 'self'` |
| script-src | JavaScript 来源 | `script-src 'self' https://cdn.example.com` |
| style-src | CSS 样式来源 | `style-src 'self' 'unsafe-inline'` |
| img-src | 图片来源 | `img-src * data:` |
| connect-src | Ajax、WebSocket | `connect-src 'self' https://api.example.com` |
| font-src | 字体来源 | `font-src 'self' https://fonts.example.com` |
| frame-src | iframe 来源 | `frame-src 'none'` |
| report-uri | 违规报告地址 | `report-uri /csp-report` |

### 源地址语法

```nginx
# 允许同源
Content-Security-Policy: script-src 'self'

# 允许任意来源
Content-Security-Policy: script-src *

# 允许 HTTPS
Content-Security-Policy: script-src https:

# 允许 data: URI
Content-Security-Policy: img-src data:

# 允许内联脚本（不推荐）
Content-Security-Policy: script-src 'unsafe-inline'

# 允许 eval（极不推荐）
Content-Security-Policy: script-src 'unsafe-eval'

# 允许 none（完全禁止）
Content-Security-Policy: frame-src 'none'
```

## CSP 实战配置

### 基础安全配置

```nginx
# nginx.conf
add_header Content-Security-Policy "
    default-src 'self';
    script-src 'self';
    style-src 'self' 'unsafe-inline';
    img-src 'self' data: https:;
    font-src 'self' https://fonts.gstatic.com;
    connect-src 'self' https://api.example.com;
    frame-ancestors 'none';
    base-uri 'self';
    form-action 'self';
" always;
```

### 生产环境推荐配置

```nginx
add_header Content-Security-Policy "
    default-src 'none';
    base-uri 'self';
    connect-src 'self' https://api.yourdomain.com;
    font-src 'self' https://fonts.gstatic.com;
    img-src 'self' data: https://yourdomain.com https://cdn.yourdomain.com;
    script-src 'self' https://cdn.yourdomain.com;
    style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
    frame-ancestors 'none';
    form-action 'self';
    upgrade-insecure-requests;
" always;
```

### 使用 nonce 允许内联脚本

```javascript
// 服务器端生成 nonce
const crypto = require('crypto');
const nonce = crypto.randomBytes(16).toString('base64');

// 设置 CSP 头
res.setHeader('Content-Security-Policy', 
    `script-src 'nonce-${nonce}' 'strict-dynamic'`
);

// 在 HTML 中使用 nonce
const html = `
<script nonce="${nonce}">
    console.log('This script is allowed');
</script>
`;
```

## CSP 与现代前端框架

### React 中配置 CSP

```javascript
// React 应用的 CSP 配置
// 在 index.html 的 head 中添加
<head>
    <meta http-equiv="Content-Security-Policy" 
          content="default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline';">
</head>

// 或者在服务器端配置
// Express
app.use((req, res, next) => {
    res.setHeader('Content-Security-Policy', "script-src 'self' 'unsafe-inline' 'unsafe-eval'");
    next();
});
```

### Next.js 中的 CSP

```javascript
// next.config.js
module.exports = {
    async headers() {
        return [
            {
                source: '/(.*)',
                headers: [
                    {
                        key: 'Content-Security-Policy',
                        value: "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' 'strict-dynamic'; style-src 'self' 'unsafe-inline';"
                    }
                ]
            }
        ];
    }
};
```

## CSP 报告与监控

### 启用违规报告

```http
Content-Security-Policy: 
    default-src 'self';
    report-uri /csp-report;
    report-to csp-endpoint;
```

```javascript
// 服务器端接收报告
app.post('/csp-report', express.json(), (req, res) => {
    const report = req.body;
    console.log('CSP Violation:', report['csp-report']);
    
    // 存储报告用于分析
    saveCSPReport(report);
    
    res.status(204).end();
});
```

### 前端监听报告

```javascript
// 使用 Reporting API
if (window.ReportingObserver) {
    const observer = new ReportingObserver((reports) => {
        reports.forEach(report => {
            console.log('CSP Violation:', report.body);
            // 上报到监控系统
            monitor.report('csp-violation', report.body);
        });
    }, { types: ['csp-violation'] });
    
    observer.observe();
}
```

## CSP 的局限性

### 1. 内联样式问题

```css
/* 不兼容 CSP 的写法 */
<style>
    .dynamic { color: red; }
</style>

/* 兼容写法 - 使用外联样式 */
<link rel="stylesheet" href="styles.css">

/* 或者使用 CSS-in-JS 库 */
```

### 2. 第三方脚本

```javascript
// 问题：第三方分析脚本可能不符合 CSP
<script src="https://analytics.example.com/tracker.js"></script>

// 解决：使用 fetch API 手动加载
function loadThirdPartyScript(url) {
    fetch(url, { mode: 'no-cors' })
        .then(response => response.text())
        .then(script => {
            eval(script); // 需要 'unsafe-eval'
        });
}
```

### 3. 兼容性考虑

```javascript
// 检测 CSP 支持
const hasCSP = () => {
    return 'securitypolicyviolation' in window;
};

// 回退方案
if (!hasCSP()) {
    console.warn('CSP not supported, use alternative protection');
}
```

## 渐进式实施 CSP

### 第一阶段：监控模式

```http
Content-Security-Policy-Report-Only: 
    default-src 'self';
    report-uri /csp-report;
```

使用 `Report-Only` 模式不会阻止违规，只会产生报告。

### 第二阶段：逐步收紧

```javascript
// 逐步添加限制
const policy = [
    "default-src 'self'",
    "script-src 'self' 'unsafe-inline'", // 暂时允许内联
    "style-src 'self' 'unsafe-inline'"
].join('; ');
```

### 第三阶段：完全启用

```http
Content-Security-Policy: 
    default-src 'self';
    script-src 'self';
    style-src 'self';
    img-src 'self' data:;
    connect-src 'self';
    frame-ancestors 'none';
```

## 最佳实践总结

1. **使用 Report-Only 模式开始**：先监控违规情况
2. **设置合理的 default-src**：使用 `'self'` 作为基础
3. **避免使用 unsafe-inline 和 unsafe-eval**：使用 nonce 或 hash 替代
4. **配置 report-uri**：收集违规报告持续优化
5. **使用 frame-ancestors**：防止 Clickjacking 攻击
6. **配置 upgrade-insecure-requests**：自动升级 HTTP 到 HTTPS
7. **测试覆盖**：确保 CSP 配置不影响正常功能

CSP 是 Web 安全的重要组成部分，正确配置可以有效防止 XSS 和数据注入攻击。实施过程中要循序渐进，逐步收紧策略，同时持续监控和优化。
