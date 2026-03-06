---
title: 'Docker完全指南：从入门到生产环境实践'
description: 'Docker容器化技术完整指南，涵盖镜像、容器、网络、存储到生产级部署'
pubDate: '2024-01-15'
tags: ['基建']
---

# Docker完全指南：从入门到生产环境实践

## 场景引入

凌晨3点，运维小王被电话吵醒："生产环境又挂了，测试环境明明没问题啊！"——这已经是本月第7次了。明明在本地跑得好好的代码，部署到服务器就出问题：版本不对、依赖冲突、环境差异...

如果你也经历过这种"在我机器上能跑"的困境，Docker正是为你准备的。它能让你**打包应用及其全部依赖**，实现"一次构建，到处运行"。

本文将系统讲解Docker核心概念到生产级实践，帮助你从0到1掌握容器化技术。

---

## 一、Docker核心概念

### 1.1 什么是Docker？

Docker是一个开源的容器化平台，让你可以把应用及其依赖打包成轻量级的容器。

```
┌─────────────────────────────────────────────────────────┐
│                    传统部署模式                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │  应用A   │  │  应用B   │  │  应用C   │   依赖地狱  │
│  │ Python3.8│  │ Node.js14│  │  Java17  │   环境冲突  │
│  └──────────┘  └──────────┘  └──────────┘            │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                    Docker容器模式                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │ 容器A    │  │ 容器B    │  │ 容器C    │   隔离独立  │
│  │ Python3.8│  │ Node.js14│  │  Java17  │   快速启动  │
│  └──────────┘  └──────────┘  └──────────┘            │
│  ┌──────────────────────────────────────────────┐     │
│  │              Docker Engine                    │     │
│  └──────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────┘
```

### 1.2 核心组件

| 组件 | 说明 |
|------|------|
| **Image（镜像）** | 模板只读，类似于面向对象的类 |
| **Container（容器）** | 镜像的运行实例，类似于对象 |
| **Registry（仓库）** | 存储和分发镜像的地方（Docker Hub、私有仓库） |
| **Dockerfile** | 构建镜像的配置文件 |

---

## 二、Dockerfile最佳实践

### 2.1 基础镜像选择

```dockerfile
# ❌ 不推荐：使用latest标签，版本不可控
FROM node:latest

# ✅ 推荐：指定具体版本
FROM node:18-alpine

# alpine镜像体积小（约5MB），适合生产
# 如果需要更多工具，可以使用18-slim（约170MB）
```

### 2.2 多阶段构建

```dockerfile
# 阶段1：构建
FROM node:18-alpine AS builder

# 设置工作目录
WORKDIR /app

# 复制依赖文件，先安装依赖，利用Docker缓存
COPY package*.json ./
RUN npm ci --only=production

# 复制源代码
COPY . .

# 构建应用
RUN npm run build

# 阶段2：运行 - 使用更小的基础镜像
FROM node:18-alpine AS production

# 创建非root用户，提升安全性
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# 从builder阶段复制构建产物
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app/package.json ./

# 切换到非root用户
USER nodejs

# 暴露端口
EXPOSE 3000

# 启动命令
CMD ["node", "dist/main.js"]
```

**关键优化点：**
- `WORKDIR /app` - 设置工作目录
- `COPY package*.json` 先复制再安装 - 利用缓存
- `--chown=nodejs:nodejs` - 改变文件所有者
- `USER nodejs` - 使用非root用户运行

### 2.3 .dockerignore文件

```
# 排除不需要的文件，减少构建上下文
node_modules
npm-debug.log
.git
.gitignore
README.md
.env*
*.md
dist/
coverage/
.vscode/
.idea/
```

---

## 三、Docker Compose编排

### 3.1 docker-compose.yml

```yaml
version: '3.8'

services:
  # Web应用
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DB_HOST=postgres
      - REDIS_HOST=redis
    depends_on:
      - postgres
      - redis
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    networks:
      - app-network

  # PostgreSQL数据库
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    restart: unless-stopped
    networks:
      - app-network

  # Redis缓存
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data
    restart: unless-stopped
    networks:
      - app-network

  # Nginx反向代理
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - web
    restart: unless-stopped
    networks:
      - app-network

volumes:
  postgres-data:
  redis-data:

networks:
  app-network:
    driver: bridge
```

### 3.2 常用命令

```bash
# 启动所有服务
docker-compose up -d

# 查看服务状态
docker-compose ps

# 查看日志
docker-compose logs -f web

# 停止所有服务
docker-compose down

# 重新构建并启动
docker-compose up -d --build

# 进入容器
docker-compose exec web sh

# 扩容（需要配置replicas）
docker-compose up -d --scale web=3
```

---

## 四、网络与存储

### 4.1 网络模式

```bash
# 查看网络
docker network ls

# 创建自定义网络
docker network create my-network

# 容器间通信（使用网络名称作为hostname）
# web容器可以通过 postgres:5432 访问postgres容器
```

### 4.2 数据持久化

```yaml
# volumes示例
volumes:
  # 命名卷 - 推荐
  - postgres-data:/var/lib/postgresql/data
  
  # 绑定挂载 - 用于开发环境
  - ./local-path:/container-path
  
  # 只读挂载
  - ./config:/etc/config:ro
```

---

## 五、生产环境注意事项

### 5.1 安全最佳实践

```dockerfile
# 使用非root用户
RUN adduser -S appuser -u 1000
USER appuser

# 不在镜像中存储敏感信息
# 使用环境变量或密钥管理服务

# 定期更新基础镜像安全补丁
# 使用 Docker Scout 或 Trivy 扫描漏洞
```

### 5.2 资源限制

```yaml
services:
  web:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
```

---

## 总结

本文涵盖了Docker从入门到生产实践的核心内容：

| 知识点 | 关键点 |
|--------|--------|
| **镜像构建** | 多阶段构建、利用缓存、非root用户 |
| **容器编排** | docker-compose声明式配置 |
| **网络** | 容器间通过服务名通信 |
| **存储** | 命名卷实现数据持久化 |
| **安全** | 漏洞扫描、资源限制、密钥管理 |

**适用场景：**
- 微服务架构
- 持续集成/持续部署
- 开发环境标准化
- 跨平台应用部署

---

## 相关推荐

- [Kubernetes完全指南](/blog/kubernetes-basics) - 容器编排进阶
- [CI/CD完整指南](/blog/cicd-complete-guide) - 自动化部署
- [Docker Compose进阶](/blog/docker-compose-advanced) - 复杂架构编排

---

如果你觉得这篇文章有帮助，**点赞 👍、收藏 📁、转发 ➕**，也欢迎在评论区分享你的Docker使用经验！

有问题？评论区见！