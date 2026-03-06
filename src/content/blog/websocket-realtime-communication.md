---
title: 'WebSocket 实时通信实战'
description: '深入学习 WebSocket 协议，实现实时聊天、实时推送、协作编辑等实时应用'
pubDate: '2024-01-19T00:00:00Z'
tags: ['网络']
---

# WebSocket 实时通信实战

WebSocket 是一种在单个 TCP 连接上进行全双工通信的协议，使得客户端和服务器可以实时交换数据。

## WebSocket 基础

### 与 HTTP 的对比

```javascript
// HTTP 请求流程
// 1. 客户端发起请求
// 2. 服务器响应
// 3. 连接关闭

// 轮询方案（Polling）
setInterval(async () => {
  const response = await fetch('/api/messages');
  const messages = await response.json();
  updateUI(messages);
}, 3000);

// WebSocket 流程
// 1. 建立连接（握手）
// 2. 保持连接，双方随时可以发送数据
// 3. 连接关闭

const ws = new WebSocket('wss://example.com/ws');

ws.onmessage = (event) => {
  const message = JSON.parse(event.data);
  addMessageToUI(message);
};
```

### WebSocket 握手

```javascript
// 客户端握手请求
const ws = new WebSocket('wss://example.com/socket');

/*
GET /socket HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
*/

// 服务器握手响应
/*
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
*/
```

## 客户端实现

### 基本用法

```javascript
// 创建 WebSocket 连接
class WebSocketClient {
  constructor(url) {
    this.url = url;
    this.ws = null;
    this.reconnectAttempts = 0;
    this.maxReconnectAttempts = 5;
    this.reconnectDelay = 1000;
  }

  connect() {
    return new Promise((resolve, reject) => {
      this.ws = new WebSocket(this.url);
      
      this.ws.onopen = () => {
        console.log('WebSocket connected');
        this.reconnectAttempts = 0;
        resolve();
      };
      
      this.ws.onmessage = (event) => {
        this.handleMessage(event.data);
      };
      
      this.ws.onerror = (error) => {
        console.error('WebSocket error:', error);
        reject(error);
      };
      
      this.ws.onclose = () => {
        console.log('WebSocket closed');
        this.handleReconnect();
      };
    });
  }

  send(data) {
    if (this.ws && this.ws.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify(data));
    }
  }

  handleMessage(data) {
    const message = JSON.parse(data);
    console.log('Received:', message);
    // 处理消息
  }

  handleReconnect() {
    if (this.reconnectAttempts < this.maxReconnectAttempts) {
      this.reconnectAttempts++;
      setTimeout(() => {
        console.log(`Reconnecting... (${this.reconnectAttempts}/${this.maxReconnectAttempts})`);
        this.connect();
      }, this.reconnectDelay * this.reconnectAttempts);
    }
  }

  disconnect() {
    if (this.ws) {
      this.ws.close();
      this.ws = null;
    }
  }
}

// 使用
const client = new WebSocketClient('wss://example.com/ws');
await client.connect();
client.send({ type: 'hello', message: 'World' });
```

### 心跳保活

```javascript
class HeartbeatWebSocket {
  constructor(url) {
    this.url = url;
    this.ws = null;
    this.heartbeatInterval = null;
    this.lastHeartbeat = Date.now();
  }

  connect() {
    return new Promise((resolve, reject) => {
      this.ws = new WebSocket(this.url);
      
      this.ws.onopen = () => {
        this.startHeartbeat();
        resolve();
      };
      
      this.ws.onclose = () => {
        this.stopHeartbeat();
      };
    });
  }

  startHeartbeat() {
    // 每 30 秒发送一次心跳
    this.heartbeatInterval = setInterval(() => {
      // 检查上次心跳是否超时
      if (Date.now() - this.lastHeartbeat > 60000) {
        console.log('Heartbeat timeout, reconnecting...');
        this.reconnect();
        return;
      }
      
      // 发送心跳
      if (this.ws && this.ws.readyState === WebSocket.OPEN) {
        this.ws.send(JSON.stringify({ type: 'ping' }));
        console.log('Heartbeat sent');
      }
    }, 30000);
  }

  stopHeartbeat() {
    if (this.heartbeatInterval) {
      clearInterval(this.heartbeatInterval);
      this.heartbeatInterval = null;
    }
  }

  reconnect() {
    this.stopHeartbeat();
    setTimeout(() => this.connect(), 1000);
  }
}
```

## 服务端实现

### Node.js + ws 库

