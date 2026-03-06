---
title: 'GraphQL完全指南：API查询语言'
description: 'GraphQL完全指南：Schema、Resolver、Query、Mutation、订阅'
pubDate: '2024-02-12'
tags: ['网络']
---

# GraphQL完全指南

## 场景引入

"API返回字段太多/太少？"
"一个页面要调多个接口？"

**GraphQL** 让客户端决定返回什么数据。

---

## 一、对比REST

```
┌─────────────────────────────────────────────────────────┐
│               REST vs GraphQL                           │
│                                                          │
│  REST:                                                  │
│  GET /users/1  →  返回所有用户字段                       │
│  GET /users/1/orders  →  返回用户+订单                  │
│                                                          │
│  GraphQL:                                               │
│  POST /graphql                                          │
│  {                                                      │
│    user(id: 1) {                                        │
│      name                                               │
│      orders { total }                                    │
│    }                                                    │
│  }                                                      │
│  按需获取，按字段返回                                     │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 二、Schema定义

### 2.1 类型定义

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
}
```

### 2.2 Query & Mutation

```graphql
type Query {
  users: [User!]!
  user(id: ID!): User
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  deleteUser(id: ID!): Boolean!
}
```

---

## 三、Resolver

```javascript
const resolvers = {
  Query: {
    users: () => db.users.findAll(),
    user: (_, { id }) => db.users.findById(id)
  },
  User: {
    posts: (user) => db.posts.findByUserId(user.id)
  },
  Mutation: {
    createUser: (_, { input }) => db.users.create(input)
  }
};
```

---

## 总结

GraphQL让API更灵活！

**有问题评论区见！点赞 👍**