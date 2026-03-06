---
title: 'Nginx完全指南：配置、优化与安全'
description: 'Nginx从入门到生产：反向代理、负载均衡、缓存配置、HTTPS优化、安全防护'
pubDate: '2024-01-24'
tags: ['基建']
---

# Nginx完全指南：配置、优化与安全

## 场景引入

"为什么我们的网站访问这么慢？"
"如何配置HTTPS？"
"怎么实现负载均衡？"
"怎么防止DDoS攻击？"

如果你需要部署Web服务，**Nginx** 一定是你的首选。它高性能、低内存、配置灵活，是全球最流行的Web服务器。

本文将全面讲解Nginx核心功能到生产级配置。

---

## 一、Nginx基础

### 1.1 安装与目录结构

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nginx

# CentOS/RHEL
sudo yum install nginx

# 目录结构
/etc/nginx/          # 配置目录
├── nginx.conf       # 主配置
├── conf.d/          # 自定义配置
├── sites-enabled/   # 启用的站点
├── sites-available/# 可用站点
└── snippets/       # 代码片段
```

### 1.2 基础配置

```nginx
# /etc/nginx/nginx.conf
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /run/nginx.pid;

events {
    worker_connections 1024;
    use epoll;           # Linux推荐
    multi_accept on;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # 日志格式
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main;

    # 性能优化
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;

    # Gzip压缩
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
}
```

---

## 二、反向代理

### 2.1 基础配置

```nginx
# /etc/nginx/conf.d/proxy.conf
server {
    listen server_name api 80;
   .example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        
        # 传递真实IP
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 超时设置
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;

        # 缓冲设置
        proxy_buffering on;
        proxy_buffer_size 4k;
        proxy_buffers 8 4k;
    }
}
```

### 2.2 WebSocket支持

```nginx
location /ws {
    proxy_pass http://127.0.0.1:3000;
    
    # WebSocket必需的headers
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    
    # 超时时间要更长
    proxy_read_timeout 86400;
}
```

### 2.3 负载均衡

```nginx
# upstream定义后端服务器池
upstream backend {
    # 轮询（默认）
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
    server 10.0.0.3:3000;
    
    # 加权轮询
    # server 10.0.0.1:3000 weight=3;
    # server 10.0.0.2:3000 weight=1;
    
    # IP哈希（同一IP访问同一服务器）
    # ip_hash;
    
    # 最少连接
    # least_conn;
    
    # 健康检查
    # server 10.0.0.1:3000 max_fails=3 fail_timeout=30s;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://backend;
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## 三、静态资源与缓存

### 3.1 静态文件服务

```nginx
server {
    listen 80;
    server_name static.example.com;
    root /var/www/static;
    index index.html;

    # 禁用日志以提升性能
    access_log off;

    # 开启sendfile
    sendfile on;
    tcp_nopush on;

    # 默认缓存策略
    location / {
        try_files $uri $uri/ =404;
    }

    # 静态资源直接返回
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        # 不记录请求
        access_log off;
        
        # 添加缓存头
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

### 3.2 代理缓存配置

```nginx
# 开启代理缓存
proxy_cache_path /var/cache/nginx levels=1:2 
                 keys_zone=api_cache:10m 
                 max_size=1g 
                 inactive=60m 
                 use_temp_path=off;

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://backend;
        
        # 使用缓存
        proxy_cache api_cache;
        proxy_cache_key "$scheme$request_method$host$request_uri";
        proxy_cache_valid 200 10m;
        proxy_cache_valid 404 1m;
        
        # 条件请求
        proxy_cache_use_stale error timeout http_500 http_502 http_503 http_504;
        proxy_cache_background_update on;
        proxy_cache_lock on;
        
        # 添加缓存状态头
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

---

## 四、HTTPS配置

### 4.1 SSL证书配置

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    # 证书配置
    ssl_certificate /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/example.com.key;

    # SSL协议和加密套件
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';
    ssl_prefer_server_ciphers off;

    # HSTS（强制HTTPS）
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;
}
```

### 4.2 HTTP重定向到HTTPS

```nginx
# HTTP服务器重定向到HTTPS
server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}
```

### 4.3 强制HTTPS

```nginx
# 某些端点必须HTTPS
location /api {
    # 强制HTTPS
    if ($scheme != 'https') {
        return 301 https://$server_name$request_uri;
    }
    
    proxy_pass http://backend;
}
```

---

## 五、安全防护

### 5.1 基础安全Headers

```nginx
server {
    # 防止点击劫持
    add_header X-Frame-Options "SAMEORIGIN" always;
    
    # XSS防护
    add_header X-XSS-Protection "1; mode=block" always;
    
    # 内容类型 sniffing
    add_header X-Content-Type-Options "nosniff" always;
    
    # 引用策略
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    
    # 权限策略
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
}
```

### 5.2 限流配置

```nginx
# 限流区域定义
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

server {
    location /api/ {
        # 限制请求速率
        limit_req zone=api_limit burst=20 nodelay;
        
        # 返回429时的显示
        limit_req_status 429;
        
        proxy_pass http://backend;
    }
}
```

### 5.3 防止常见攻击

```nginx
# 禁止访问隐藏文件
location ~ /\. {
    deny all;
    access_log off;
    log_not_found off;
}

# 禁止访问敏感文件
location ~ /\.(htaccess|htpasswd|git|env|DS_Store) {
    deny all;
}

# 限制IP访问
location /admin {
    allow 192.168.1.0/24;
    allow 10.0.0.0/8;
    deny all;
    
    proxy_pass http://backend;
}
```

---

## 六、性能优化

### 6.1 Gzip压缩

```nginx
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 6;
gzip_min_length 1024;
gzip_types text/plain text/css text/xml application/json 
           application/javascript application/xml+rss 
           application/atom+xml image/svg+xml;
```

### 6.2 缓冲区优化

```nginx
# 客户端缓冲区
client_body_buffer_size 10k;
client_header_buffer_size 1k;
client_max_body_size 8m;
large_client_header_buffers 4 8k;

# 代理缓冲区
proxy_buffer_size 4k;
proxy_buffers 8 4k;
proxy_busy_buffers_size 8k;
```

### 6.3 连接复用

```nginx
# 保持连接
keepalive_timeout 65;
keepalive_requests 100;

# 上游服务器保持连接
upstream backend {
    server 10.0.0.1:3000;
    keepalive 32;
}

location / {
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_pass http://backend;
}
```

---

## 总结

| 功能 | 关键配置 |
|------|----------|
| **反向代理** | proxy_pass, proxy_set_header |
| **负载均衡** | upstream, 轮询/加权/ip_hash |
| **缓存** | proxy_cache, expires |
| **HTTPS** | ssl_certificate, HSTS |
| **安全** | 限流, headers, IP限制 |
| **性能** | gzip, buffer, keepalive |

**我的思考：**

Nginx配置看似简单，但生产环境要注意：

1. **安全** - 基础headers要加，限流要配
2. **性能** - 静态资源缓存、Gzip压缩
3. **监控** - 监控错误日志，及时发现问题
4. **备份** - 修改配置前先备份

建议：**使用配置检查工具** `nginx -t` **再reload**。

---

## 扩展阅读

- [负载均衡原理](/blog/load-balancing-guide)
- [HTTPS与TLS](/blog/https-tls)
- [CDN优化指南](/blog/cdn-optimization)

---

**有问题评论区见！点赞 👍**