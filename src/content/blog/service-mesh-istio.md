---
title: '服务网格完全指南：Istio实战'
description: 'Service Mesh服务网格：Istio安装、流量管理、安全、可观测性'
pubDate: '2024-02-10'
tags: ['基建']
---

# 服务网格完全指南：Istio实战

## 场景引入

"服务间通信怎么管理？"
"熔断、限流怎么做？"
"微服务安全怎么保证？"

**服务网格**就是来解决服务间通信问题的。

---

## 一、Istio架构

### 1.1 组件

```
┌─────────────────────────────────────────────────────────┐
│                    Istio架构                             │
│                                                          │
│  ┌─────────────────────────────────────────────────┐   │
│  │                   控制平面                       │   │
│  │   Pilot    │   Citadel   │   Galley            │   │
│  └─────────────────────────────────────────────────┘   │
│                                                          │
│  ┌─────────────────────────────────────────────────┐   │
│  │                   数据平面                       │   │
│  │      每个Pod一个Sidecar Proxy (Envoy)           │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

---

## 二、流量管理

### 2.1 VirtualService

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: myapp
spec:
  hosts:
  - myapp
  http:
  - route:
    - destination:
        host: myapp
        subset: v1
      weight: 80
    - destination:
        host: myapp
        subset: v2
      weight: 20
```

---

## 总结

服务网格让微服务通信更智能！

**有问题评论区见！点赞 👍**