```javascript
const WebSocket = require('ws');

const wss = new WebSocket.Server({ port: 8080 });

// 存储所有连接的客户端
const clients = new Map();

wss.on('connection', (ws, req) => {
  // 生成客户端 ID
  const clientId = generateId();
  clients.set(clientId, { ws, userId: null });
  
  console.log(`Client connected: ${clientId}`);
  
  // 发送连接确认
  ws.send(JSON.stringify({
    type: 'connected',
    clientId
  }));
  
  // 处理消息
  ws.on('message', (message) => {
    try {
      const data = JSON.parse(message);
      handleMessage(clientId, data);
    } catch (err) {
      console.error('Invalid message:', err);
    }
  });
  
  // 处理关闭
  ws.on('close', () => {
    console.log(`Client disconnected: ${clientId}`);
    clients.delete(clientId);
    // 通知其他用户
    broadcastUserLeft(clientId);
  });
  
  // 处理错误
  ws.on('error', (err) => {
    console.error('WebSocket error:', err);
  });
});

function handleMessage(clientId, data) {
  const client = clients.get(clientId);
  
  switch (data.type) {
    case 'auth':
      // 认证
      client.userId = data.userId;
      broadcastUserList();
      break;
      
    case 'chat':
      // 聊天消息
      broadcast({
        type: 'chat',
        from: clientId,
        userId: client.userId,
        message: data.message,
        timestamp: Date.now()
      }, clientId);
      break;
      
    case 'typing':
      // 正在输入
      broadcast({
        type: 'typing',
        from: clientId,
        userId: client.userId
      }, clientId);
      break;
  }
}

function broadcast(message, excludeClientId = null) {
  const messageStr = JSON.stringify(message);
  
  clients.forEach((client, clientId) => {
    if (clientId !== excludeClientId && client.ws.readyState === WebSocket.OPEN) {
      client.ws.send(messageStr);
    }
  });
}
```

### Socket.io 高级功能

```javascript
const { Server } = require('socket.io');

const io = new Server(3000, {
  cors: {
    origin: '*',
    methods: ['GET', 'POST']
  }
});

// 房间管理
io.on('connection', (socket) => {
  // 加入房间
  socket.on('join-room', (roomId) => {
    socket.join(roomId);
    socket.to(roomId).emit('user-joined', socket.id);
  });
  
  // 离开房间
  socket.on('leave-room', (roomId) => {
    socket.leave(roomId);
    socket.to(roomId).emit('user-left', socket.id);
  });
  
  // 房间消息
  socket.on('room-message', ({ roomId, message }) => {
    // 发送给房间内所有人（包括自己）
    io.to(roomId).emit('message', {
      id: Date.now(),
      sender: socket.id,
      message
    });
    
    // 发送给房间内其他人（不包括自己）
    socket.to(roomId).emit('message', {
      id: Date.now(),
      sender: socket.id,
      message
    });
  });
  
  // 私聊
  socket.on('private-message', ({ to, message }) => {
    io.to(to).emit('private-message', {
      from: socket.id,
      message
    });
  });
  
  // 断线处理
  socket.on('disconnect', () => {
    console.log('User disconnected:', socket.id);
  });
});

// 广播到所有客户端
io.emit('broadcast', { message: 'Hello everyone!' });

// 中间件示例
io.use((socket, next) => {
  const token = socket.handshake.auth.token;
  
  if (token) {
    jwt.verify(token, 'secret', (err, decoded) => {
      if (err) return next(new Error('Authentication error'));
      socket.user = decoded;
      next();
    });
  } else {
    next(new Error('Authentication error'));
  }
});
```

## 实时应用场景

### 1. 实时聊天

```javascript
// 聊天消息处理
class ChatRoom {
  constructor(io) {
    this.io = io;
    this.rooms = new Map();
  }

  join(socket, roomId) {
    socket.join(roomId);
    
    if (!this.rooms.has(roomId)) {
      this.rooms.set(roomId, new Set());
    }
    this.rooms.get(roomId).add(socket.id);
    
    // 通知房间内其他人
    socket.to(roomId).emit('user-joined', {
      userId: socket.id,
      users: this.getRoomUsers(roomId)
    });
  }

  leave(socket, roomId) {
    socket.leave(roomId);
    
    const room = this.rooms.get(roomId);
    if (room) {
      room.delete(socket.id);
      
      socket.to(roomId).emit('user-left', {
        userId: socket.id,
        users: this.getRoomUsers(roomId)
      });
    }
  }

  sendMessage(socket, roomId, message) {
    const chatMessage = {
      id: generateMessageId(),
      userId: socket.id,
      message,
      timestamp: Date.now()
    };
    
    // 发送到房间内所有人
    this.io.to(roomId).emit('new-message', chatMessage);
  }

  getRoomUsers(roomId) {
    const room = this.io.sockets.adapter.rooms.get(roomId);
    return room ? Array.from(room) : [];
  }
}
```

