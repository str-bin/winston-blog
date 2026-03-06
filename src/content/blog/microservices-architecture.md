---
title: '微服务架构完全指南：从理论到实践'
description: '微服务架构设计：服务拆分、API网关、服务发现、配置中心、熔断限流'
pubDate: '2024-01-31'
tags: ['基建']
---

# 微服务架构完全指南：从理论到实践

## 场景引入

"我们的单体应用太大了，改一个模块要测全量！"
"怎么实现服务间的低耦合？"
"服务挂了怎么不影响其他服务？"
"微服务到底适合什么场景？"

当单体应用变得臃肿，**微服务架构**就成了选择。但微服务不是银糖葫芦，有自己的复杂度。

本文将全面讲解微服务架构设计。

---

## 一、微服务基础

### 1.1 什么是微服务？

```
┌─────────────────────────────────────────────────────────┐
│               单体 vs 微服务                             │
│                                                          │
│  单体架构:                                              │
│  ┌─────────────────────────────────────────────┐       │
│  │  Web层 │  业务层 │  数据访问层 │  数据库   │       │
│  └─────────────────────────────────────────────┘       │
│                                                          │
│  微服务架构:                                            │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ 用户服务│ │ 订单服务│ │ 支付服务│ │ 商品服务│       │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘       │
│       │           │           │           │              │
│       └───────────┴───────────┴───────────┘              │
│                     API Gateway                          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 1.2 优缺点

| 优点 | 缺点 |
|------|------|
| 独立部署 | 运维复杂 |
| 技术灵活 | 分布式事务 |
| 独立扩展 | 服务发现 |
| 容错性好 | 网络延迟 |
| 快速迭代 | 数据一致性 |

---

## 二、服务拆分

### 2.1 拆分原则

```
┌─────────────────────────────────────────────────────────┐
│                   服务拆分维度                            │
│                                                          │
│  1. 业务边界        2. 数据边界                         │
│     订单模块 ──────▶ 订单数据库                         │
│     用户模块 ──────▶ 用户数据库                         │
│                                                          │
│  3. 变更频率        4. 团队组织                          │
│     经常变 ───────▶ 独立服务                            │
│     不常变 ───────▶ 合并                                │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 2.2 拆分策略

```javascript
// 按业务能力拆分
services: [
  'user-service',      // 用户服务
  'order-service',     // 订单服务
  'payment-service',   // 支付服务
  'product-service',   // 商品服务
  'notification-service' // 通知服务
]

// 按子域拆分（DDD）
domains: [
  { name: 'order', services: ['order-api', 'order-query'] },
  { name: 'user', services: ['user-api', 'user-auth'] }
]
```

---

## 三、API网关

### 3.1 网关职责

```
┌─────────────────────────────────────────────────────────┐
│                    API Gateway                           │
│                                                          │
│  ┌─────────────────────────────────────────────────┐   │
│  │                   网关层                          │   │
│  │  • 请求路由        • 认证授权                      │   │
│  │  • 限流熔断        • 日志监控                      │   │
│  │  • 协议转换        • 负载均衡                      │   │
│  │  • 缓存策略        • 响应聚合                      │   │
│  └─────────────────────────────────────────────────┘   │
│                          │                              │
│     ┌──────────┬─────────┼─────────┬──────────┐         │
│     ▼          ▼         ▼         ▼          ▼         │
│  [用户]     [订单]     [商品]     [支付]     [通知]     │
└─────────────────────────────────────────────────────────┘
```

### 3.2 技术选型

| 网关 | 特点 |
|------|------|
| **Kong** | 插件丰富，性能好 |
| **Nginx** | 高性能，稳定 |
| **APISIX** | 云原生，动态配置 |
| **Spring Cloud Gateway** | Java生态 |

---

## 四、服务发现

### 4.1 Eureka/Consul

```yaml
# Spring Cloud Eureka
eureka:
  client:
    service-url:
      defaultZone: http://eureka-server:8761/eureka/
  instance:
    prefer-ip-address: true
    lease-renewal-interval-in-seconds: 10

# Consul
consul:
  host: localhost
  port: 8500
```

### 4.2 DNS发现

```bash
# Kubernetes服务发现
# 服务名自动DNS解析
# my-service.namespace.svc.cluster.local

# 服务间调用
http://user-service/api/users
http://order-service/api/orders
```

---

## 五、配置中心

### 5.1 Apollo配置

```java
// 注入配置
@Value("${spring.datasource.url}")
private String datasourceUrl;

// 动态配置
@Configuration
public class AppConfig {
    @RefreshScope
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

### 5.2 配置分层

```yaml
# application.yml (公共配置)
spring:
  datasource:
    url: ${DB_URL}

# application-dev.yml (开发)
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/dev

# application-prod.yml (生产)
spring:
  datasource:
    url: ${DB_URL_PROD}
```

---

## 六、熔断与限流

### 6.1 熔断器

```java
// Spring Cloud Circuit Breaker
@CircuitBreaker(name = "userService", fallbackMethod = "fallback")
public User getUser(Long id) {
    return userClient.getUser(id);
}

public User fallback(Long id, Exception e) {
    return User.builder()
        .id(id)
        .name("默认用户")
        .build();
}
```

### 6.2 限流策略

```yaml
# Spring Cloud Gateway限流
spring:
  cloud:
    gateway:
      routes:
        - id: api
          uri: lb://user-service
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter:
                  burst-capacity: 100
                  replenish-rate: 10
```

---

## 七、分布式事务

### 7.1 Seata模式

```java
// AT模式
@GlobalTransactional
public void createOrder(Order order) {
    // 1. 扣减库存
    inventoryService.decrease(order.getItems());
    
    // 2. 创建订单
    orderMapper.insert(order);
    
    // 3. 扣减余额
    accountService.decrease(order.getUserId(), order.getTotal());
}
```

### 7.2 消息事务

```java
// 可靠消息
@Transactional
public void createOrder(Order order) {
    // 1. 创建订单（待支付状态）
    orderMapper.insert(order);
    
    // 2. 发送延迟消息
    rocketMQTemplate.asyncSend("order-timeout", order.getId(), callback);
}

// 消费者
@RocketMQMessageListener(topic = "order-timeout")
public void handleTimeout(Long orderId) {
    Order order = orderMapper.selectById(orderId);
    if (order.getStatus().equals("待支付")) {
        orderMapper.updateStatus(orderId, "已取消");
    }
}
```

---

## 总结

| 模块 | 内容 |
|------|------|
| **拆分原则** | 业务边界、数据边界 |
| **API网关** | 路由、认证、限流 |
| **服务发现** | Eureka/Consul |
| **配置中心** | Apollo |
| **熔断限流** | CircuitBreaker |
| **分布式事务** | Seata/消息 |

**我的思考：**

微服务不是银糖葫芦：

1. **复杂度高** - 需要完善的基础设施
2. **团队要求** - 需要DevOps能力
3. **不要过度拆分** - 根据团队规模

建议：**从小处开始，先拆非核心服务**。

---

## 扩展阅读

- [Kubernetes部署](/blog/kubernetes-complete-guide)
- [服务网格Istio](/blog/service-mesh-istio)
- [Docker容器化](/blog/docker-complete-guide)

---

**有问题评论区见！点赞 👍**