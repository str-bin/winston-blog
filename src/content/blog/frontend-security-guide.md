---
title: '一篇就够了：前端安全完全指南'
description: '全面解析前端安全常见漏洞 XSS、CSRF、Clickjacking 等，并提供实际可落地的防御方案'
pubDate: '2026-03-02'
tags: ['安全']
---

前端安全是每个开发者都必须重视的话题。作为一名前端工程师，我踩过不少安全的坑，今天把这些经验整理成一篇完整的指南，帮助大家避免重复踩坑。

## 为什么前端安全很重要？

前端是用户与系统交互的第一道防线，也是攻击者最容易下手的地方。据统计，Web 应用攻击中有超过 70% 发生在前端层面。一旦前端安全失守，用户数据泄露、账号被盗、钓鱼攻击等问题都会随之而来。

常见的前端安全漏洞主要包括：**XSS**、**CSRF**、**Clickjacking**、**中间人攻击**、**依赖供应链攻击** 等。下面我们逐一讲解。

---

## XSS（跨站脚本攻击）

### 什么是 XSS？

XSS（Cross-Site Scripting）是最常见的前端安全漏洞之一。攻击者通过在页面中注入恶意脚本，当其他用户访问该页面时，恶意脚本就会在用户浏览器中执行。

### XSS 的三种类型

**1. 存储型 XSS**

恶意代码被永久存储在服务器端，用户访问时直接触发。

```
攻击流程：
1. 攻击者在评论区提交带有 <script> 恶意代码的内容
2. 服务器未做过滤，直接存储到数据库
3. 其他用户访问页面时，恶意代码被执行
```

**2. 反射型 XSS**

恶意代码作为 URL 参数提交，服务端立即返回带毒页面。

```
攻击流程：
1. 攻击者诱导用户点击恶意链接，如：
   https://example.com/search?q=<script>alert(1)</script>
2. 服务器未过滤直接返回包含恶意代码的页面
3. 用户点击链接后，脚本执行
```

**3. DOM 型 XSS**

完全在客户端执行，不经过服务器。

```javascript
// 不安全的代码示例
const params = new URLSearchParams(window.location.search);
document.write('<h1>' + params.get('name') + '</h1>');
// 攻击者可以构造: ?name=<img src=x onerror=alert(1)>
```

### XSS 防御方案

**1. 内容转义**

永远不要信任用户输入，对输出到页面的内容进行转义：

```javascript
function escapeHtml(text) {
  const map = {
    '&': '&amp;',
    '<': '&lt;',
    '>': '&gt;',
    '"': '&quot;',
    "'": '&#039;'
  };
  return text.replace(/[&<>"']/g, char => map[char]);
}

// 使用
const safeContent = escapeHtml(userInput);
element.textContent = safeContent;  // 安全的
```

**2. 使用安全的 API**

```javascript
// ❌ 危险
element.innerHTML = userInput;

// ✅ 安全
element.textContent = userInput;
element.setAttribute('title', userInput);
```

**3. 设置 CSP（内容安全策略）**

在 HTTP 响应头中添加：

```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'
```

**4. 使用 HTTPOnly Cookie**

防止 JavaScript 读取敏感 Cookie：

```javascript
// 服务器端设置
res.cookie('session', token, {
  httpOnly: true,
  secure: true,
  sameSite: 'strict'
});
```

---

## CSRF（跨站请求伪造）

### 什么是 CSRF？

攻击者诱导用户访问恶意页面，利用用户已登录的身份发起伪造请求。

### CSRF 攻击流程

```
1. 用户登录网站 A，保持登录状态
2. 攻击者诱导用户访问恶意网站 B
3. 恶意网站 B 自动发起对网站 A 的请求
4. 浏览器自动携带网站 A 的 Cookie
5. 网站 A 无法区分是用户主动还是伪造的请求
```

### CSRF 防御方案

**1. 使用 SameSite Cookie**

