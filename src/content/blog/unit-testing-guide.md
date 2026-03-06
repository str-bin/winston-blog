---
title: '单元测试完全指南：从入门到实践'
description: '单元测试完全指南：Jest/Vitest、测试策略、Mock、覆盖率、CI集成'
pubDate: '2024-01-30'
tags: ['工程化']
---

# 单元测试完全指南：从入门到实践

## 场景引入

"这个功能我不敢改，万一改坏了呢？"
"为什么每次发版都有bug？"
"测试都过了，怎么上线就出问题？"

如果你也有这些困扰，说明你需要重视测试了。**单元测试**是代码质量的保障，让你能放心改代码。

本文将系统讲解单元测试，带你从0到1。

---

## 一、测试基础

### 1.1 测试金字塔

```
┌─────────────────────────────────────────────────────────┐
│                    测试金字塔                             │
│                                                          │
│                    ▲  E2E测试                           │
│                   ▲▲▲ 集成测试                         │
│                  ▲▲▲▲▲ 单元测试                       │
│                 ▲▲▲▲▲▲▲▲▲▲▲▲                        │
│                                                          │
│  特点:                                                  │
│  - 单元测试最多，成本最低                                │
│  - E2E最少，成本最高                                     │
│  - 投资回报: E2E < 集成 < 单元                          │
└─────────────────────────────────────────────────────────┘
```

### 1.2 测试分类

| 类型 | 覆盖范围 | 运行速度 | 成本 |
|------|----------|----------|------|
| **单元测试** | 函数/方法 | 快 | 低 |
| **集成测试** | 模块交互 | 中 | 中 |
| **E2E测试** | 完整流程 | 慢 | 高 |

---

## 二、Jest基础

### 2.1 配置

```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  testMatch: ['**/__tests__/**/*.test.js'],
  collectCoverageFrom: [
    'src/**/*.{js,jsx}',
    '!src/**/*.test.js'
  ],
  coverageThreshold: {
    global: {
      branches: 70,
      functions: 70,
      lines: 70,
      statements: 70
    }
  },
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1'
  }
};
```

### 2.2 基础语法

```javascript
// 基本测试
describe('calculateTotal', () => {
  test('应该正确计算总价', () => {
    const items = [
      { price: 10, quantity: 2 },
      { price: 5, quantity: 3 }
    ];
    
    expect(calculateTotal(items)).toBe(35);
  });
  
  test('空数组返回0', () => {
    expect(calculateTotal([])).toBe(0);
  });
  
  test('应该抛出异常当有无效价格', () => {
    expect(() => calculateTotal([{ price: -1, quantity: 1 }]))
      .toThrow('价格不能为负');
  });
});
```

### 2.3 常用断言

```javascript
// 常见断言
expect(value).toBe(5);              // 相等
expect(value).toEqual({ a: 1 });    // 对象相等
expect(value).toBeNull();           // 为null
expect(value).toBeUndefined();       // 为undefined
expect(value).toBeTruthy();         // 为真
expect(value).toBeFalsy();          // 为假
expect(value).toContain(item);      // 包含
expect(value).toHaveLength(3);      // 长度
expect(() => fn()).toThrow();       // 抛出异常
expect(value).toMatch(/regex/);     // 正则匹配
```

---

## 三、测试策略

### 3.1 AAA模式

```javascript
describe('UserService', () => {
  describe('createUser', () => {
    test('应该成功创建用户', () => {
      // Arrange - 准备
      const userData = {
        name: '张三',
        email: 'zhangsan@example.com'
      };
      const mockDb = { save: jest.fn() };
      const service = new UserService(mockDb);
      
      // Act - 执行
      const result = service.createUser(userData);
      
      // Assert - 断言
      expect(result.name).toBe('张三');
      expect(mockDb.save).toHaveBeenCalledWith(
        expect.objectContaining({
          name: '张三',
          email: 'zhangsan@example.com'
        })
      );
    });
  });
});
```

### 3.2 边界测试

