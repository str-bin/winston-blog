---
title: '监控体系完全指南：Prometheus与Grafana'
description: '监控系统设计：指标采集、告警规则、可视化面板、告警通知'
pubDate: '2024-02-03'
tags: ['基建']
---

# 监控体系完全指南：Prometheus与Grafana

## 场景引入

"服务挂了用户才知道？"
"为什么CPU 100%了才收到告警？"
"怎么知道系统健康不健康？"
"监控怎么配置才合理？"

没有监控的运维就是在**裸奔**。本文将教你构建完整的监控体系。

---

## 一、监控体系概述

### 1.1 监控四大支柱

```
┌─────────────────────────────────────────────────────────┐
│                   监控四大支柱                             │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐│
│  │  指标监控  │  │  日志监控  │  │  链路追踪  │  │  告警管理  ││
│  │ Prometheus│  │    ELK    │  │   Jaeger  │  │ Alertmanager││
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘│
│                                                          │
│  指标: 数值型数据（CPU、内存、请求数）                    │
│  日志: 文本型数据（应用日志、访问日志）                   │
│  链路: 请求调用链（分布式追踪）                           │
│  告警: 异常通知                                         │
└─────────────────────────────────────────────────────────┘
```

### 1.2 USE方法

| 指标 | 说明 |
|------|------|
| **Utilization** | 利用率（CPU使用率） |
| **Saturation** | 饱和度（队列长度） |
| **Errors** | 错误率（5xx错误） |

---

## 二、Prometheus

### 2.1 基础配置

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'myservice'
    metrics_path: '/metrics'
    static_configs:
      - targets: ['myservice:3000']
```

### 2.2 指标类型

```javascript
// Counter（计数器）
// 只增不减
http_requests_total{method="GET",status="200"} 12345
http_requests_total{method="POST",status="201"} 5678

// Gauge（仪表盘）
// 可增可减
cpu_usage{host="server1"} 45.6
memory_usage{host="server1"} 78.2

// Histogram（直方图）
// 分布统计
http_request_duration_seconds_bucket{le="0.1"} 100
http_request_duration_seconds_bucket{le="0.5"} 150

// Summary（摘要）
// 分位数
http_request_duration_seconds{quantile="0.5"} 0.05
http_request_duration_seconds{quantile="0.9"} 0.1
```

### 2.3 应用埋点

```javascript
const promClient = require('prom-client');

// 创建注册表
const register = new promClient.Registry();

// 添加默认指标
promClient.collectDefaultMetrics({ register });

// 自定义Counter
const httpRequestsTotal = new promClient.Counter({
  name: 'http_requests_total',
  help: 'HTTP请求总数',
  labelNames: ['method', 'status', 'path'],
  registers: [register]
});

// 使用
app.use((req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    httpRequestsTotal.inc({
      method: req.method,
      status: res.statusCode,
      path: req.route?.path || req.path
    });
  });
  
  next();
});
```

---

## 三、Grafana

### 3.1 面板配置

```json
// 面板JSON（部分）
{
  "title": "服务健康监控",
  "type": "stat",
  "gridPos": {"x": 0, "y": 0, "w": 6, "h": 4},
  "targets": [
    {
      "expr": "up{job='myservice'}",
      "legendFormat": "{{instance}}"
    }
  ],
  "fieldConfig": {
    "defaults": {
      "mappings": [
        {"options": {"0": {"color": "red", "text": "Down"}},
        {"options": {"1": {"color": "green", "text": "Up"}}}
      ]
    }
  }
}
```

### 3.2 常用查询

```promql
# CPU使用率
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 内存使用率
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100

# 请求QPS
sum(rate(http_requests_total[5m]))

# P99延迟
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# 错误率
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) * 100
```

---

## 四、告警规则

### 4.1 告警配置

```yaml
# alerting.yml
groups:
  - name: service-alerts
    rules:
      # 服务宕机
      - alert: ServiceDown
        expr: up{job="myservice"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "服务宕机: {{ $labels.instance }}"
          
      # CPU过高
      - alert: HighCPU
        expr: cpu_usage > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "CPU使用率过高: {{ $value }}%"
          
      # 错误率过高
      - alert: HighErrorRate
        expr: error_rate > 5
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "错误率过高: {{ $value }}%"
```

### 4.2 通知配置

```yaml
# alertmanager.yml
route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'default'

receivers:
  - name: 'default'
    email_configs:
      - to: 'team@example.com'
        send_resolved: true
        
  - name: 'critical'
    slack_configs:
      - channel: '#alerts'
        send_resolved: true
        
  - name: 'pager'
    webhook_configs:
      - url: 'http://pagerduty-webhook/pager'
```

---

## 五、实战面板

### 5.1 服务概览面板

```
┌─────────────────────────────────────────────────────────┐
│                   服务健康面板                            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────────┐ ┌─────────────────┐              │
│  │ 服务状态        │ │ 请求QPS         │              │
│  │ ● 绿色 Running  │ │   1,234/s      │              │
│  └─────────────────┘ └─────────────────┘              │
│                                                         │
│  ┌──────────────────────────────────────┐              │
│  │           请求延迟 (P50/P95/P99)      │              │
│  │  ████░░░░░░████░░░░░░░░░░░░░░░░░░  │              │
│  └──────────────────────────────────────┘              │
│                                                         │
│  ┌────────────────────┐ ┌────────────────────┐         │
│  │   错误率趋势       │ │   资源使用         │         │
│  │   ▄▄░░░░░░░░░░    │ │ CPU: 45%          │         │
│  └────────────────────┘ │ MEM: 2.1G         │         │
│                        └────────────────────┘         │
└─────────────────────────────────────────────────────────┘
```

---

## 总结

| 模块 | 工具 |
|------|------|
| **指标采集** | Prometheus |
| **可视化** | Grafana |
| **告警** | AlertManager |
| **导出器** | node-exporter |

**我的思考：**

监控建议：

1. **指标先行** - 先监控核心指标
2. **告警分级** - 避免告警疲劳
3. **持续优化** - 根据业务调整阈值
4. **可观测性** - 日志+指标+链路

---

## 扩展阅读

- [ELK日志系统](/blog/elk-guide)
- [服务网格](/blog/service-mesh-istio)
- [Kubernetes监控](/blog/kubernetes-monitoring)

---

**有问题评论区见！点赞 👍**