```javascript
// 服务器端
res.cookie('session', token, {
  sameSite: 'strict'  // 或 'lax'
});
```

**2. 验证请求来源（Origin/Referer）**

```javascript
app.use((req, res, next) => {
  const origin = req.headers.origin;
  const referer = req.headers.referer;

  if (origin !== 'https://yourdomain.com' &&
      referer !== 'https://yourdomain.com/') {
    return res.status(403).json({ error: 'Invalid origin' });
  }
  next();
});
```

**3. 添加 CSRF Token**

```javascript
// 服务器端 - 生成 Token
const csrf = require('csurf');
app.use(csrf({ cookie: true }));

// 前端 - 获取并发送 Token
// 方式1: 从 Cookie 读取（如果是同域）
const csrfToken = document.cookie
  .split('; ')
  .find(row => row.startsWith('CSRF-TOKEN='))
  .split('=')[1];

// 方式2: 从 meta 标签读取
// 服务器端: <meta name="csrf-token" content="<%= csrfToken %>">
const csrfToken = document.querySelector('meta[name="csrf-token"]').content;

// 发送请求时
fetch('/api/data', {
  method: 'POST',
  headers: {
    'CSRF-Token': csrfToken
  }
});
```

---

## Clickjacking（点击劫持）

### 什么是 Clickjacking？

攻击者将目标网站嵌套在透明的 iframe 中，诱导用户点击看似无害但实际点击的是隐藏的攻击内容。

### Clickjacking 防御方案

**1. 设置 X-Frame-Options 头**

```
X-Frame-Options: DENY  # 禁止任何嵌套
X-Frame-Options: SAMEORIGIN  # 只允许同域嵌套
```

**2. 使用 CSP frame-ancestors**

```
Content-Security-Policy: frame-ancestors 'self';
```

---

## 中间人攻击（MITM）

### 什么是中间人攻击？

攻击者拦截用户与服务器之间的通信，窃取或篡改数据。

### 防御方案

**1. 使用 HTTPS**

```javascript
// 强制 HTTPS
const https = require('https');
const fs = require('fs');

const options = {
  key: fs.readFileSync('key.pem'),
  cert: fs.readFileSync('cert.pem')
};

https.createServer(options, app).listen(443);
```

**2. 设置 HSTS（HTTP 严格传输安全）**

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

**3. 验证证书**

```javascript
// 前端使用 fetch 时验证证书
fetch('https://api.example.com', {
  mode: 'cors',
  credentials: 'include'
});
```

---

## 依赖供应链攻击

### 什么是供应链攻击？

攻击者入侵 npm 包或第三方库，植入恶意代码，影响所有使用该库的应用。

### 防御方案

**1. 使用锁文件**

始终使用 `package-lock.json` 或 `pnpm-lock.yaml`，确保安装的版本可重复。

**2. 使用 npm audit / snyk**

```bash
# npm
npm audit

# snyk
npm install -g snyk
snyk test
```

**3. 限制依赖来源**

在 `.npmrc` 中配置：

```
registry=https://registry.npmjs.org/
```

**4. 使用 Dependabot**

在 GitHub 仓库中开启 Dependabot，自动更新依赖。

---

## 安全实践清单

日常开发中的安全检查项：

- 所有用户输入都进行转义或验证
- 使用 `textContent` 而不是 `innerHTML`
- Cookie 设置 `httpOnly` 和 `sameSite`
- 启用 CSP 内容安全策略
- 使用 HTTPS 并启用 HSTS
- 设置 X-Frame-Options 防止 Clickjacking
- 接口添加 CSRF 防护
- 定期审计依赖，使用 `npm audit`
- 敏感操作使用二次验证

---

前端安全是一个持续的话题，没有银弹。作为开发者，我们能做的就是：时刻保持安全意识，遵循最佳实践，把防御做到日常。

希望这篇文章对你有帮助。如果有任何问题，欢迎在评论区讨论。
