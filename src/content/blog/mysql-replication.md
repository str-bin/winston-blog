---
title: 'MySQL主从复制：数据库高可用'
description: 'MySQL主从复制：配置、同步原理、读写分离'
pubDate: '2024-02-09'
tags: ['基建']
---

# MySQL主从复制

## 场景引入

"数据库怎么实现高可用？"
"怎么分散读压力？"
"怎么做数据备份？"

**主从复制**是MySQL高可用的基础。

---

## 一、复制原理

### 1.1 架构

```
┌─────────────┐        复制         ┌─────────────┐
│   Master    │ ──────────────────▶ │    Slave    │
│  (主库)     │    Binlog          │   (从库)    │
└─────────────┘                    └─────────────┘
     │
   写入
     │
   ▼
┌─────────────┐
│   数据      │
└─────────────┘
```

### 1.2 同步流程

1. Master写Binlog
2. Slave IO线程拉取Binlog
3. Slave写入Relay Log
4. Slave SQL线程重放

---

## 二、配置步骤

### 2.1 Master配置

```ini
[mysqld]
server-id=1
log-bin=mysql-bin
binlog-do-db=mydb
```

### 2.2 Slave配置

```ini
[mysqld]
server-id=2
relay-log=relay-bin
read-only=1
```

---

## 总结

主从复制是数据库高可用的基础！

**有问题评论区见！点赞 👍**