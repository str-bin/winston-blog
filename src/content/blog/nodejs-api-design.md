---
title: 'Node.js API 设计最佳实践'
description: '学习如何设计高质量的 RESTful API，包括路由设计、错误处理、版本控制、认证授权等'
pubDate: '2024-01-22T00:00:00Z'
tags: ['基建']
---

# Node.js API 设计最佳实践

设计良好的 API 是构建可维护后端服务的基础。本文将介绍 RESTful API 设计的最佳实践。

## RESTful API 基础

### 资源命名

```javascript
// ❌ 避免：使用动词
GET /getUsers
POST /createUser
PUT /updateUser
DELETE /deleteUser

// ✅ 使用：名词表示资源
GET /users
POST /users
PUT /users/:id
DELETE /users/:id
```

### HTTP 方法使用

```javascript
const express = require('express');
const app = express();

// GET - 获取资源
app.get('/users', (req, res) => {
  // 获取用户列表
  res.json(users);
});

app.get('/users/:id', (req, res) => {
  // 获取单个用户
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  res.json(user);
});

// POST - 创建资源
app.post('/users', (req, res) => {
  const user = {
    id: users.length + 1,
    ...req.body,
    createdAt: new Date()
  };
  users.push(user);
  res.status(201).json(user);
});

// PUT - 完整更新
app.put('/users/:id', (req, res) => {
  const index = users.findIndex(u => u.id === parseInt(req.params.id));
  if (index === -1) {
    return res.status(404).json({ error: 'User not found' });
  }
  users[index] = {
    ...users[index],
    ...req.body,
    updatedAt: new Date()
  };
  res.json(users[index]);
});

// PATCH - 部分更新
app.patch('/users/:id', (req, res) => {
  const index = users.findIndex(u => u.id === parseInt(req.params.id));
  if (index === -1) {
    return res.status(404).json({ error: 'User not found' });
  }
  users[index] = {
    ...users[index],
    ...req.body,
    updatedAt: new Date()
  };
  res.json(users[index]);
});

// DELETE - 删除资源
app.delete('/users/:id', (req, res) => {
  const index = users.findIndex(u => u.id === parseInt(req.params.id));
  if (index === -1) {
    return res.status(404).json({ error: 'User not found' });
  }
  users.splice(index, 1);
  res.status(204).send();
});
```

## 响应格式标准化

```javascript
// 统一响应格式
class ApiResponse {
  static success(data, message = 'Success') {
    return {
      success: true,
      message,
      data,
      timestamp: new Date().toISOString()
    };
  }

  static error(message, errors = null, statusCode = 400) {
    return {
      success: false,
      message,
      errors,
      timestamp: new Date().toISOString()
    };
  }

  static paginated(data, page, limit, total) {
    return {
      success: true,
      data,
      pagination: {
        page,
        limit,
        total,
        totalPages: Math.ceil(total / limit),
        hasNext: page * limit < total,
        hasPrev: page > 1
      },
      timestamp: new Date().toISOString()
    };
  }
}

// 使用示例
app.get('/users', (req, res) => {
  const { page = 1, limit = 10 } = req.query;
  const startIndex = (page - 1) * limit;
  const endIndex = page * limit;
  
  const results = users.slice(startIndex, endIndex);
  
  res.json(ApiResponse.paginated(
    results,
    parseInt(page),
    parseInt(limit),
    users.length
  ));
});
```

## 错误处理

