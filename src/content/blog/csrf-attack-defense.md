---
title: 'CSRF 攻击与防护完全指南'
description: '深入理解跨站请求伪造（CSRF）攻击原理，学习 Token 验证、双重提交 Cookie、SameSite 属性等防护策略'
pubDate: '2024-01-16T00:00:00Z'
tags: ['安全']
---

# CSRF 攻击与防护完全指南

跨站请求伪造（Cross-Site Request Forgery，CSRF）是一种利用用户已登录的身份，在用户不知情的情况下执行非授权操作的攻击方式。

## CSRF 攻击原理

CSRF 攻击的核心是**利用用户已认证的身份**，诱导用户访问恶意页面，浏览器会自动携带 Cookie 向目标站点发起请求。

### 攻击流程

```
1. 用户登录网站A，服务器返回认证 Cookie
2. 用户被诱导访问恶意网站B
3. 恶意网站B中包含向网站A发起请求的代码
4. 浏览器自动携带 Cookie 发起请求
5. 网站A认为是合法请求，执行操作
```

### 攻击示例

```html
<!-- 恶意网站中的攻击代码 -->
<!DOCTYPE html>
<html>
<head>
  <title>诱惑页面</title>
</head>
<body>
  <h1>恭喜您中奖了！</h1>
  
  <!-- 隐藏的表单，自动提交 -->
  <form action="https://bank.com/transfer" method="POST" id="csrf-form">
    <input type="hidden" name="toAccount" value="attacker-account">
    <input type="hidden" name="amount" value="10000">
  </form>
  
  <script>
    // 自动提交表单
    document.getElementById('csrf-form').submit();
  </script>
</body>
</html>

<!-- 或者使用图片标签 -->
<img src="https://bank.com/transfer?toAccount=attacker&amount=10000" width="0" height="0">

<!-- 或者使用 fetch -->
<script>
fetch('https://bank.com/transfer', {
  method: 'POST',
  credentials: 'include',  // 携带 Cookie
  body: new URLSearchParams({
    toAccount: 'attacker-account',
    amount: '10000'
  })
});
</script>
```

## CSRF 攻击类型

### 1. GET 类型

```javascript
// 诱导用户访问恶意链接
const maliciousLink = 'https://example.com/delete?id=123';

// 可以隐藏在图片请求中
const imgHtml = `<img src="${maliciousLink}" style="display:none">`;
```

### 2. POST 类型

```javascript
// 自动提交的表单
const formHtml = `
<form action="https://example.com/change-email" method="POST" id="auto-form">
  <input type="hidden" name="email" value="hacker@evil.com">
</form>
<script>document.getElementById('auto-form').submit()</script>
`;
```

## 防护策略

### 1. CSRF Token

最常用的防护方法，在表单中加入随机生成的 Token。

```javascript
// 服务器端生成 Token
const csrf = require('csurf');
const express = require('express');
const app = express();

// 使用 csurf 中间件
app.use(csrf({ cookie: true }));

// 渲染页面时传递 Token
app.get('/form', (req, res) => {
  res.render('form', { 
    csrfToken: req.csrfToken() 
  });
});
```

```html
<!-- 表单中包含 Token -->
<form action="/submit" method="POST">
  <input type="hidden" name="_csrf" value="<%= csrfToken %>">
  <input type="text" name="content">
  <button type="submit">提交</button>
</form>
```

```javascript
// 前端在 Ajax 请求中添加 Token
fetch('/api/submit', {
  method: 'POST',
  headers: {
    'CSRF-Token': csrfToken  // 自定义头
  },
  body: JSON.stringify({ content: 'test' })
})
.then(res => res.json())
.then(data => console.log(data));
```

### 2. 双重提交 Cookie

```javascript
// 服务器端验证
function validateCsrf(req, res, next) {
  const cookieToken = req.cookies['CSRF-TOKEN'];
  const headerToken = req.headers['x-csrf-token'] || req.body._csrf;
  
  if (!cookieToken || !headerToken) {
    return res.status(403).json({ error: 'CSRF token missing' });
  }
  
  if (cookieToken !== headerToken) {
    return res.status(403).json({ error: 'CSRF token invalid' });
  }
  
  next();
}

// 生成 Token 并设置 Cookie
app.get('/page', (req, res) => {
  const token = crypto.randomBytes(32).toString('hex');
  res.cookie('CSRF-TOKEN', token, { httpOnly: false });
  res.render('page', { token });
});
```