```javascript
describe('calculateDiscount', () => {
  test('正常折扣', () => {
    expect(calculateDiscount(100, 0.1)).toBe(10);
  });
  
  test('零折扣返回原价', () => {
    expect(calculateDiscount(100, 0)).toBe(100);
  });
  
  test('全额折扣返回0', () => {
    expect(calculateDiscount(100, 1)).toBe(0);
  });
  
  test('负数价格抛出异常', () => {
    expect(() => calculateDiscount(-100, 0.1))
      .toThrow('价格不能为负');
  });
  
  test('折扣超过1抛出异常', () => {
    expect(() => calculateDiscount(100, 1.5))
      .toThrow('折扣不能超过100%');
  });
});
```

---

## 四、Mock技巧

### 4.1 函数Mock

```javascript
// Mock函数
const myMock = jest.fn();
myMock('arg1');
expect(myMock).toHaveBeenCalledWith('arg1');

// Mock返回值
const mockFn = jest.fn();
mockFn.mockReturnValue('mocked');
mockFn(); // 'mocked'

// Mock异步
const asyncMock = jest.fn();
asyncMock.mockResolvedValue('done');
await asyncMock(); // 'done'

// Mock实现
const mockFn = jest.fn((x) => x * 2);
mockFn(5); // 10
```

### 4.2 模块Mock

```javascript
// Mock整个模块
jest.mock('./api', () => ({
  fetchUser: jest.fn(() => Promise.resolve({ id: 1, name: '张三' })),
  updateUser: jest.fn()
}));

// Mock部分模块
jest.mock('./api', () => ({
  ...jest.requireActual('./api'),
  fetchUser: jest.fn()
}));
```

### 4.3 Timer Mock

```javascript
// Mock timers
jest.useFakeTimers();

test('3秒后执行', () => {
  const callback = jest.fn();
  
  setTimeout(callback, 3000);
  
  // 快进时间
  jest.advanceTimersByTime(3000);
  
  expect(callback).toHaveBeenCalled();
});

// 恢复真实timers
jest.useRealTimers();
```

---

## 五、组件测试

### 5.1 React组件测试

```jsx
import { render, screen, fireEvent } from '@testing-library/react';

describe('Counter', () => {
  test('应该正确显示初始值', () => {
    render(<Counter />);
    expect(screen.getByText('Count: 0')).toBeInTheDocument();
  });
  
  test('点击应该增加计数', () => {
    render(<Counter />);
    
    const button = screen.getByText('Increment');
    fireEvent.click(button);
    
    expect(screen.getByText('Count: 1')).toBeInTheDocument();
  });
  
  test('应该调用onChange回调', () => {
    const onChange = jest.fn();
    render(<Counter onChange={onChange} />);
    
    fireEvent.click(screen.getByText('Increment'));
    
    expect(onChange).toHaveBeenCalledWith(1);
  });
});
```

### 5.2 Hook测试

```javascript
import { renderHook, act } from '@testing-library/react';

describe('useCounter', () => {
  test('初始值为0', () => {
    const { result } = renderHook(() => useCounter());
    expect(result.current.count).toBe(0);
  });
  
  test('increment增加计数', () => {
    const { result } = renderHook(() => useCounter());
    
    act(() => {
      result.current.increment();
    });
    
    expect(result.current.count).toBe(1);
  });
});
```

---

## 六、CI集成

### 6.1 GitHub Actions

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Use Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run tests
        run: npm test -- --coverage
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

### 6.2 测试报告

```javascript
// jest.config.js
module.exports = {
  // 生成HTML报告
  reporters: [
    'default',
    ['jest-html-reporter', {
      outputPath: 'test-report.html'
    }]
  ]
};
```

---

## 总结

| 模块 | 内容 |
|------|------|
| **测试框架** | Jest/Vitest |
| **AAA模式** | Arrange/Act/Assert |
| **Mock** | 函数/模块/timers |
| **组件测试** | RTL/Jest |
| **CI集成** | GitHub Actions |

**我的思考：**

测试常见问题：

1. **覆盖率不是目标** - 100%覆盖率不等于高质量
2. **测试不是越多越好** - 关注关键路径
3. **测试也会过期** - 重构时记得更新测试
4. **先测试后写代码** - TDD更好

---

## 扩展阅读

- [测试最佳实践](/blog/testing-guide)
- [E2E测试指南](/blog/e2e-testing-guide)
- [CI/CD配置](/blog/cicd-pipeline-guide)

---

**有问题评论区见！点赞 👍**