### 2. 实时协作编辑

```javascript
// 使用 OT（Operational Transform）算法
class CollaborativeEditor {
  constructor(io, documentId) {
    this.io = io;
    this.documentId = documentId;
    this.document = ';
    this.version = 0;
    this.clients = new Map();
  }

  connect(socket) {
    this.clients.set(socket.id, {
      version: this.version
    });
    
    // 发送当前文档状态
    socket.emit('document-state', {
      document: this.document,
      version: this.version
    });
  }

  handleOperation(socket, operation) {
    const client = this.clients.get(socket.id);
    
    // 等待缺失的操作
    if (operation.baseVersion < this.version) {
      // 获取缺失的操作
      const pendingOps = this.getPendingOperations(
        operation.baseVersion,
        this.version
      );
      
      // 转换操作
      operation = this.transform(operation, pendingOps);
    }
    
    // 应用操作
    this.document = this.applyOperation(this.document, operation);
    this.version++;
    
    // 更新客户端版本
    client.version = this.version;
    
    // 广播给所有客户端
    this.io.emit('operation', {
      operation,
      version: this.version
    });
  }

  applyOperation(document, operation) {
    // 简单实现：处理插入和删除
    if (operation.type === 'insert') {
      return (
        document.slice(0, operation.position) +
        operation.text +
        document.slice(operation.position)
      );
    } else if (operation.type === 'delete') {
      return (
        document.slice(0, operation.position) +
        document.slice(operation.position + operation.length)
      );
    }
    return document;
  }

  transform(op1, ops) {
    // OT 转换算法
    // 这里简化处理
    return op1;
  }
}
```

### 3. 实时通知系统

```javascript
class NotificationSystem {
  constructor(io) {
    this.io = io;
    this.userSockets = new Map(); // userId -> Set<socketId>
  }

  register(socket, userId) {
    if (!this.userSockets.has(userId)) {
      this.userSockets.set(userId, new Set());
    }
    this.userSockets.get(userId).add(socket.id);
  }

  send(userId, notification) {
    const sockets = this.userSockets.get(userId);
    
    if (sockets) {
      sockets.forEach(socketId => {
        this.io.to(socketId).emit('notification', {
          id: generateId(),
          ...notification,
          createdAt: new Date().toISOString()
        });
      });
    }
  }

  broadcast(notification) {
    this.io.emit('notification', {
      id: generateId(),
      ...notification,
      createdAt: new Date().toISOString()
    });
  }
}
```

## 安全考虑

### 认证与授权

```javascript
// WebSocket 认证
const wss = new WebSocket.Server({ server });

wss.on('connection', (ws, req) => {
  // 从 URL 获取 token
  const token = new URL(req.url, 'http://localhost').searchParams.get('token');
  
  if (!token) {
    ws.close(4001, 'Authentication required');
    return;
  }
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    ws.user = decoded;
    
    // 检查权限
    if (!decoded.permissions.includes('websocket')) {
      ws.close(4003, 'Insufficient permissions');
      return;
    }
    
    ws.isAuthenticated = true;
  } catch (err) {
    ws.close(4002, 'Invalid token');
    return;
  }
});
```

### 输入验证

```javascript
// 消息验证
function validateMessage(message) {
  const schema = {
    type: 'object',
    properties: {
      type: { type: 'string', enum: ['chat', 'typing', 'ack'] },
      content: { type: 'string', maxLength: 10000 },
      roomId: { type: 'string', pattern: '^[a-zA-Z0-9_-]{1,50}$' }
    },
    required: ['type']
  };
  
  const { error, value } = validate(schema, message);
  
  if (error) {
    throw new Error(`Invalid message: ${error.message}`);
  }
  
  return value;
}

ws.on('message', (message) => {
  try {
    const data = JSON.parse(message);
    const valid = validateMessage(data);
    handleMessage(valid);
  } catch (err) {
    ws.send(JSON.stringify({
      type: 'error',
      message: err.message
    }));
  }
});
```

## 总结

WebSocket 是实现实时功能的核心技术：

1. **全双工通信**：服务器可以主动推送数据
2. **低延迟**：无需每次请求都建立连接
3. **持久连接**：减少网络开销

实际应用中需要注意：

1. **心跳保活**：防止连接被中间设备断开
2. **重连机制**：处理网络不稳定
3. **认证授权**：确保连接安全
4. **消息验证**：防止恶意消息
5. **消息确认**：确保消息可靠传递

通过合理使用 WebSocket，可以构建出色的实时应用体验。
