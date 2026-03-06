---
title: '前端测试完全指南：Jest、Vitest与E2E测试'
description: '深入理解前端测试策略，掌握单元测试、集成测试、E2E测试的实践方法和工具。'
pubDate: '2024-01-29'
tags: ['工程化']
---

# 前端测试完全指南：Jest、Vitest与E2E测试

测试是保证代码质量的关键环节。本文将全面介绍前端测试的理论、工具和最佳实践。

## 测试金字塔

```javascript
// 测试金字塔
//       /\
//      /  \     E2E Tests (10%)
//     /----\
//    /      \   Integration Tests (20%)
//   /--------\
//  /          \  Unit Tests (70%)
// /____________\

// 单元测试：测试单个函数、组件
// 集成测试：测试多个单元的协作
// E2E测试：模拟真实用户行为
```

## 单元测试

### Jest基础

```javascript
// sum.js
function sum(a, b) {
  return a + b;
}

module.exports = sum;

// sum.test.js
const sum = require('./sum');

describe('sum', () => {
  test('adds two numbers', () => {
    expect(sum(1, 2)).toBe(3);
  });

  test('adds negative numbers', () => {
    expect(sum(-1, -2)).toBe(-3);
  });

  test('adds decimal numbers', () => {
    expect(sum(0.1, 0.2)).toBeCloseTo(0.3);
  });
});
```

### 常用匹配器

```javascript
// 基础匹配
test('basic matchers', () => {
  expect(2 + 2).toBe(4);
  expect({ name: 'test' }).toEqual({ name: 'test' });
  expect(null).toBeNull();
  expect(undefined).toBeUndefined();
  expect(1).toBeDefined();
  expect(true).toBeTruthy();
  expect(0).toBeFalsy();
});

// 数值匹配
test('number matchers', () => {
  expect(10).toBeGreaterThan(5);
  expect(10).toBeGreaterThanOrEqual(10);
  expect(5).toBeLessThan(10);
  expect(5).toBeLessThanOrEqual(5);
  expect(0.1 + 0.2).toBeCloseTo(0.3);
});

// 字符串匹配
test('string matchers', () => {
  expect('hello').toMatch(/ell/);
  expect('hello').toContain('ell');
  expect(['a', 'b']).toContain('a');
});

// 异常匹配
test('exception', () => {
  expect(() => {
    throw new Error('error');
  }).toThrow('error');
});
```

### Mock函数

```javascript
// 创建Mock
test('mock functions', () => {
  const myMock = jest.fn();
  
  myMock('arg1', 'arg2');
  
  // 调用次数
  expect(myMock).toHaveBeenCalled();
  expect(myMock).toHaveBeenCalledTimes(1);
  
  // 调用参数
  expect(myMock).toHaveBeenCalledWith('arg1', 'arg2');
  
  // 返回值
  myMock.mockReturnValue(42);
  expect(myMock()).toBe(42);
});

// Mock模块
jest.mock('./api');
const api = require('./api');
api.fetchUser.mockResolvedValue({ name: 'John' });

// Mock定时器
test('timers', () => {
  jest.useFakeTimers();
  
  const callback = jest.fn();
  setTimeout(callback, 1000);
  
  jest.advanceTimersByTime(1000);
  expect(callback).toHaveBeenCalled();
});
```

### 组件测试

```javascript
// Button.test.jsx
import { render, screen, fireEvent } from '@testing-library/react';
import Button from './Button';

describe('Button', () => {
  test('renders with text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  test('handles click', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click</Button>);
    
    fireEvent.click(screen.getByText('Click'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  test('shows loading state', () => {
    render(<Button loading>Click</Button>);
    expect(screen.queryByText('Click')).not.toBeInTheDocument();
    expect(screen.getByText('Loading...')).toBeInTheDocument();
  });
});
```

## Vitest

### 基础配置

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html']
    }
  }
});
```

### 使用Vitest

```typescript
// example.test.ts
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { mount } from '@vue/test-utils';
import Counter from './Counter.vue';

describe('Counter', () => {
  let component;
  
  beforeEach(() => {
    component = mount(Counter);
  });
  
  it('renders initial count', () => {
    expect(component.text()).toContain('Count: 0');
  });
  
  it('increments count', async () => {
    await component.find('button').trigger('click');
    expect(component.text()).toContain('Count: 1');
  });
  
  // Mock
  it('mocks API call', async () => {
    vi.mock('./api', () => ({
      fetchData: vi.fn().mockResolvedValue({ data: 'mock' })
    }));
    
    const result = await fetchData();
    expect(result.data).toBe('mock');
  });
});
```

## E2E测试

### Playwright

```typescript
// tests/example.spec.ts
import { test, expect } from '@playwright/test';

test('homepage', async ({ page }) => {
  await page.goto('https://example.com');
  
  // 检查标题
  await expect(page).toHaveTitle(/Example/);
  
  // 交互
  await page.click('text=Learn More');
  
  // 验证导航
  await expect(page).toHaveURL(/.*learn-more/);
});

test('form submission', async ({ page }) => {
  await page.goto('/form');
  
  await page.fill('#email', 'test@example.com');
  await page.fill('#password', 'password');
  await page.click('button[type="submit"]');
  
  await expect(page.locator('.success')).toBeVisible();
});
```

### Cypress

```javascript
// cypress/integration/login.spec.js
describe('Login', () => {
  beforeEach(() => {
    cy.visit('/login');
  });
  
  it('shows error with invalid credentials', () => {
    cy.get('#email').type('invalid@test.com');
    cy.get('#password').type('wrongpass');
    cy.get('button[type="submit"]').click();
    
    cy.contains('Invalid credentials').should('be.visible');
  });
  
  it('logs in successfully', () => {
    cy.get('#email').type('user@example.com');
    cy.get('#password').type('password123');
    cy.get('button[type="submit"]').click();
    
    cy.url().should('include', '/dashboard');
  });
});
```

## 测试最佳实践

### AAA模式

```javascript
test('example', () => {
  // Arrange - 准备测试数据
  const user = { name: 'John', age: 30 };
  
  // Act - 执行操作
  const result = calculateAge(user);
  
  // Assert - 验证结果
  expect(result).toBe(30);
});
```

### 测试命名

```javascript
// 描述性的测试名称
describe('calculateAge', () => {
  it('should calculate age from birth year', () => {});
  it('should return 0 for future birth year', () => {});
  it('should handle invalid input', () => {});
});
```

## 总结

前端测试的核心要点：

1. **单元测试**：覆盖核心业务逻辑
2. **组件测试**：验证UI组件行为
3. **E2E测试**：模拟真实用户场景
4. **测试覆盖率**：关注重要路径
5. **Mock依赖**：隔离测试单元

工具选择：
- 单元测试 → Jest / Vitest
- 组件测试 → React Testing Library / Vue Test Utils
- E2E测试 → Playwright / Cypress

掌握测试技能，让你的代码更加健壮！
