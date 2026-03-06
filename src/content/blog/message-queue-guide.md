---
title: '消息队列完全指南：RabbitMQ与Kafka实战'
description: '消息队列核心概念：RabbitMQ、Kafka、消息确认、顺序消费、消息事务'
pubDate: '2024-01-28'
tags: ['基建']
---

# 消息队列完全指南：RabbitMQ与Kafka实战

## 场景引入

"用户注册后要发邮件、短信、加积分，怎么处理？"
"订单创建后要通知库存、物流、客服系统，如何解耦？"
"秒杀活动瞬间大量请求，如何削峰填谷？"

**消息队列**就是来解决这些问题的。它让系统间的通信从同步变为异步，实现业务解耦、流量削峰。

本文将深入讲解RabbitMQ和Kafka，带你从入门到生产实践。

---

## 一、消息队列核心概念

### 1.1 为什么需要消息队列？

```
┌─────────────────────────────────────────────────────────┐
│                   同步vs异步                              │
│                                                          │
│  同步:                                                   │
│  用户 ──▶ 注册 ──▶ 发邮件 ──▶ 发短信 ──▶ 加积分 ──▶ 完成│
│                                                          │
│  异步:                                                   │
│  用户 ──▶ 注册 ──▶ 立即返回 ──▶ 后台异步处理             │
│             │           │          │          │          │
│             ▼           ▼          ▼          ▼          │
│         [消息队列]   发送邮件   发送短信   添加积分     │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 1.2 核心概念

| 概念 | 说明 |
|------|------|
| **Producer** | 消息生产者 |
| **Consumer** | 消息消费者 |
| **Queue** | 消息存储队列 |
| **Topic** | 主题（Kafka） |
| **Exchange** | 交换机（RabbitMQ） |
| **Partition** | 分区（Kafka） |
| **Broker** | 消息服务器 |

---

## 二、RabbitMQ

### 2.1 安装与配置

```bash
# Docker启动
docker run -d --name rabbitmq \
  -p 5672:5672 -p 15672:15672 \
  -e RABBITMQ_DEFAULT_USER=guest \
  -e RABBITMQ_DEFAULT_PASS=guest \
  rabbitmq:3-management

# 管理界面
# http://localhost:15672
```

### 2.2 Exchange类型

```
┌─────────────────────────────────────────────────────────┐
│                   RabbitMQ Exchange                     │
│                                                          │
│  ┌──────────┐                                          │
│  │  Direct  │ ──▶ 完全匹配路由                          │
│  └──────────┘                                          │
│                                                          │
│  ┌──────────┐                                          │
│  │  Topic   │ ──▶ 模式匹配（* #）                       │
│  └──────────┘                                          │
│                                                          │
│  ┌──────────┐                                          │
│  │  Fanout  │ ──▶ 广播给所有队列                         │
│  └──────────┘                                          │
│                                                          │
│  ┌──────────┐                                          │
│  │  Headers │ ──▶ 属性匹配                              │
│  └──────────┘                                          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 2.3 实战代码

```javascript
const amqp = require('amqplib');

// 连接
const connection = await amqp.connect('amqp://localhost');
const channel = await connection.createChannel();

// 定义交换机
await channel.assertExchange('user_events', 'topic', { durable: true });

// 定义队列
await channel.assertQueue('email_queue', { durable: true });
await channel.assertQueue('sms_queue', { durable: true });

// 绑定队列
await channel.bindQueue('email_queue', 'user_events', 'user.registered');
await channel.bindQueue('sms_queue', 'user_events', 'user.*');

// 生产者
const message = JSON.stringify({
  userId: 1001,
  email: 'user@example.com',
  phone: '13800138000'
});

channel.publish(
  'user_events',
  'user.registered',
  Buffer.from(message),
  { persistent: true }
);

// 消费者
channel.consume('email_queue', async (msg) => {
  if (msg) {
    const data = JSON.parse(msg.content.toString());
    
    try {
      await sendEmail(data.email, '欢迎注册');
      channel.ack(msg);  // 确认消息
    } catch (error) {
      channel.nack(msg, false, true);  // 拒绝，重新入队
    }
  }
});
```

### 2.4 消息确认机制

```javascript
// 手动确认
channel.consume('queue', (msg) => {
  const data = JSON.parse(msg.content);
  
  try {
    processData(data);
    channel.ack(msg);  // 成功，确认并删除
  } catch (error) {
    // 失败处理
    if (error.retryable) {
      channel.nack(msg, false, true);  // 重新入队
    } else {
      channel.reject(msg, false);  // 丢弃
    }
  }
}, { noAck: false });
```

---

## 三、Kafka

### 3.1 基础概念

```
┌─────────────────────────────────────────────────────────┐
│                    Kafka架构                             │
│                                                          │
│  ┌─────────────────────────────────────────────────┐   │
│  │                   Kafka Cluster                  │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐       │   │
│  │  │ Broker 1│  │ Broker 2│  │ Broker 3│       │   │
│  │  │ P0, P1  │  │ P1, P2  │  │ P0, P2  │       │   │
│  │  └─────────┘  └─────────┘  └─────────┘       │   │
│  └─────────────────────────────────────────────────┘   │
│                                                          │
│  Producer ───────────────────────────────────────▶     │
│                            ◀─────────────────── Consumer │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 3.2 实战代码

```javascript
const { Kafka } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['localhost:9092'],
});

