---
title: 'Kubernetes完全指南：Pod到生产级部署'
description: 'Kubernetes核心概念详解：Pod、Service、Deployment、ConfigMap、Secret到生产级部署策略'
pubDate: '2024-01-16'
tags: ['基建']
---

# Kubernetes完全指南：Pod到生产级部署

## 场景引入

"docker-compose up -d" 曾是你的日常，直到有一天——单机部署hold不住了。流量激增需要扩容，服务器故障需要高可用，不同环境需要不同配置。你开始怀念那个简单的单机部署...

**Kubernetes**（简称K8s）就是为解决这些问题而生的。它是Google开源的容器编排平台，能自动管理容器化应用的部署、扩缩容和运维。

本文将深入讲解K8s核心概念，带你从"会用"到"用好"。

---

## 一、核心架构

### 1.1 集群架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                      Kubernetes Cluster                          │
│                                                                  │
│  ┌──────────────┐                                                │
│  │   Master Node │  ┌─────────┐  ┌─────────┐  ┌─────────┐    │
│  │               │  │API Server│  │Scheduler│  │Controller│   │
│  │  Control Plane│  │etcd     │  │         │  │Manager   │    │
│  └──────────────┘  └─────────┘  └─────────┘  └─────────┘    │
│                              │                                   │
│         ┌────────────────────┼────────────────────┐           │
│         │                    │                    │           │
│  ┌──────┴──────┐     ┌──────┴──────┐     ┌──────┴──────┐    │
│  │ Worker Node 1│     │ Worker Node 2│     │ Worker Node 3│    │
│  │ ┌──────────┐ │     │ ┌──────────┐ │     │ ┌──────────┐ │    │
│  │ │  Pod     │ │     │ │  Pod     │ │     │ │  Pod     │ │    │
│  │ │ container│ │     │ │ container│ │     │ │ container│ │    │
│  │ └──────────┘ │     │ └──────────┘ │     │ └──────────┘ │    │
│  │ Kubelet     │     │ Kubelet     │     │ Kubelet     │    │
│  └─────────────┘     └─────────────┘     └─────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 核心组件

| 组件 | 作用 | 备注 |
|------|------|------|
| **API Server** | 集群统一入口 | REST API，负责认证、授权 |
| **Scheduler** | Pod调度 | 选择合适的节点运行Pod |
| **Controller Manager** | 控制器 | 维护集群状态 |
| **etcd** | 存储 | 集群所有数据 |
| **Kubelet** | 节点代理 | 负责Pod生命周期 |
| **Kube-proxy** | 网络代理 | Service负载均衡 |

---

## 二、Pod：最小调度单元

### 2.1 什么是Pod？

Pod是K8s中最小的部署单元，一个Pod可以包含一个或多个容器。

```yaml
# basic-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app-pod
  labels:
    app: my-app
    version: v1
spec:
  containers:
  - name: app
    image: myapp:1.0
    ports:
    - containerPort: 3000
    # 资源限制
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
      limits:
        memory: "256Mi"
        cpu: "500m"
    # 健康检查
    livenessProbe:
      httpGet:
        path: /health
        port: 3000
      initialDelaySeconds: 30
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /ready
        port: 3000
      initialDelaySeconds: 5
      periodSeconds: 5
    # 环境变量
    env:
    - name: NODE_ENV
      value: "production"
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: db.host
    # 敏感信息
    envFrom:
    - secretRef:
        name: app-secrets
```

### 2.2 Pod的生命周期

```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│ Pending │───▶│ Running │───▶│ Succeeded│   │ Failed  │    │ Unknown │
└─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘
     │              │              │              │              │
     ▼              ▼              ▼              ▼              ▼
  调度中       容器运行中     全部退出正常     容器失败        节点失联
```

**状态说明：**
- **Pending**：Pod已被调度，等待镜像拉取
- **Running**：至少一个容器运行中
- **Succeeded**：所有容器正常退出
- **Failed**：至少一个容器失败
- **Unknown**：无法获取Pod状态

---

## 三、Deployment：声明式更新

### 3.1 Deployment配置

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  # 副本数
  replicas: 3
  # 标签选择器
  selector:
    matchLabels:
      app: my-app
  # Pod模板
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: myapp:2.0
        ports:
        - containerPort: 3000
        # 滚动更新策略
        strategy:
          type: RollingUpdate
          rollingUpdate:
            maxSurge: 1        # 允许超出期望副本数
            maxUnavailable: 0  # 不允许不可用副本
