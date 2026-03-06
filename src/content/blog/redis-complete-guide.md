---
title: 'Redis完全指南：缓存设计与集群实战'
description: 'Redis数据类型、缓存策略、集群方案、持久化与生产环境最佳实践'
pubDate: '2024-01-21'
tags: ['基建']
---

# Redis完全指南：缓存设计与集群实战

## 场景引入

"为什么我们的API这么慢？"
"数据库CPU又100%了！"
"缓存没命中，请求全打到数据库了！"

如果你做过高性能应用，缓存一定是绕不开的话题。**Redis** 作为最流行的内存数据库，是缓存的首选方案。

本文将深入讲解Redis核心特性到生产级实践。

---

## 一、Redis核心数据类型

### 1.1 数据类型总览

| 数据类型 | 用途 | 示例 |
|----------|------|------|
| **String** | 字符串、计数器、缓存 | 用户信息、JSON |
| **Hash** | 对象存储 | 用户资料、商品信息 |
| **List** | 列表、队列 | 消息队列、最新动态 |
| **Set** | 去重、集合运算 | 标签、好友关系 |
| **Sorted Set** | 排行榜、有序集合 | 热门排行、积分榜 |
| **HyperLogLog** | 基数统计 | UV统计 |
| **Bitmap** | 位图 | 用户签到、行为统计 |
| **Geospatial** | 地理位置 | 附近的人 |

### 1.2 String类型

```javascript
// 基础操作
SET key value
GET key
DEL key

// 进阶操作
SETNX key value        // 原子设置（不存在才设置）
SETEX key seconds value  // 设置并过期
MSET key1 val1 key2 val2  // 批量设置
INCR counter           // 原子递增
INCRBY counter 10      // 指定增量
DECR counter           // 原子递减

// 实际场景：限流
const limit = 100;
const window = 60; // 60秒

async function isAllowed(key) {
  const current = await redis.incr(key);
  if (current === 1) {
    await redis.expire(key, window);
  }
  return current <= limit;
}

// 实际场景：分布式锁
async function acquireLock(key, ttl = 10) {
  const result = await redis.set(`lock:${key}`, 
    process.env.HOSTNAME, 
    'NX', 'EX', ttl
  );
  return result === 'OK';
}
```

### 1.3 Hash类型

```javascript
// Hash操作
HSET user:1001 name "张三" age "25"
HGET user:1001 name
HGETALL user:1001
HDEL user:1001 age
HINCRBY user:1001 age 1

// 实际场景：用户信息缓存
const userCache = {
  id: 1001,
  name: '张三',
  email: 'zhangsan@example.com',
  avatar: 'https://...',
  followers: 1000
};

// 存储为Hash（比JSON更节省空间）
const userKey = 'user:1001';
for (const [field, value] of Object.entries(userCache)) {
  await redis.hset(userKey, field, value);
}
await redis.expire(userKey, 3600); // 1小时过期
```

### 1.4 List类型

```javascript
// List操作
LPUSH queue:tasks "task1"
RPUSH queue:tasks "task2"
LPOP queue:tasks   // 左边取出
RPOP queue:tasks   // 右边取出
LRANGE queue:tasks 0 -1  // 获取列表

// 实际场景：消息队列
async function pushTask(task) {
  await redis.lpush('task:queue', JSON.stringify(task));
}

async function popTask() {
  const task = await redis.brpop('task:queue', 10); // 阻塞等待
  return task ? JSON.parse(task[1]) : null;
}

// 实际场景：最新动态
async function addFeed(userId, content) {
  const feedKey = `feed:${userId}`;
  await redis.lpush(feedKey, JSON.stringify(content));
  await redis.ltrim(feedKey, 0, 99); // 只保留100条
}
```

### 1.5 Sorted Set类型

```javascript
// ZSet操作
ZADD leaderboard 100 "player1"
ZADD leaderboard 200 "player2"
ZINCRBY leaderboard 50 "player1"  // 增加分数
ZRANGE leaderboard 0 9 WITHSCORES  // 获取前10
ZREVRANGE leaderboard 0 9 WITHSCORES  // 倒序

// 实际场景：排行榜
async function updateScore(playerId, score) {
  await redis.zadd('leaderboard', score, playerId);
}

async function getRank(playerId) {
  const rank = await redis.zrevrank('leaderboard', playerId);
  const score = await redis.zscore('leaderboard', playerId);
  return { rank: rank + 1, score };
}

async function getTopN(n) {
  return await redis.zrevrange('leaderboard', 0, n - 1, 'WITHSCORES');
}
```

---

## 二、缓存策略

### 2.1 缓存模式

```
┌─────────────────────────────────────────────────────────┐
│                    Cache-Aside Pattern                   │
│                                                          │
│   读取:                                                  │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐        │
│   │   请求   │───▶│  缓存?   │───▶│  返回    │        │
│   └──────────┘    └────┬─────┘    └──────────┘        │
│                        │ 是                              │
│                        ▼                                │
│                  ┌──────────┐    ┌──────────┐          │
│                  │  缓存    │◀───│ DB查询   │          │
│                  └──────────┘    └──────────┘          │
│                                                          │
│   写入:                                                  │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐        │
│   │  写入DB  │───▶│  删除缓存│───▶│  完成    │        │
│   └──────────┘    └──────────┘    └──────────┘          │
│                                                          │
│   ⚠️ 先删缓存再写DB，而不是先写DB再删缓存              │
└─────────────────────────────────────────────────────────┘
```

### 2.2 缓存实现

