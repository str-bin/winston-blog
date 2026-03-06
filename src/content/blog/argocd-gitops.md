---
title: 'GitOps完全指南：ArgoCD实践'
description: 'GitOps实践：ArgoCD安装、配置、应用管理、回滚'
pubDate: '2024-02-08'
tags: ['基建']
---

# GitOps完全指南：ArgoCD实践

## 场景引入

"怎么实现声明式部署？"
"如何做到Git即基础设施？"
"环境之间怎么同步？"

**GitOps** 就是答案，而 ArgoCD 是最流行的 GitOps 工具。

---

## 一、GitOps概念

### 1.1 核心思想

```
┌─────────────────────────────────────────────────────────┐
│                   GitOps流程                              │
│                                                          │
│   Git仓库 ─────────────────────────────────────────▶   │
│   (声明式配置)                                          │
│         │                                                │
│         │ 自动同步                                        │
│         ▼                                                │
│   ArgoCD ──▶ Kubernetes集群                             │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 1.2 优势

- **单一真相来源** - Git是唯一真相
- **审计追溯** - 每次变更都有记录
- **回滚简单** - git revert即可
- **自动化** - 自动同步

---

## 二、ArgoCD安装

### 2.1 快速安装

```bash
# 安装ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 获取密码
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

---

## 三、应用配置

### 3.1 Application资源

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/myapp.git
    targetRevision: HEAD
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## 总结

GitOps让部署更安全、更简单！

**有问题评论区见！点赞 👍**