```javascript
// 自定义错误类
class AppError extends Error {
  constructor(message, statusCode = 500, errors = null) {
    super(message);
    this.statusCode = statusCode;
    this.errors = errors;
    this.isOperational = true;
    Error.captureStackTrace(this, this.constructor);
  }
}

// 特定错误类
class NotFoundError extends AppError {
  constructor(resource) {
    super(`${resource} not found`, 404);
  }
}

class ValidationError extends AppError {
  constructor(errors) {
    super('Validation failed', 422, errors);
  }
}

class UnauthorizedError extends AppError {
  constructor(message = 'Unauthorized') {
    super(message, 401);
  }
}

class ForbiddenError extends AppError {
  constructor(message = 'Forbidden') {
    super(message, 403);
  }
}

// 错误处理中间件
app.use((err, req, res, next) => {
  console.error('Error:', err);
  
  if (err.name === 'ValidationError') {
    return res.status(422).json(
      ApiResponse.error(err.message, err.errors, 422)
    );
  }
  
  if (err.name === 'JsonWebTokenError') {
    return res.status(401).json(
      ApiResponse.error('Invalid token', null, 401)
    );
  }
  
  if (err.name === 'TokenExpiredError') {
    return res.status(401).json(
      ApiResponse.error('Token expired', null, 401)
    );
  }
  
  // Operational errors (known errors)
  if (err.isOperational) {
    return res.status(err.statusCode).json(
      ApiResponse.error(err.message, err.errors, err.statusCode)
    );
  }
  
  // Programming errors (unknown errors)
  res.status(500).json(
    ApiResponse.error('Internal server error', null, 500)
  );
});
```

## 输入验证

```javascript
const Joi = require('joi');

// 验证 schema
const userSchema = Joi.object({
  name: Joi.string()
    .min(2)
    .max(50)
    .required()
    .messages({
      'string.empty': 'Name cannot be empty',
      'string.min': 'Name must be at least 2 characters',
      'string.max': 'Name must not exceed 50 characters'
    }),
  
  email: Joi.string()
    .email()
    .required(),
  
  age: Joi.number()
    .integer()
    .min(0)
    .max(150)
    .optional(),
  
  role: Joi.string()
    .valid('admin', 'user', 'guest')
    .default('user')
});

// 验证中间件
const validate = (schema) => {
  return (req, res, next) => {
    const { error, value } = schema.validate(req.body, {
      abortEarly: false,
      stripUnknown: true
    });
    
    if (error) {
      const errors = error.details.map(detail => ({
        field: detail.path.join('.'),
        message: detail.message
      }));
      
      return res.status(422).json(
        ApiResponse.error('Validation failed', errors, 422)
      );
    }
    
    req.body = value;
    next();
  };
};

// 使用
app.post('/users', validate(userSchema), (req, res) => {
  // 创建用户
  res.status(201).json(ApiResponse.success(user));
});
```

## 认证与授权

```javascript
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');

// JWT 中间件
const authenticate = (req, res, next) => {
  const authHeader = req.headers.authorization;
  
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json(
      ApiResponse.error('Access token required', null, 401)
    );
  }
  
  const token = authHeader.substring(7);
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (err) {
    return res.status(401).json(
      ApiResponse.error('Invalid or expired token', null, 401)
    );
  }
};

// 角色授权中间件
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json(
        ApiResponse.error('Not authenticated', null, 401)
      );
    }
    
    if (!roles.includes(req.user.role)) {
      return res.status(403).json(
        ApiResponse.error('Insufficient permissions', null, 403)
      );
    }
    
    next();
  };
};

// 使用示例
app.get('/users', authenticate, (req, res) => {
  res.json(ApiResponse.success(users));
});

app.post('/users', 
  authenticate, 
  authorize('admin'), 
  validate(userSchema),
  (req, res) => {
    res.status(201).json(ApiResponse.success(newUser));
  }
);

// 登录接口
app.post('/auth/login', async (req, res) => {
  const { email, password } = req.body;
  
  const user = users.find(u => u.email === email);
  if (!user) {
    return res.status(401).json(
      ApiResponse.error('Invalid credentials', null, 401)
    );
  }
  
  const isValid = await bcrypt.compare(password, user.password);
  if (!isValid) {
    return res.status(401).json(
      ApiResponse.error('Invalid credentials', null, 401)
    );
  }
  
  const token = jwt.sign(
    { id: user.id, email: user.email, role: user.role },
    process.env.JWT_SECRET,
    { expiresIn: '7d' }
  );
  
  res.json(ApiResponse.success({ token }));
});
```

## API 版本控制

