---
title: '正则表达式完全指南'
description: '正则表达式完全指南：基础语法、常用模式、JavaScript应用'
pubDate: '2024-02-15'
tags: ['前端基础']
---

# 正则表达式完全指南

## 场景引入

"怎么验证邮箱格式？"
"怎么提取字符串中的数字？"
"怎么替换敏感信息？"

**正则表达式** 是文本处理的利器。

---

## 一、基础语法

### 1.1 字符类

| 模式 | 说明 |
|------|------|
| `\d` | 数字 |
| `\w` | 字母、数字、下划线 |
| `\s` | 空白字符 |
| `.` | 任意字符 |

### 1.2 量词

| 模式 | 说明 |
|------|------|
| `*` | 0或多个 |
| `+` | 1或多个 |
| `?` | 0或1个 |
| `{n}` | n个 |
| `{n,m}` | n到m个 |

---

## 二、常用模式

### 2.1 邮箱验证

```javascript
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
emailRegex.test('test@example.com'); // true
```

### 2.2 手机号

```javascript
const phoneRegex = /^1[3-9]\d{9}$/;
phoneRegex.test('13812345678'); // true
```

### 2.3 URL

```javascript
const urlRegex = /^https?:\/\/.+/;
```

---

## 三、JavaScript使用

```javascript
// test
/\d+/.test('abc123'); // true

// match
'abc123def'.match(/\d+/); // ['123']

// replace
'hello world'.replace(/world/, 'JavaScript'); // 'hello JavaScript'

// split
'a,b,c'.split(/,/); // ['a', 'b', 'c']
```

---

## 总结

正则让字符串处理更简单！

**有问题评论区见！点赞 👍**