// 生产者
const producer = kafka.producer();
await producer.connect();

async function sendMessage(topic, key, value) {
  await producer.send({
    topic,
    messages: [
      {
        key,
        value: JSON.stringify(value),
        headers: {
          'correlation-id': 'uuid'
        }
      }
    ]
  });
}

// 消费者
const consumer = kafka.consumer({ groupId: 'my-group' });
await consumer.connect();
await consumer.subscribe({ topic: 'user-events', fromBeginning: false });

await consumer.run({
  eachMessage: async ({ topic, partition, message }) => {
    const data = JSON.parse(message.value.toString());
    console.log({
      topic,
      partition,
      offset: message.offset,
      value: data
    });
  }
});
```

### 3.3 消费者组

```javascript
// 消费者组实现负载均衡
const consumer1 = kafka.consumer({ groupId: 'order-group' });
const consumer2 = kafka.consumer({ groupId: 'order-group' });
const consumer3 = kafka.consumer({ groupId: 'order-group' });

// 同一组的多个消费者会分担处理
// 消息只会被组内一个消费者消费
```

---

## 四、消息顺序与事务

### 4.1 顺序消息

```javascript
// RabbitMQ：使用单一队列
// 生产者
channel.assertQueue('order_queue', { durable: true });
// 同一订单的消息使用相同的 routing key
channel.publish('order_events', `order.${orderId}`, msg);

// 消费者
channel.consume('order_queue', (msg) => {
  // 串行处理
  processOrder(JSON.parse(msg.content));
javascript
// Kafka});
```

```：使用Partition
// 同一key的消息会到同一Partition
await producer.send({
  topic: 'orders',
  messages: [
    { key: 'order-123', value: '创建订单' },
    { key: 'order-123', value: '支付成功' },
    { key: 'order-123', value: '发货' }
  ]
});
```

### 4.2 消息事务

```javascript
// Kafka事务
const producer = kafka.producer();
await producer.connect();

await producer.transaction(async (txn) => {
  // 发送订单消息
  await txn.send({
    topic: 'orders',
    messages: [{ key: 'order-1', value: 'order data' }]
  });
  
  // 发送库存消息
  await txn.send({
    topic: 'inventory',
    messages: [{ key: 'product-1', value: 'decrement' }]
  });
});
```

---

## 五、RabbitMQ vs Kafka

| 特性 | RabbitMQ | Kafka |
|------|----------|-------|
| **吞吐量** | 中 | 高 |
| **延迟** | 低 | 中 |
| **消息持久化** | 支持 | 支持 |
| **消息回溯** | 困难 | 支持 |
| **功能丰富度** | 高（多种Exchange） | 低（仅Topic） |
| **学习成本** | 中 | 中 |
| **适用场景** | 复杂路由、灵活 | 大数据、日志 |

---

## 六、生产环境注意事项

### 6.1 消息可靠性

```javascript
// 生产者确认
channel.confirmSelect();

await new Promise((resolve, reject) => {
  channel.publish('exchange', 'key', msg, { persistent: true }, 
    (err) => err ? reject(err) : resolve()
  );
});

// 或者使用异步确认
channel.waitForConfirms();
```

### 6.2 消息幂等

```javascript
// 消费者幂等处理
const processed = new Set();

async function processMessage(msg) {
  const id = msg.headers['message-id'];
  
  if (processed.has(id)) {
    console.log('重复消息，跳过');
    return;
  }
  
  // 处理业务
  await doProcess(msg);
  
  // 记录已处理
  processed.add(id);
}
```

### 6.3 死信队列

```javascript
// RabbitMQ死信队列
await channel.assertQueue('main_queue', {
  deadLetterExchange: 'dlx',
  deadLetterRoutingKey: 'dead'
});

await channel.assertExchange('dlx', 'direct');
await channel.assertQueue('dead_queue');
await channel.bindQueue('dead_queue', 'dlx', 'dead');
```

---

## 总结

| 知识点 | 关键点 |
|--------|--------|
| **RabbitMQ** | Exchange、Queue、Binding |
| **Kafka** | Topic、Partition、Consumer Group |
| **消息确认** | ACK/NACK机制 |
| **顺序消息** | 单一队列、相同Partition |
| **事务** | 原子性发送 |
| **幂等** | 业务端处理 |

**我的思考：**

消息队列选型建议：

1. **中小项目** - RabbitMQ足够，灵活易用
2. **大数据/日志** - Kafka，高吞吐
3. **不要过度设计** - 业务简单不需要mq

---

## 扩展阅读

- [Redis缓存指南](/blog/redis-complete-guide)
- [微服务架构](/blog/microservices-architecture)
- [数据库优化](/blog/database-index-optimization)

---

**有问题评论区见！点赞 👍**