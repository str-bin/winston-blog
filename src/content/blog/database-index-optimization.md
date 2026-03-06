---
title: '数据库索引优化：让SQL飞起来'
description: '数据库索引完全指南：B+Tree、索引类型、SQL优化、慢查询分析'
pubDate: '2024-01-29'
tags: ['基建']
---

# 数据库索引优化：让SQL飞起来

## 场景引入

"为什么这个查询这么慢？"
"表只有100万数据，怎么查了5秒？"
"加了索引怎么还是慢？"
"OR为什么导致全表扫描？"

数据库是应用的核心，**索引**是查询优化的关键。本文将深入讲解索引原理与优化技巧。

---

## 一、索引基础

### 1.1 什么是索引？

```
┌─────────────────────────────────────────────────────────┐
│                   索引 vs 全表扫描                        │
│                                                          │
│  无索引（全表扫描）:                                     │
│  查找 "张三" ──▶ 逐行比对 ──▶ 100万次                    │
│                                                          │
│  有索引（B+Tree）:                                       │
│  查找 "张三" ──▶ 索引定位 ──▶ 3-4次 ──▶ 获取数据        │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 1.2 B+Tree原理

```
┌─────────────────────────────────────────────────────────┐
│                   B+Tree索引结构                         │
│                                                          │
│                        [15|30|45]                        │
│                       /    |    \                       │
│              [5|10]   [20|25]   [50|55]                │
│             /   \     /   \     /   \                  │
│            记录   记录   记录   记录  记录             │
│                                                          │
│  特点:                                                  │
│  - 平衡树，高度一般2-4层                                │
│  - 叶子节点存储所有数据（聚集索引）                      │
│  - 叶子节点链表相连                                     │
└─────────────────────────────────────────────────────────┘
```

---

## 二、索引类型

### 2.1 主键索引 vs 唯一索引

```sql
-- 主键索引
CREATE TABLE users (
    id INT PRIMARY KEY,  -- 主键索引，唯一且非空
    name VARCHAR(50)
);

-- 唯一索引
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE  -- 唯一索引
);

-- 单独创建唯一索引
CREATE UNIQUE INDEX idx_email ON users(email);
```

### 2.2 单列索引 vs 复合索引

```sql
-- 单列索引
CREATE INDEX idx_name ON users(name);

-- 复合索引（最左前缀原则）
CREATE INDEX idx_name_age ON users(name, age);

-- 复合索引的查询顺序
SELECT * FROM users WHERE name = '张三';      -- ✅ 使用索引
SELECT * FROM users WHERE age = 25;           -- ❌ 不使用索引
SELECT * FROM users WHERE name = '张三' AND age = 25;  -- ✅ 使用索引
SELECT * FROM users WHERE name = '张三' OR age = 25;   -- ❌ 部分使用
```

### 2.3 索引失效场景

```sql
-- ❌ 使用函数
SELECT * FROM users WHERE LOWER(name) = 'zhangsan';

-- ❌ 使用运算符
SELECT * FROM users WHERE age + 1 = 26;

-- ❌ 使用LIKE以%开头
SELECT * FROM users WHERE name LIKE '%zhang';

-- ❌ 类型不匹配
SELECT * FROM users WHERE name = 123;  -- name是VARCHAR

-- ❌ OR条件
SELECT * FROM users WHERE name = '张三' OR age = 25;

-- ❌ NOT条件
SELECT * FROM users WHERE age NOT IN (20, 30);
```

---

## 三、慢查询分析

### 3.1 EXPLAIN分析

```sql
-- 查看执行计划
EXPLAIN SELECT * FROM users WHERE name = '张三';

-- 结果字段说明
-- type: 连接类型（system > const > eq_ref > ref > range > index > all）
-- possible_keys: 可用索引
-- key: 实际使用索引
-- rows: 扫描行数
-- Extra: 额外信息（Using filesort, Using index等）
```

### 3.2 慢查询日志

```sql
-- 查看慢查询日志
SHOW VARIABLES LIKE 'slow_query_log%';

-- 开启慢查询日志
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;  -- 超过1秒记录
SET GLOBAL slow_query_log_file = '/var/log/mysql/slow.log';

-- 查看慢查询
SELECT * FROM mysql.slow_log ORDER BY start_time DESC LIMIT 10;
```

### 3.3 使用Performance Schema

```sql
-- 开启
UPDATE setup_instruments 
SET enabled = 'YES' 
WHERE name LIKE 'statement/%';

-- 查看最慢SQL
SELECT 
    digest_text,
    count_star,
    avg_timer_wait / 1000000000 AS avg_seconds