```javascript
// 缓存封装类
class CacheService {
  constructor(redis, logger) {
    this.redis = redis;
    this.logger = logger;
  }

  async get(key, fetchFn, ttl = 3600) {
    // 1. 尝试从缓存获取
    const cached = await this.redis.get(key);
    if (cached) {
      return JSON.parse(cached);
    }

    // 2. 缓存未命中，从数据源获取
    const data = await fetchFn();
    if (data) {
      // 3. 存入缓存
      await this.redis.setex(key, ttl, JSON.stringify(data));
    }

    return data;
  }

  async set(key, value, ttl = 3600) {
    await this.redis.setex(key, ttl, JSON.stringify(value));
  }

  async delete(key) {
    await this.redis.del(key);
  }

  // 缓存失效模式：写入时删除缓存
  async writeThrough(key, value, fetchFn, ttl = 3600) {
    await this.redis.del(key);
    await fetchFn(value);
    await this.set(key, value, ttl);
  }
}

// 使用示例
const cache = new CacheService(redis, logger);

// 获取用户信息
const user = await cache.get(
  `user:${userId}`,
  () => db.user.findById(userId),
  1800 // 30分钟缓存
);
```

### 2.3 缓存问题处理

```javascript
// 1. 缓存穿透：空值也缓存
async function getUserById(userId) {
  const key = `user:${userId}`;
  
  // 查缓存
  const cached = await redis.get(key);
  if (cached !== null) {
    return cached === 'NULL' ? null : JSON.parse(cached);
  }
  
  // 查数据库
  const user = await db.users.findById(userId);
  
  // 空值也缓存，避免穿透
  await redis.setex(key, 300, user ? JSON.stringify(user) : 'NULL');
  
  return user;
}

// 2. 缓存雪崩：随机过期时间
const ttl = baseTtl + Math.random() * 300; // 波动5分钟

// 3. 缓存击穿：互斥锁
async function getWithLock(key, fetchFn, ttl = 3600) {
  const lockKey = `lock:${key}`;
  
  // 尝试获取锁
  const acquired = await redis.set(lockKey, '1', 'EX', 10, 'NX');
  
  if (acquired) {
    try {
      const data = await fetchFn();
      await redis.setex(key, ttl, JSON.stringify(data));
      return data;
    } finally {
      await redis.del(lockKey);
    }
  } else {
    // 等待其他请求写入缓存
    await new Promise(r => setTimeout(r, 100));
    return redis.get(key).then(JSON.parse);
  }
}
```

---

## 三、集群方案

### 3.1 主从复制

```bash
# 主节点配置
# redis.conf
bind 0.0.0.0
port 6379
daemonize yes
requirepass yourpassword

# 从节点配置
# redis.conf
bind 0.0.0.0
port 6379
replicaof master-ip master-port
masterauth yourpassword

# 或者使用命令
redis-cli replicaof master-ip master-port
```

### 3.2 Redis Sentinel

```
┌─────────────────────────────────────────────────────────┐
│                   Redis Sentinel                          │
│                                                          │
│         ┌─────────────┐                                 │
│         │  Sentinel 1 │                                 │
│         │  (监控)     │                                 │
│         └──────┬──────┘                                 │
│                │                                          │
│    ┌───────────┼───────────┐                            │
│    ▼           ▼           ▼                             │
│ ┌──────┐   ┌──────┐   ┌──────┐                        │
│ │Master│   │ Slave │   │ Slave │  主从复制              │
│ └──────┘   └──────┘   └──────┘                        │
│    │                                               │
│    │ 监控                                         │
│    ▼                                               │
│ ┌─────────────┐                                    │
│ │  Sentinel 2  │                                    │
│ └─────────────┘                                    │
└─────────────────────────────────────────────────────────┘
```

### 3.3 Redis Cluster

```bash
# redis.conf (集群节点)
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000

# 创建集群
redis-cli --cluster create \
  192.168.1.1:6379 \
  192.168.1.2:6379 \
  192.168.1.3:6379 \
  192.168.1.4:6379 \
  192.168.1.5:6379 \
  192.168.1.6:6379 \
  --cluster-replicas 1
```

---

## 四、持久化

### 4.1 RDB快照

```bash
# 配置
save 900 1      # 900秒内1个key变化
save 300 10     # 300秒内10个key变化
save 60 10000   # 60秒内10000个key变化

# 手动触发
BGSAVE
SAVE

# 恢复
# 重启Redis自动加载dump.rdb
```

### 4.2 AOF日志

```bash
# 开启AOF
appendonly yes
appendfsync everysec  # 每秒同步（推荐）

# AOF重写（压缩）
BGREWRITEAOF
```

---

## 总结

| 知识点 | 关键点 |
|--------|--------|
| **数据类型** | String/Hash/List/ZSet各自适用场景 |
| **缓存策略** | Cache-Aside、失效模式 |
| **缓存问题** | 穿透/雪崩/击穿 |
| **集群** | 主从/Sentinel/Cluster |
| **持久化** | RDB/AOF |

**我的思考：**

Redis看似简单，但生产环境问题不少：

1. **容量规划** - 内存预估不足会导致OOM
2. **Key设计** - 合理的key命名和过期策略很重要
3. **监控告警** - 内存使用、连接数、命中率
4. **运维成本** - 集群模式比单机复杂很多

我的建议：**不要把Redis当数据库用，它是缓存**，数据要有兜底方案。

---

## 扩展阅读

- [数据库索引优化](/blog/database-index-optimization)
- [微服务架构](/blog/microservices-architecture)
- [消息队列RabbitMQ](/blog/rabbitmq-guide)

---

**有问题评论区见，点赞 👍**