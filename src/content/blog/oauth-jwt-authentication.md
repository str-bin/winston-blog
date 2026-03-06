---
title: 'OAuth 2.0 与前端认证完全指南'
description: '深入理解 OAuth 2.0 授权流程，学习 JWT、SSO、前端认证最佳实践'
pubDate: '2024-02-03T00:00:00Z'
tags: ['安全']
---

# OAuth 2.0 与前端认证完全指南

OAuth 2.0 是现代 Web 应用授权的标准协议。

## OAuth 2.0 流程

```javascript
// 授权码流程
class OAuth2Client {
  constructor(config) {
    this.clientId = config.clientId;
    this.clientSecret = config.clientSecret;
    this.redirectUri = config.redirectUri;
    this.authorizationEndpoint = config.authorizationEndpoint;
    this.tokenEndpoint = config.tokenEndpoint;
  }

  // 生成授权 URL
  getAuthorizationUrl(state) {
    const params = new URLSearchParams({
      client_id: this.clientId,
      redirect_uri: this.redirectUri,
      response_type: 'code',
      scope: 'openid profile email',
      state: state
    });
    
    return `${this.authorizationEndpoint}?${params}`;
  }

  // 兑换令牌
  async exchangeCode(code) {
    const response = await fetch(this.tokenEndpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded'
      },
      body: new URLSearchParams({
        grant_type: 'authorization_code',
        code: code,
        redirect_uri: this.redirectUri,
        client_id: this.clientId,
        client_secret: this.clientSecret
      })
    });
    
    return response.json();
  }

  // 刷新令牌
  async refreshToken(refreshToken) {
    const response = await fetch(this.tokenEndpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded'
      },
      body: new URLSearchParams({
        grant_type: 'refresh_token',
        refresh_token: refreshToken,
        client_id: this.clientId,
        client_secret: this.clientSecret
      })
    });
    
    return response.json();
  }
}
```

## JWT 处理

```javascript
// JWT 解码
function parseJWT(token) {
  const [header, payload, signature] = token.split('.');
  
  const decode = (str) => {
    const base64 = str.replace(/-/g, '+').replace(/_/g, '/');
    const json = atob(base64);
    return JSON.parse(json);
  };
  
  return {
    header: decode(header),
    payload: decode(payload),
    signature
  };
}

// 验证 JWT
function verifyJWT(token, secret) {
  const parts = token.split('.');
  const signature = parts.pop();
  const payload = parts.join('.');
  
  // 实际项目中需要使用 crypto 模块验证签名
  // 这里简化处理
  return parseJWT(token);
}

// Token 存储
class TokenManager {
  constructor() {
    this.accessToken = null;
    this.refreshToken = null;
    this.expiresAt = null;
  }

  setTokens(accessToken, refreshToken, expiresIn) {
    this.accessToken = accessToken;
    this.refreshToken = refreshToken;
    this.expiresAt = Date.now() + expiresIn * 1000;
  }

  getAccessToken() {
    // 检查是否过期
    if (Date.now() >= this.expiresAt - 60000) {
      return this.refresh();
    }
    return this.accessToken;
  }

  async refresh() {
    const response = await fetch('/api/auth/refresh', {
      method: 'POST',
      body: JSON.stringify({ refreshToken: this.refreshToken })
    });
    
    const { accessToken, refreshToken, expiresIn } = await response.json();
    this.setTokens(accessToken, refreshToken, expiresIn);
    
    return accessToken;
  }

  clear() {
    this.accessToken = null;
    this.refreshToken = null;
    this.expiresAt = null;
  }
}
```

## 前端认证流程

```javascript
// 完整的认证流程
class AuthService {
  constructor(oauthClient) {
    this.oauthClient = oauthClient;
    this.tokenManager = new TokenManager();
  }

  // 登录
  login() {
    const state = this.generateState();
    sessionStorage.setItem('oauth_state', state);
    
    const authUrl = this.oauthClient.getAuthorizationUrl(state);
    window.location.href = authUrl;
  }

  // 处理回调
  async handleCallback(code, state) {
    const savedState = sessionStorage.getItem('oauth_state');
    
    if (state !== savedState) {
      throw new Error('Invalid state');
    }
    
    const tokens = await this.oauthClient.exchangeCode(code);
    this.tokenManager.setTokens(
      tokens.access_token,
      tokens.refresh_token,
      tokens.expires_in
    );
    
    return this.getUser();
  }

  // 获取用户信息
  async getUser() {
    const token = this.tokenManager.getAccessToken();
    
    const response = await fetch('/api/user', {
      headers: {
        'Authorization': `Bearer ${token}`
      }
    });
    
    return response.json();
  }

  // 登出
  logout() {
    this.tokenManager.clear();
    // 通知服务器使 refresh token 失效
    fetch('/api/auth/logout', { method: 'POST' });
  }

  generateState() {
    return Math.random().toString(36).substring(2);
  }
}
```
