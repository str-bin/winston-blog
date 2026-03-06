---
title: 'HTTPS 底层原理：TLS 握手详解'
description: '深入理解 HTTPS 工作原理，掌握 TLS/SSL 握手过程与加密机制。'
pubDate: '2024-02-10'
tags: ['安全']
---

> "HTTPS 为什么安全？"  
> "TLS 握手都做了什么？"

这篇文章，帮你彻底搞懂 HTTPS。

## 1. HTTP vs HTTPS

### 1.1 区别

```
HTTP:  明文传输
       ↓
       任何人都能看到内容
       
HTTPS: 加密传输
       ↓
       只有服务器能解密
```

### 1.2 端口

```javascript
HTTP:   80
HTTPS:  443
```

---

## 2. TLS 握手过程

### 2.1 简化版

```
Client Hello →           // 我支持的加密算法
        ← Server Hello // 我选定的加密算法
        ← Certificate     // 服务器证书
        ← Server Key Exchange
        ← Certificate Request  // 可选：请求客户端证书
        ← Hello Done
Client Key Exchange →    // 发送 pre-master key
Certificate (if requested) →
Hello Done →            
        ← Finished        // 握手完成
Encrypted Data →            // 开始加密通信
```

### 2.2 详细过程

```javascript
// 1. Client Hello
{
  version: 'TLS 1.3',
  cipher_suites: [
    'TLS_AES_256_GCM_SHA384',
    'TLS_CHACHA20_POLY1305_SHA256'
  ],
  random: '客户端随机数'
}

// 2. Server Hello
{
  version: 'TLS 1.3',
  cipher_suite: 'TLS_AES_256_GCM_SHA384',
  random: '服务器随机数',
  certificate: '服务器证书'
}

// 3. 证书验证
// 浏览器验证证书是否由受信任 CA 签发
// 验证证书域名是否匹配
// 检查证书是否过期

// 4. 生成 pre-master secret
const preMasterSecret = crypto.randomBytes(48);

// 5. 用公钥加密 pre-master secret
const encrypted = crypto.publicEncrypt(
  serverPublicKey,
  preMasterSecret
);

// 6. 双方生成会话密钥
const masterSecret = crypto.pbkdf2Sync(
  preMasterSecret,
  clientRandom + serverRandom,
  100000,
  48,
  'sha256'
);

// 7. 加密通信开始
```

---

## 3. 对称加密 vs 非对称加密

### 3.1 非对称加密

```javascript
// 公钥加密，私钥解密
const { publicKey, privateKey } = crypto.generateKeyPairSync('rsa', {
  modulusLength: 2048
});

// 加密（公钥）
const encrypted = crypto.publicEncrypt(
  publicKey,
  Buffer.from('secret message')
);

// 解密（私钥）
const decrypted = crypto.privateDecrypt(
  privateKey,
  encrypted
);
```

**缺点：慢**

### 3.2 对称加密

```javascript
// 用会话密钥加密
const key = crypto.randomBytes(32);
const iv = crypto.randomBytes(16);

const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
const encrypted = cipher.update('secret message', 'utf8', 'hex');
encrypted += cipher.final('hex');

// 解密
const decipher = crypto.createDecipheriv('aes-256-gcm', key, iv);
const decrypted = decipher.update(encrypted, 'hex', 'utf8');
decrypted += decipher.final('utf8');
```

**优点：快**

---

## 4. 证书机制

### 4.1 证书链

```
Root CA (根证书)
  ↓ 签发
Intermediate CA (中间证书)
  ↓ 签发
Server Certificate (服务器证书)
```

### 4.2 自签名证书

```bash
# 生成私钥
openssl genrsa -out key.pem 2048

# 生成 CSR
openssl req -new -key key.pem -out csr.pem

# 自签名
openssl x509 -req -in csr.pem -signkey key.pem -out cert.pem
```

---

## 5. 我的几点思考

1. **HTTPS 是必须的** — 不仅加密，还能验证服务器身份

2. **TLS 1.3 更快** — 1-RTT 握手，比 1.2 快

3. **证书不贵** — Let's Encrypt 免费

4. **HTTPS 是基础** — 很多新功能（HTT/2、WebAuthn）都需要 HTTPS

5. **证书链要完整** — 中间证书也要部署

---

## 总结

1. **HTTPS** — 加密 + 身份验证
2. **TLS 握手** — 协商加密算法 + 交换密钥
3. **混合加密** — 非对称加密密钥，对称加密数据
4. **证书** — 验证服务器身份

> HTTPS = HTTP + TLS

---

有问题评论区见 👍