FROM events_statements_summary_by_digest
ORDER BY avg_timer_wait DESC
LIMIT 10;
```

---

## 四、SQL优化技巧

### 4.1 覆盖索引

```sql
-- 覆盖索引：查询的字段都在索引中
-- 创建覆盖索引
CREATE INDEX idx_name_age ON users(name, age);

-- 使用覆盖索引，无需回表
SELECT name, age FROM users WHERE name = '张三';
SELECT name FROM users WHERE name = '张三';

-- 无法使用覆盖索引，需要回表
SELECT * FROM users WHERE name = '张三';
SELECT email FROM users WHERE name = '张三';  -- email不在索引中
```

### 4.2 避免SELECT *

```sql
-- ❌ 不好
SELECT * FROM users WHERE id = 1;

-- ✅ 好：只查询需要的字段
SELECT id, name, email FROM users WHERE id = 1;

-- 优势：
-- 1. 减少网络传输
-- 2. 可能使用覆盖索引
-- 3. 降低内存使用
```

### 4.3 分页优化

```sql
-- ❌ 效率低：OFFSET大时
SELECT * FROM users ORDER BY id LIMIT 1000000, 10;

-- ✅ 方案1：基于ID分页
SELECT * FROM users WHERE id > 1000000 ORDER BY id LIMIT 10;

-- ✅ 方案2：游标分页
SELECT * FROM users WHERE id > :lastId ORDER BY id LIMIT 10;

-- ✅ 方案3：记录总数缓存
-- 第一次查询总数，后续只查分页
```

### 4.4 JOIN优化

```sql
-- ❌ 小表驱动大表
SELECT * FROM orders o 
LEFT JOIN users u ON o.user_id = u.id 
WHERE u.status = 'active';

-- ✅ 大表驱动小表
SELECT * FROM users u 
INNER JOIN orders o ON o.user_id = u.id 
WHERE u.status = 'active';

-- 确保被驱动表有索引
CREATE INDEX idx_orders_user_id ON orders(user_id);
```

---

## 五、实战案例

### 5.1 案例：用户查询优化

```sql
-- 原始：3.5秒
SELECT u.*, o.order_count 
FROM users u 
LEFT JOIN (
    SELECT user_id, COUNT(*) as order_count 
    FROM orders 
    WHERE created_at > '2024-01-01'
    GROUP BY user_id
) o ON u.id = o.user_id
WHERE u.status = 'active'
ORDER BY o.order_count DESC
LIMIT 100;

-- 优化1：添加复合索引
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

-- 优化2：改写SQL
SELECT u.*, 
    (SELECT COUNT(*) FROM orders o 
     WHERE o.user_id = u.id AND o.created_at > '2024-01-01') as order_count
FROM users u
WHERE u.status = 'active'
ORDER BY order_count DESC
LIMIT 100;

-- 优化后：0.1秒
```

### 5.2 案例：分页查询

```sql
-- 原始：每次查询2秒
SELECT * FROM products 
WHERE category_id = 1 
ORDER BY id DESC 
LIMIT 20 OFFSET 10000;

-- 优化：使用游标
-- 第一次
SELECT * FROM products 
WHERE category_id = 1 
ORDER BY id DESC 
LIMIT 20;

-- 后续（传入上次最后一个ID）
SELECT * FROM products 
WHERE category_id = 1 AND id < :lastId
ORDER BY id DESC 
LIMIT 20;

-- 优化后：0.05秒
```

---

## 六、索引设计原则

### 6.1 何时创建索引

| 场景 | 建议 |
|------|------|
| **WHERE条件** | 经常作为过滤条件的列 |
| **JOIN** | 经常用于JOIN的列 |
| **ORDER BY** | 经常排序的列 |
| **覆盖索引** | SELECT的列 |
| **高区分度** | 区分度高的列（如ID） |

### 6.2 何时不建索引

| 场景 | 原因 |
|------|------|
| **低区分度** | 性别、状态等 |
| **频繁更新** | 更新时维护索引开销大 |
| **小表** | 全表扫描可能更快 |
| **TEXT/BLOB** | 索引过大 |

---

## 总结

| 知识点 | 关键点 |
|--------|--------|
| **B+Tree** | 平衡树，高效查找 |
| **复合索引** | 最左前缀原则 |
| **失效场景** | 函数、LIKE %、OR |
| **EXPLAIN** | 分析执行计划 |
| **覆盖索引** | 无需回表 |

**我的思考：**

索引优化常见误区：

1. **索引越多越好** - 写入变慢
2. **建立了就能用** - 注意最左前缀
3. **只看查询** - 也要考虑写入性能
4. **不做测试** - 用EXPLAIN验证

---

## 扩展阅读

- [MySQL主从复制](/blog/mysql-replication)
- [数据库设计规范](/blog/database-design-guide)
- [Redis缓存策略](/blog/redis-complete-guide)

---

**有问题评论区见！点赞 👍**