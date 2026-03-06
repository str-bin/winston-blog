---
title: 'HTTP 协议深度解析：从请求到响应'
description: '全面解析 HTTP 协议的工作原理，包括请求方法、状态码、头部字段、缓存机制等核心概念'
pubDate: '2024-01-18T00:00:00Z'
tags: ['网络']
---

# HTTP 协议深度解析：从请求到响应

HTTP（HyperText Transfer Protocol）是互联网的基础协议，理解 HTTP 对于前端开发者至关重要。本文将深入解析 HTTP 的工作原理。

## HTTP 请求与响应结构

### 请求消息格式

```
<请求方法> <请求 URL> <HTTP 版本>
<请求头 1>
<请求头 2>
...
<空行>
<请求体（可选）>
```

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Accept: application/json
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Content-Length: 86

{"name":"张三","email":"zhangsan@example.com","age":25}
```

### 响应消息格式

```
<HTTP 版本> <状态码> <状态文本>
<响应头 1>
<响应头 2>
...
<空行>
<响应体（可选）>
```

```http
HTTP/1.1 201 Created
Server: nginx/1.18.0
Content-Type: application/json
Content-Length: 156
Location: /api/users/123
Cache-Control: no-cache
Date: Thu, 18 Jan 2024 10:30:00 GMT

{"id":123,"name":"张三","email":"zhangsan@example.com","age":25,"createdAt":"2024-01-18T10:30:00Z"}
```

## HTTP 方法详解

### GET - 获取资源

```http
GET /users/123 HTTP/1.1
Host: api.example.com
Accept: application/json
```

```javascript
// GET 请求的特征：
// 1. 参数在 URL 中（查询字符串）
// 2. 可以被缓存
// 3. 幂等（多次请求结果相同）
// 4. 请求体为空
// 5. 浏览器会记录在历史记录中
```

### POST - 创建资源

```http
POST /users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Content-Length: 86

{"name":"张三","email":"zhangsan@example.com"}
```

```javascript
// POST 请求的特征：
// 1. 请求体中可以包含大量数据
// 2. 通常用于创建资源
// 3. 不幂等（每次请求可能创建不同的资源）
// 4. 不会被缓存
```

### PUT vs PATCH

```http
# PUT - 完整更新（替换整个资源）
PUT /users/123 HTTP/1.1
Host: api.example.com
Content-Type: application/json

{"name":"李四","email":"lisi@example.com","age":30,"address":"北京"}

# PATCH - 部分更新
PATCH /users/123 HTTP/1.1
Host: api.example.com
Content-Type: application/json

{"name":"李四"}
```

### DELETE - 删除资源

```http
DELETE /users/123 HTTP/1.1
Host: api.example.com
```

### HEAD vs OPTIONS

```http
# HEAD - 只获取响应头，不获取响应体
HEAD /users/123 HTTP/1.1
Host: api.example.com

# 检查资源是否存在、获取资源元信息

# OPTIONS - 获取支持的 HTTP 方法
OPTIONS /api/users HTTP/1.1
Host: api.example.com

# 响应：
HTTP/1.1 200 OK
Allow: GET, POST, OPTIONS
```

## HTTP 状态码

### 1xx - 信息响应

```javascript
// 100 Continue
// 客户端可以继续发送请求
// 用于大文件上传时的确认

// 101 Switching Protocols
// 服务器同意切换协议（如 HTTP -> WebSocket）
const WebSocket = require('ws');
const server = http.createServer();

server.on('upgrade', (request, socket, head) => {
  // 切换到 WebSocket 协议
  const ws = new WebSocket({ noServer: true });
  ws.handleUpgrade(request, socket, head, (ws) => {
    ws.send('Welcome to WebSocket!');
  });
});
```

### 2xx - 成功响应

```javascript
// 200 OK - 请求成功
// 201 Created - 资源创建成功
// 204 No Content - 请求成功，无返回内容

// 场景示例
app.post('/users', (req, res) => {
  const user = createUser(req.body);
  
  if (user) {
    // 201: 创建了新资源
    res.status(201).location(`/users/${user.id}`).json(user);
  } else {
    // 200: 操作成功
    res.json({ success: true });
  }
});

app.delete('/users/123', (req, res) => {
  // 204: 删除成功，不返回内容
  res.status(204).send();
});
```

### 3xx - 重定向

```javascript
// 301 Moved Permanently - 永久重定向
// 302 Found - 临时重定向
// 304 Not Modified - 缓存未过期
// 307 Temporary Redirect - 临时重定向，保持方法
// 308 Permanent Redirect - 永久重定向，保持方法

// 301 vs 302 vs 307/308
// 301: 搜索引擎会更新索引，旧 URL 的权重转移到新 URL
// 302: 搜索引擎会继续索引旧 URL
// 307/308: 保持请求方法（POST 仍为 POST）
```

### 4xx - 客户端错误

```javascript
// 400 Bad Request - 请求格式错误
// 401 Unauthorized - 需要认证
// 403 Forbidden - 无权限
// 404 Not Found - 资源不存在
// 405 Method Not Allowed - 方法不允许
// 409 Conflict - 资源冲突（如重复创建）
// 422 Unprocessable Entity - 验证失败
// 429 Too Many Requests - 请求过多（限流）