```javascript
// URL 版本控制
app.use('/api/v1', require('./routes/v1'));
app.use('/api/v2', require('./routes/v2'));

// 路由配置
const v1Router = express.Router();
const v2Router = express.Router();

// v1
v1Router.get('/users', (req, res) => {
  res.json({
    users: users.map(u => ({
      id: u.id,
      name: u.name,
      email: u.email
    }))
  });
});

// v2 - 返回更多字段
v2Router.get('/users', (req, res) => {
  res.json({
    users: users.map(u => ({
      id: u.id,
      name: u.name,
      email: u.email,
      profile: u.profile,
      settings: u.settings
    }))
  });
});

// 响应头版本控制（可选）
app.get('/users', (req, res) => {
  const version = req.headers['accept-version'] || '1';
  
  if (version === '2') {
    return res.json(v2Users);
  }
  
  res.json(v1Users);
});
```

## 速率限制

```javascript
const rateLimit = require('express-rate-limit');

// 基础速率限制
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 分钟
  max: 100, // 每个 IP 最多 100 个请求
  message: ApiResponse.error(
    'Too many requests, please try again later',
    null,
    429
  ),
  standardHeaders: true,
  legacyHeaders: false
});

// 登录接口更严格的限制
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5, // 5 次尝试
  skipSuccessfulRequests: true,
  message: ApiResponse.error(
    'Too many login attempts, please try again later',
    null,
    429
  )
});

// 应用速率限制
app.use('/api', limiter);
app.use('/api/auth/login', loginLimiter);
```

## 分页与排序

```javascript
// 分页中间件
const paginate = (req, res, next) => {
  const page = Math.max(1, parseInt(req.query.page) || 1);
  const limit = Math.min(100, Math.max(1, parseInt(req.query.limit) || 10));
  
  req.pagination = { page, limit, offset: (page - 1) * limit };
  next();
};

// 排序中间件
const sort = (req, res, next) => {
  const { sortBy = 'createdAt', sortOrder = 'desc' } = req.query;
  
  req.sort = {
    field: sortBy,
    order: sortOrder.toLowerCase() === 'asc' ? 1 : -1
  };
  next();
};

// 使用
app.get('/users', paginate, sort, (req, res) => {
  let result = [...users];
  
  // 排序
  result.sort((a, b) => {
    const aVal = a[req.sort.field];
    const bVal = b[req.sort.field];
    
    if (aVal < bVal) return -1 * req.sort.order;
    if (aVal > bVal) return 1 * req.sort.order;
    return 0;
  });
  
  // 分页
  const start = req.pagination.offset;
  const end = start + req.pagination.limit;
  const paginatedResult = result.slice(start, end);
  
  res.json(ApiResponse.paginated(
    paginatedResult,
    req.pagination.page,
    req.pagination.limit,
    result.length
  ));
});
```

## 日志与监控

```javascript
const morgan = require('morgan');
const winston = require('winston');

// Winston 配置
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new win({ filename: 'error.log',ston.transports.File level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});

// Morgan 自定义格式
morgan.token('body', (req, res) => JSON.stringify(req.body));
morgan.token('response-time', (req, res) => {
  return req.responseTime;
});

app.use(morgan(':method :url :status :response-time ms - :body'));

// 错误日志
app.use((err, req, res, next) => {
  logger.error({
    message: err.message,
    stack: err.stack,
    method: req.method,
    url: req.url,
    body: req.body,
    params: req.params,
    query: req.query
  });
  next(err);
});
```

## 总结

设计高质量的 API 需要注意：

1. **RESTful 规范**：使用正确的 HTTP 方法和资源命名
2. **响应格式**：统一成功和失败的响应格式
3. **错误处理**：建立完善的错误处理机制
4. **输入验证**：使用验证库确保数据安全
5. **认证授权**：实现安全的认证机制
6. **版本控制**：为 API 预留升级空间
7. **速率限制**：防止滥用
8. **分页排序**：处理大数据量
9. **日志监控**：记录关键信息便于调试

遵循这些最佳实践，可以构建出高质量、易维护的 API 服务。
