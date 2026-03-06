---
title: 'Docker Compose完全指南：本地开发环境'
description: 'Docker Compose完全指南：多服务编排、本地开发、CI/CD集成'
pubDate: '2024-02-04'
tags: ['基建']
---

# Docker Compose完全指南：本地开发环境

## 场景引入

"在我机器上能跑啊！"
"环境配置太麻烦了！"
"怎么一键启动所有服务？"

**Docker Compose** 就是来解决本地开发环境问题的。它能一键启动多个容器，定义服务间的依赖关系。

---

## 一、Docker Compose基础

### 1.1 安装

```bash
# Linux
sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# 验证
docker-compose --version
```

### 1.2 基础命令

```bash
# 启动所有服务
docker-compose up -d

# 查看服务状态
docker-compose ps

# 查看日志
docker-compose logs -f web

# 停止服务
docker-compose down

# 重新构建
docker-compose up -d --build

# 进入容器
docker-compose exec web sh
```

---

## 二、配置文件

### 2.1 docker-compose.yml

```yaml
version: '3.8'

services:
  # Web应用
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DB_HOST=postgres
      - REDIS_HOST=redis
    volumes:
      - .:/app
      - /app/node_modules
    depends_on:
      - postgres
      - redis
    command: npm run dev

  # 数据库
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  # Redis
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

  # Nginx反向代理
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - web

volumes:
  postgres-data:
  redis-data:
```

### 2.2 多环境配置

```yaml
# docker-compose.yml (基础)
services:
  web:
    image: myapp:latest

# docker-compose.override.yml (开发)
services:
  web:
    build: .
    volumes:
      - .:/app

# docker-compose.prod.yml (生产)
version: '3.8'
services:
  web:
    image: myapp:v1.0
    deploy:
      replicas: 3
```

---

## 三、本地开发

### 3.1 热重载

```yaml
services:
  web:
    volumes:
      - .:/app
      - /app/node_modules  # 保持node_modules
    environment:
      - CHOKIDAR_USEPOLLING=true  # 监听文件变化
```

### 3.2 数据库初始化

```yaml
services:
  postgres:
    volumes:
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
```

---

## 总结

| 命令 | 用途 |
|------|------|
| `up -d` | 后台启动 |
| `logs` | 查看日志 |
| `exec` | 进入容器 |
| `down` | 停止服务 |

**有问题评论区见！点赞 👍**