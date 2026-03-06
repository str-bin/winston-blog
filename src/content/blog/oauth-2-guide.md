---
title: 'OAuth 2.0完全指南：第三方登录'
description: 'OAuth 2.0完全指南：授权流程、授权码模式、JWT、第三方登录'
pubDate: '2024-02-13'
tags: ['安全']
---

# OAuth 2.0完全指南

## 场景引入

"第三方登录怎么实现？"
"授权流程是怎样的？"
"Token怎么管理？"

**OAuth 2.0** 是行业标准的授权协议。

---

## 一、授权流程

```
┌─────────────────────────────────────────────────────────┐
│                 OAuth 2.0流程                           │
│                                                          │
│  用户 ──▶ 授权页面 ──▶ 授权 ──▶ 返回code              │
│                                      │                    │
│                                      ▼                    │
│  应用 ──▶ 用code换token ──▶ 返回access_token          │
│                                      │                    │
│                                      ▼                    │
│  用户 ──▶ 用token请求资源 ──▶ 返回数据                  │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 二、授权码模式

### 2.1 步骤

1. 用户访问授权页面
2. 用户授权
3. 返回授权码
4. 用授权码换Token
5. 用Token访问资源

---

## 三、实现示例

### 3.1 授权URL

```
https://oauth-provider.com/authorize?
  client_id=YOUR_CLIENT_ID&
  redirect_uri=YOUR_CALLBACK_URL&
  response_type=code&
  scope=read:user
```

### 3.2 换取Token

```bash
POST https://oauth-provider.com/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=AUTH_CODE&
client_id=YOUR_CLIENT_ID&
client_secret=YOUR_CLIENT_SECRET&
redirect_uri=YOUR_CALLBACK_URL
```

---

## 总结

OAuth 2.0是现代认证的基础！

**有问题评论区见！点赞 👍**