```javascript
// 前端读取 Cookie 并添加到请求头
function getCookie(name) {
  const value = `; ${document.cookie}`;
  const parts = value.split(`; ${name}=`);
  if (parts.length === 2) return parts.pop().split(';').shift();
}

const csrfToken = getCookie('CSRF-TOKEN');

fetch('/api/action', {
  method: 'POST',
  headers: {
    'X-CSRF-TOKEN': csrfToken
  },
  body: JSON.stringify({ data: 'test' })
});
```

### 3. SameSite Cookie

```javascript
// 设置 SameSite 属性
res.cookie('session', sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: 'strict'  // 严格模式：完全禁止跨站发送
  // sameSite: 'lax'   // 宽松模式：导航请求允许
  // sameSite: 'none'  // 允许跨站，但需要 Secure
});
```

### SameSite 模式对比

| 模式 | 描述 | 兼容性 |
|------|------|--------|
| Strict | 完全禁止跨站发送 Cookie | 最安全，但可能影响用户体验 |
| Lax | 允许导航 GET 请求携带 Cookie | 推荐使用 |
| None | 允许跨站发送，需要 Secure | 需要 HTTPS |

```javascript
// 前端检查 SameSite 支持
if ('samesite' in document.cookie) {
  console.log('SameSite 支持可用');
} else {
  console.log('需要其他 CSRF 防护措施');
}
```

### 4. 自定义头验证

```javascript
// 服务器端验证自定义头
app.use((req, res, next) => {
  // API 请求必须包含自定义头
  if (req.path.startsWith('/api/')) {
    const customHeader = req.headers['x-requested-with'];
    if (customHeader !== 'XMLHttpRequest') {
      return res.status(403).json({ error: 'Invalid request' });
    }
  }
  next();
});
```

## 前端框架中的 CSRF 防护

### React

```javascript
// React Axios 配置
import axios from 'axios';

axios.defaults.xsrfCookieName = 'CSRF-TOKEN';
axios.defaults.xsrfHeaderName = 'X-CSRF-TOKEN';

// 或手动配置
const csrfToken = document.querySelector('meta[name="csrf-token"]').content;

axios.post('/api/data', { ... }, {
  headers: {
    'X-CSRF-TOKEN': csrfToken
  }
});
```

```html
<!-- 在 HTML 中放置 Token -->
<meta name="csrf-token" content="<%= csrfToken %>">
```

### Vue

```javascript
// Vue Axios 配置
import axios from 'axios';
import { useCookie } from '#app';

const csrfToken = useCookie('CSRF-TOKEN');

axios.interceptors.request.use(config => {
  config.headers['X-CSRF-TOKEN'] = csrfToken.value;
  return config;
});
```

## 最佳实践总结

1. **使用 CSRF Token** - 最可靠的防护方式
2. **启用 SameSite Cookie** - 现代浏览器首选
3. **验证请求来源** - 检查 Referer 和 Origin 头
4. **使用安全的方法** - GET 用于查看，POST 用于修改
5. **实现 idempotency** - 防止重复操作
6. **用户教育** - 不要点击未知链接

```javascript
// 综合防护示例
const securityMiddleware = [
  // 1. 生成 CSRF Token
  csrf({ cookie: true }),
  
  // 2. 验证来源
  (req, res, next) => {
    const origin = req.headers.origin;
    const referer = req.headers.referer;
    const allowedOrigins = ['https://example.com'];
    
    if (origin && !allowedOrigins.includes(origin)) {
      return res.status(403).json({ error: 'Origin not allowed' });
    }
    next();
  },
  
  // 3. SameSite Cookie
  (req, res, next) => {
    res.cookie('session', sessionId, {
      httpOnly: true,
      secure: true,
      sameSite: 'lax'
    });
    next();
  }
];
```

CSRF 攻击虽然不如 XSS 常见，但危害极大。务必在应用中实现多层防护，确保用户操作的安全性。