// 错误响应示例
app.get('/users/:id', (req, res) => {
  const user = findUser(req.params.id);
  
  if (!user) {
    return res.status(404).json({
      error: 'User not found',
      code: 'USER_NOT_FOUND'
    });
  }
  
  if (!req.user || req.user.id !== user.id) {
    return res.status(403).json({
      error: 'Access denied',
      code: 'ACCESS_DENIED'
    });
  }
  
  res.json(user);
});
```

### 5xx - 服务器错误

```javascript
// 500 Internal Server Error - 服务器内部错误
// 502 Bad Gateway - 网关错误
// 503 Service Unavailable - 服务不可用
// 504 Gateway Timeout - 网关超时

// 错误处理中间件
app.use((err, req, res, next) => {
  console.error(err.stack);
  
  if (err.name === 'ValidationError') {
    return res.status(422).json({
      error: 'Validation failed',
      details: err.details
    });
  }
  
  if (err.name === 'UnauthorizedError') {
    return res.status(401).json({
      error: 'Invalid token'
    });
  }
  
  // 500: 服务器错误
  res.status(500).json({
    error: 'Internal server error',
    requestId: req.id
  });
});
```

## HTTP 头部字段

### 内容协商（Content Negotiation）

```http
# 客户端声明可接受的类型
Accept: application/json, text/html, application/xml

# 客户端可接受的语言
Accept-Language: zh-CN, zh, en-US, en

# 客户端可接受的字符集
Accept-Charset: utf-8, gbk

# 客户端可接受的编码
Accept-Encoding: gzip, deflate, br
```

```javascript
// 服务器端内容协商
app.get('/users', (req, res) => {
  // 检查 Accept 头
  const accept = req.get('Accept');
  
  const users = getUsers();
  
  if (accept.includes('application/json')) {
    res.json(users);
  } else if (accept.includes('text/html')) {
    res.render('users', { users });
  } else {
    res.status(406).send('Not Acceptable');
  }
});
```

### 缓存控制

```http
# 缓存策略
Cache-Control: max-age=3600           # 缓存有效期（秒）
Cache-Control: no-cache               # 每次验证后使用
Cache-Control: no-store               # 不缓存
Cache-Control: private                # 仅浏览器缓存
Cache-Control: public                 # 可被 CDN 缓存
Cache-Control: must-revalidate        # 过期后必须验证
```

```javascript
// 强缓存 vs 协商缓存

// 1. 强缓存（Expires / Cache-Control）
app.get('/static/:file', (req, res) => {
  // 一年后过期
  res.set('Cache-Control', 'public, max-age=31536000');
  res.sendFile(`./public/${req.params.file}`);
});

// 2. 协商缓存（Last-Modified / ETag）
app.get('/api/data', (req, res) => {
  const data = getData();
  const etag = crypto.createHash('md5').update(JSON.stringify(data)).digest('hex');
  
  // 检查 If-None-Match
  if (req.get('If-None-Match') === etag) {
    return res.status(304).send();
  }
  
  // 检查 If-Modified-Since
  const lastModified = new Date().toUTCString();
  if (req.get('If-Modified-Since') === lastModified) {
    return res.status(304).send();
  }
  
  res.set('ETag', etag);
  res.set('Last-Modified', lastModified);
  res.json(data);
});
```

### 认证

```http
# Basic 认证
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=

# Bearer Token（OAuth）
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

# 自定义头
X-API-Key: your-api-key-here
```

```javascript
// Basic 认证解码
function parseBasicAuth(authHeader) {
  const base64 = authHeader.replace('Basic ', ');
  const decoded = Buffer.from(base64, 'base64').toString();
  const [username, password] = decoded.split(':');
  return { username, password };
}

// Bearer Token 验证
function authenticate(req, res, next) {
  const authHeader = req.get('Authorization');
  
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  const token = authHeader.substring(7);
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (err) {
    res.status(401).json({ error: 'Invalid token' });
  }
}
```

## HTTP/2 与 HTTP/3

### HTTP/2 多路复用

```javascript
// HTTP/1.1 的问题：队头阻塞
// 每个 TCP 连接只能有一个请求

// HTTP/2 解决方案：多路复用
// 单一 TCP 连接上并行多个请求和响应

// 服务器推送
app.get('/', (req, res) => {
  // 推送关键资源
  res.push('/styles.css', {
    'content-type': 'text/css'
  });
  
  res.push('/app.js', {
    'content-type': 'application/javascript'
  });
  
  res.send(`
    <html>
      <head>
        <link rel="stylesheet" href="/styles.css">
      </head>
      <body>
        <h1>Hello HTTP/2</h1>
        <script src="/app.js"></script>
      </body>
    </html>
  `);
});
```

### HTTP/3 QUIC

```javascript
// HTTP/3 使用 QUIC 协议（基于 UDP）
// 优势：
// 1. 0-RTT 连接建立
// 2. 无队头阻塞
// 3. 连接迁移
// 4. 更好的丢包处理

// Nginx 配置 HTTP/3
server {
    listen 443 ssl http2;
    listen 443 quic;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    add_header Alt-Svc 'h3=":443"; ma=86400';
}
```

## 总结

理解 HTTP 协议是前端开发的基础。关键要点：

1. **请求方法**：GET（查看）、POST（创建）、PUT（更新）、DELETE（删除）
2. **状态码**：2xx 成功、3xx 重定向、4xx 客户端错误、5xx 服务器错误
3. **头部字段**：缓存、认证、内容协商等
4. **HTTP/2**：多路复用、服务器推送、头部压缩
5. **HTTP/3**：基于 QUIC，更好的性能

掌握这些知识，能够帮助你更好地进行 API 设计、调试和性能优化。