```

### 3.2 滚动更新流程

```
时间 →

版本v1: [Pod1] [Pod2] [Pod3]     初始状态

版本v1: [Pod1] [Pod2] [Pod3]
版本v2:       [Pod4]              升级1个Pod

版本v1: [Pod1]       [Pod3]
版本v2: [Pod4] [Pod5]              继续升级

版本v1: 
版本v2: [Pod4] [Pod5] [Pod6]     全部升级完成
```

### 3.3 常用命令

```bash
# 部署应用
kubectl apply -f deployment.yaml

# 查看部署状态
kubectl rollout status deployment/my-app-deployment

# 查看Pod
kubectl get pods -l app=my-app

# 扩缩容
kubectl scale deployment my-app-deployment --replicas=5

# 滚动回滚
kubectl rollout undo deployment/my-app-deployment

# 查看历史版本
kubectl rollout history deployment/my-app-deployment
```

---

## 四、Service：服务发现与负载均衡

### 4.1 Service类型

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  # Service类型
  type: ClusterIP  # 集群内部IP（默认）
  # type: NodePort    # 暴露到节点IP
  # type: LoadBalancer # 外部负载均衡
  # type: ExternalName # 外部服务别名
  
  selector:
    app: my-app
  ports:
  - protocol: TCP
    port: 80        # Service端口
    targetPort: 3000 # Pod端口
    name: http
```

### 4.2 Service工作原理

```
┌──────────────────────────────────────────────────────┐
│                   Service                             │
│              my-app-service:80                       │
│                       │                               │
│           ┌───────────┼───────────┐                  │
│           ▼           ▼           ▼                  │
│      [Pod:3000]  [Pod:3000]  [Pod:3000]            │
│       10.0.1.5    10.0.1.6    10.0.1.7            │
└──────────────────────────────────────────────────────┘

kube-proxy 负责将请求负载分发到各个Pod
```

### 4.3 Ingress：HTTP/HTTPS路由

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-app-service
            port:
              number: 80
  - host: api.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
```

---

## 五、ConfigMap与Secret

### 5.1 ConfigMap：配置管理

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  # 普通配置
  DB_HOST: "postgres.default.svc.cluster.local"
  DB_PORT: "5432"
  LOG_LEVEL: "info"
  
  # 配置文件
  app.conf: |
    [server]
    port = 3000
    timeout = 30
    
    [database]
    pool_size = 10
```

**使用方式：**
```yaml
# 环境变量
env:
- name: DB_HOST
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: DB_HOST

# 挂载为文件
volumeMounts:
- name: config
  mountPath: /app/config
volumes:
- name: config
  configMap:
    name: app-config
```

### 5.2 Secret：敏感信息

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  # Base64编码后的值
  # echo -n "password" | base64
  DB_PASSWORD: cGFzc3dvcmQ=
  API_KEY: YXBpLWtleS1oZXJl
```

---

## 六、生产级配置

### 6.1 资源配额与限制

```yaml
# resource-quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: app-quota
spec:
  hard:
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
    pods: "20"
    services: "10"
```

### 6.2 HPA：自动扩缩容

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

---

## 总结

| 资源类型 | 作用 | 关键字段 |
|----------|------|----------|
| **Pod** | 最小调度单元 | containers, livenessProbe |
| **Deployment** | 声明式更新 | replicas, strategy |
| **Service** | 服务发现 | type, selector, ports |
| **Ingress** | HTTP路由 | rules, annotations |
| **ConfigMap** | 配置 | data |
| **Secret** | 敏感信息 | type, data |
| **HPA** | 自动扩缩容 | minReplicas, maxReplicas, metrics |

**我的思考：**

很多人觉得K8s太重，学習成本高。我的看法是：**如果你的应用不需要高可用、不需要快速扩缩容、不需要跨机器部署，那么docker-compose就够了**。

K8s的价值在于：
1. **自愈** - 容器挂了自动重启
2. **弹性** - 流量高峰自动扩容
3. **灰度发布** - 平滑版本切换
4. **服务发现** - 零配置内部通信

不要为了"云原生"而云原生，根据实际需求选择。

---

## 扩展阅读

- [Helm包管理器](/blog/helm-package-manager) - K8s应用打包
- [ArgoCD GitOps](/blog/argocd-gitops) - 声明式CD
- [Service Mesh](/blog/service-mesh-istio) - 服务网格

---

**有问题？评论区见！觉得有帮助请点赞 👍