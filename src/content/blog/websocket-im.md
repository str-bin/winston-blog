---
title: 'WebSocket 实时通信与 IM 应用实践'
description: '深入理解 WebSocket 原理与实时通信实现，掌握 IM 应用的核心技术。'
pubDate: '2024-02-08'
tags: ['网络']
---

> "消息为什么能秒到？"  
> "对方正在输入怎么实现的？"

这篇文章，帮你搞定实时通信。

## 1. 轮询 vs WebSocket

### 1.1 轮询（Polling）

```javascript
// ❌ 定时发请求
setInterval(() => {
  fetch('/api/messages')
    .then(res => res.json())
    .then(messages => {
      console.log('有新消息:', messages);
    });
}, 3000);

// 问题：
// - 浪费资源（很多无效请求）
// - 延迟（最长 3 秒）
// - 服务器压力大
```

### 1.2 WebSocket

```javascript
// ✅ 建立持久连接
const ws = new WebSocket('wss://example.com/ws');

ws.onopen = () => {
  console.log('连接成功');
};

ws.onmessage = (event) => {
  const message = JSON.parse(event.data);
  console.log('收到消息:', message);
};

ws.send(JSON.stringify({
  type: 'message',
  content: '你好'
}));

ws.onclose = () => {
  console.log('连接关闭');
};
```

> **我的理解**：轮询就像**敲门问"有人吗"**，WebSocket 就像**打电话**——接通就保持连接，随时可以说话。

---

## 2. WebSocket 原理

### 2.1 连接过程

```
浏览器 → 发送 HTTP 请求（带 Upgrade 头）
          ↓
服务器 → 同意升级为 WebSocket
          ↓
浏览器 ← 建立 WebSocket 连接
          ↓
双向通信 ← →
```

### 2.2 帧格式

```
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5
+-+-+---+---+
|F|R|R|R| O |
|I|S|S|S|  P|
|V|1|2|3|  A|
| | | | |  Y|
+-+-+---+---+
```

---

## 3. Socket.io 封装

### 3.1 服务端

```javascript
const { Server } = require('socket.io');

const io = new Server(3000, {
  cors: {
    origin: '*'
  }
});

io.on('connection', (socket) => {
  console.log('用户连接:', socket.id);
  
  // 加入房间
  socket.on('join', (roomId) => {
    socket.join(roomId);
  });
  
  // 发送消息
  socket.on('message', (data) => {
    // 广播给房间所有人
    io.to(data.roomId).emit('message', data);
  });
  
  // 对方正在输入
  socket.on('typing', (data) => {
    socket.to(data.roomId).emit('typing', data.userId);
  });
  
  // 断开连接
  socket.on('disconnect', () => {
    console.log('用户断开:', socket.id);
  });
});
```

### 3.2 客户端

```javascript
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000');

// 连接成功
socket.on('connect', () => {
  console.log('connected:', socket.id);
});

// 监听消息
socket.on('message', (data) => {
  console.log('收到:', data);
});

// 发送消息
function sendMessage(content) {
  socket.emit('message', {
    content,
    roomId: 'room-1',
    timestamp: Date.now()
  });
}

// 正在输入
function sendTyping() {
  socket.emit('typing', { roomId: 'room-1' });
}
```

---

## 4. IM 核心功能

### 4.1 消息类型

```typescript
// 消息类型枚举
enum MessageType {
  TEXT = 'text',        // 文字
  IMAGE = 'image',      // 图片
  VOICE = 'voice',      // 语音
  FILE = 'file',        // 文件
  SYSTEM = 'system',    // 系统消息
  READ = 'read'         // 已读
}

interface Message {
  id: string;
  type: MessageType;
  content: string;
  from: string;
  to: string;
  timestamp: number;
  status: 'sending' | 'sent' | 'read';
}
```

### 4.2 已读未读

```javascript
// 发送者
socket.on('read', (messageId) => {
  updateMessageStatus(messageId, 'read');
});

// 接收者
function readMessage(messageId) {
  socket.emit('read', messageId);
}
```

### 4.3 离线消息

```javascript
// 1. 登录时拉取离线消息
socket.on('connect', () => {
  socket.emit('sync', { lastMessageId });
});

// 2. 服务器返回离线期间的消息
socket.on('offline-messages', (messages) => {
  messages.forEach(addToUI);
});
```

---

## 5. 性能优化

### 5.1 心跳保活

```javascript
// 客户端：每 30 秒发一次心跳
const HEARTBEAT_INTERVAL = 30000;

setInterval(() => {
  if (socket.connected) {
    socket.emit('ping');
  }
}, HEARTBEAT_INTERVAL);

socket.on('pong', () => {
  // 连接正常
});
```

### 5.2 断线重连

```javascript
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000', {
  reconnection: true,           // 自动重连
  reconnectionAttempts: 5,       // 最多重连 5 次
  reconnectionDelay: 1000,        // 延迟 1 秒
  reconnectionDelayMax: 5000      // 最大延迟 5 秒
});
```

---

## 6. 我的几点思考

1. **WebSocket vs HTTP** — 实时用 WebSocket，一次性请求用 HTTP

2. **Socket.io 的好处** — 自动重连、 rooms、广播，封装得很完善

3. **消息可靠性** — 要考虑消息丢失、重复的情况

4. **安全性** — WebSocket 也需要鉴权，可以用 JWT

5. **规模问题** — 大规模 IM 需要用消息队列来削峰

---

## 总结

1. **轮询 vs WebSocket** — 轮询浪费资源，WebSocket 高效
2. **Socket.io** — 封装完善，易用
3. **核心功能** — 消息、已读未读、离线
4. **性能优化** — 心跳、重连

> 现在你能回答"消息为什么能秒到"的问题了吗？

---

有问题评论区见 👍