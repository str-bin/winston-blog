---
title: 'API设计完全指南：RESTful与GraphQL实战'
description: 'API设计最佳实践：RESTful规范、GraphQL、版本控制、认证、安全'
pubDate: '2024-02-02'
tags: ['基建']
---

# API设计完全指南：RESTful与GraphQL实战

## 场景引入

"这个API怎么设计才合理？"
"GET和POST怎么选？"
"REST和GraphQL哪个好？"
"API版本怎么管理？"

好的API设计能让开发者用得舒服，出问题也好排查。本文将全面讲解API设计。

---

## 一、RESTful基础

### 1.1 REST原则

```
┌─────────────────────────────────────────────────────────┐
│                   RESTful原则                            │
│                                                          │
│  1. 资源导向         2. 统一接口                        │
│     /users                  GET/POST/PUT/DELETE        │
│     /orders                标准的HTTP方法               │
│                                                          │
│  3. 无状态           4. 分层系统                        │
│     每次请求包含              API Gateway              │
│     所有必要信息              隐藏内部结构              │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 1.2 URL设计

```javascript
// 资源命名
GET    /api/users           // 用户列表
GET    /api/users/:id       // 单个用户
POST   /api/users           // 创建用户
PUT    /api/users/:id       // 完整更新
PATCH  /api/users/:id       // 部分更新
DELETE /api/users/:id       // 删除用户

// 嵌套资源
GET    /api/users/:id/orders        // 用户的订单
GET    /api/orders/:id/items        // 订单的商品

// 过滤、排序、分页
GET    /api/users?status=active&sort=name&page=1&limit=10

// 搜索
GET    /api/users/search?q=zhang
```

---

## 二、HTTP状态码

### 2.1 状态码使用

```javascript
// 2xx 成功
200 OK                      // 成功
201 Created                 // 创建成功
204 No Content             // 删除成功

// 4xx 客户端错误
400 Bad Request            // 请求错误
401 Unauthorized           // 未认证
403 Forbidden              // 无权限
404 Not Found              // 资源不存在
409 Conflict               // 冲突
422 Unprocessable Entity   // 验证失败

// 5xx 服务器错误
500 Internal Server Error  // 服务器错误
502 Bad Gateway            // 网关错误
503 Service Unavailable    // 服务不可用
```

### 2.2 错误响应格式

```javascript
// 统一错误格式
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "用户不存在",
    "details": [
      {
        "field": "userId",
        "message": "用户ID格式错误"
      }
    ],
    "requestId": "req_abc123"
  }
}
```

---

## 三、GraphQL

### 3.1 GraphQL vs REST

```
┌─────────────────────────────────────────────────────────┐
│               REST vs GraphQL                            │
│                                                          │
│  REST:                                                  │
│  GET /users/1  → 返回用户信息                           │
│  GET /users/1/orders → 返回用户+订单                   │
│  字段固定                                              │
│                                                          │
│  GraphQL:                                               │
│  POST /graphql                                          │
│  {                                                      │
│    user(id: 1) {                                        │
│      name                                               │
│      orders {                                           │
│        total                                            │
│      }                                                  │
│    }                                                    │
│  }                                                      │
│  按需获取字段                                           │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 3.2 Schema定义

```javascript
// schema.graphql
type User {
  id: ID!
  name: String!
  email: String!
  orders: [Order!]!
}

type Order {
  id: ID!
  total: Float!
  items: [OrderItem!]!
  createdAt: DateTime!
}

type Query {
  user(id: ID!): User
  users(filter: UserFilter, limit: Int): [User!]!
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!
  deleteUser(id: ID!): Boolean!
}

input CreateUserInput {
  name: String!
  email: String!
}
```

---

## 四、API版本控制

### 4.1 URL版本

```javascript
// 版本在URL中
GET /api/v1/users
GET /api/v2/users

// 优缺点
// ✅ 清晰可见
// ✅ 浏览器直接访问
// ❌ 维护多版本
```

### 4.2 Header版本

```javascript
// Header指定版本
GET /api/users
Accept: application/vnd.myapp.v2+json

// 优缺点
// ✅ URL简洁
// ❌ 不够直观
```

### 4.3 渐进式废弃

```javascript
// 废弃响应头
GET /api/v1/users
Deprecation: true
Sunset: Sat, 01 Jan 2025 00:00:00 GMT
Link: <https://api.example.com/v2/users>; rel="successor-version"
```

---

## 五、认证与安全

### 5.1 JWT

```javascript
// 生成Token
const jwt = require('jsonwebtoken');

function generateToken(user) {
  return jwt.sign(
    { userId: user.id, email: user.email },
    process.env.JWT_SECRET,
    { expiresIn: '7d' }
  );
}

// 验证Token
function verifyToken(token) {
  try {
    return jwt.verify(token, process.env.JWT_SECRET);
  } catch (error) {
    return null;
  }
}
```

### 5.2 限流

```javascript
// 限流中间件
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15分钟
  max: 100, // 100次请求
  message: { error: '请求过于频繁' }
});

app.use('/api/', limiter);
```

---

## 六、实战示例

### 6.1 Express REST API

```javascript
const express = require('express');
const app = express();

app.use(express.json());

// 获取用户列表
app.get('/api/users', async (req, res) => {
  const { page = 1, limit = 10, sort = 'createdAt' } = req.query;
  
  const users = await User.find()
    .sort({ [sort]: -1 })
    .skip((page - 1) * limit)
    .limit(Number(limit));
  
  const total = await User.countDocuments();
  
  res.json({
    data: users,
    pagination: {
      page: Number(page),
      limit: Number(limit),
      total,
      pages: Math.ceil(total / limit)
    }
  });
});

// 创建用户
app.post('/api/users', async (req, res) => {
  const { name, email } = req.body;
  
  const errors = validate({ name, email });
  if (errors) {
    return res.status(422).json({ error: errors });
  }
  
  const user = await User.create({ name, email });
  res.status(201).json(user);
});

// 错误处理
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({
    error: {
      code: 'INTERNAL_ERROR',
      message: '服务器内部错误'
    }
  });
});
```

---

## 总结

| 知识点 | 关键点 |
|--------|--------|
| **RESTful** | 资源、HTTP方法 |
| **状态码** | 2xx/4xx/5xx |
| **GraphQL** | 按需获取 |
| **版本控制** | URL/Header |
| **安全** | JWT、限流 |

**我的思考：**

API设计建议：

1. **一致性** - 统一风格最重要
2. **版本** - 及早规划
3. **文档** - 好的文档省很多事
4. **渐进** - REST先，GraphQL后

---

## 扩展阅读

- [Node.js API设计](/blog/nodejs-api-design)
- [HTTP协议](/blog/http-protocol-advanced)
- [认证与安全](/blog/oauth-jwt-authentication)

---

**有问题评论区见！点赞 👍**