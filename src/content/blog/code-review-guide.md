---
title: '代码审查完全指南：如何做好Code Review'
description: '代码审查最佳实践：审查清单、沟通技巧、工具配置、提升团队代码质量'
pubDate: '2024-01-27'
tags: ['工程化']
---

# 代码审查完全指南：如何做好Code Review

## 场景引入

"这个变量名太随意了！"
"为什么不用箭头函数？"
"这个逻辑有bug！"
"代码格式不对，重写！"

你的Code Review是这样的吗？如果是，团队氛围一定很差。**Code Review**不仅是找bug，更是知识共享、代码质量把控、团队协作的过程。

本文将教你如何做一个"受欢迎"的代码审查者。

---

## 一、Code Review的目的

### 1.1 核心价值

```
┌─────────────────────────────────────────────────────────┐
│                 Code Review 价值                         │
│                                                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   质量保障   │  │  知识共享   │  │   统一规范   │     │
│  │  发现bug    │  │  团队学习   │  │  代码风格    │     │
│  │  优化性能   │  │  经验传递   │  │  设计原则   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 1.2 常见误区

| 误区 | 正确认识 |
|------|----------|
| **找茬** | 帮助成长，不是批评 |
| **只看bug** | 设计、架构同样重要 |
| **一个人审查** | 轮流或多人审查 |
| **随便看看** | 有审查清单 |

---

## 二、审查清单

### 2.1 代码规范

```markdown
## 代码格式
- [ ] 代码格式符合项目规范
- [ ] 缩进、空格一致
- [ ] 没有多余的console.log/debugger
- [ ] 命名规范（变量、函数、文件）

## TypeScript
- [ ] 类型定义完整
- [ ] 没有any类型
- [ ] 接口/类型定义合理
```

### 2.2 逻辑与功能

```markdown
## 功能正确性
- [ ] 功能符合需求
- [ ] 边界条件处理
- [ ] 错误处理完善
- [ ] 单元测试覆盖

## 安全性
- [ ] 没有SQL注入
- [ ] 没有XSS漏洞
- [ ] 敏感信息不暴露
- [ ] 权限校验正确
```

### 2.3 性能与可维护性

```markdown
## 性能
- [ ] 没有明显的性能问题
- [ ] 数据库查询优化
- [ ] 避免重复计算

## 可维护性
- [ ] 代码可读性
- [ ] 函数/组件长度合理
- [ ] 重复代码提取
- [ ] 注释清晰
```

---

## 三、审查技巧

### 3.1 提交信息审查

```bash
# 看懂提交信息
git log --oneline -10

# 好提交
feat(auth): 添加第三方登录
fix(api): 修复用户查询返回空数组
docs: 更新README安装说明

# 差提交
update
fix bug
asdf
```

### 3.2 代码审查示例

```javascript
// ❌ 原始代码
function getU(id) {
  const u = db.find(id);
  return u ? u.n : null;
}

// ✅ 审查后
/**
 * 根据ID获取用户
 * @param {string} userId - 用户ID
 * @returns {Promise<User|null>} 用户信息，不存在返回null
 */
async function getUserById(userId) {
  if (!userId) {
    throw new Error('userId不能为空');
  }
  
  const user = await userRepository.findById(userId);
  return user ?? null;
}
```

### 3.3 审查意见表达

```markdown
# ❌ 批评式
"这代码写的什么？"
"不能用var，必须用let"
"逻辑完全错误"

# ✅ 建议式
"建议使用const/let，更符合现代JS规范"
"这里的逻辑可以更清晰，建议..."
"这部分可能有问题，因为..."
```

---

## 四、GitHub/GitLab审查

### 4.1 PR模板

```markdown
# Pull Request 模板

## 描述
<!-- 简要说明这个PR做了什么 -->

## 变更类型
- [ ] Bug修复
- [ ] 新功能
- [ ] 破坏性变更
- [ ] 文档更新

## 测试
- [ ] 单元测试通过
- [ ] 集成测试通过
- [ ] 手动测试通过

## 截图（如果有UI变更）

## 相关Issue
Closes #123
```

### 4.2 审查配置

```yaml
# .github/pull_request_template.md
name: PR Review
about: 要求代码审查
title: '[feat/fix/docs]: 简要描述'
labels: needs-review
reviewers:
  - tech-lead
```

### 4.3 GitHub Actions自动检查

```yaml
# .github/workflows/ci.yml
name: CI

on: [pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run linter
        run: npm run lint
      - name: Run tests
        run: npm test
```

---

## 五、审查标准

### 5.1 何时通过审查

```
┌─────────────────────────────────────────────────────────┐
│                   审查通过条件                            │
│                                                          │
│  ✓ 代码功能正确                                         │
│  ✓ 没有明显bug                                          │
│  ✓ 符合代码规范                                         │
│  ✓ 有适当的测试                                         │
│  ✓ 可读性良好                                           │
│                                                          │
│  不要求:                                                 │
│  ✗ 完美的代码                                            │
│  ✗ 最好的实现                                            │
│  ✗ 100%测试覆盖                                          │
└─────────────────────────────────────────────────────────┘
```

### 5.2 何时必须阻止

- 明显的安全漏洞
- 核心功能无法工作
- 缺少必要的测试
- 代码无法编译

### 5.3 何时可以批准

- 小问题，可以后续修复
- 风格问题，不影响功能
- 个人偏好差异

---

## 六、常见问题

### 6.1 审查效率低

```markdown
# 解决建议
1. 控制PR大小（<400行）
2. 一次只做一件事
3. 提前自审一遍
4. 使用自动化工具
```

### 6.2 审查冲突

```markdown
# 解决建议
1. 就事论事，不人身攻击
2. 引用具体代码，不要泛泛而谈
3. 必要时第三方仲裁
4. 记录决策，方便复盘
```

### 6.3 审查疲劳

```markdown
# 解决建议
1. 限制审查时间
2. 轮换审查人
3. 使用自动化工具
4. 信任团队成员
```

---

## 七、工具配置

### 7.1 ESLint配置

```javascript
// .eslintrc.js
module.exports = {
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended'
  ],
  rules: {
    'no-console': 'warn',
    'prefer-const': 'error',
    '@typescript-eslint/no-unused-vars': 'error'
  }
};
```

### 7.2 Prettier配置

```json
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 80
}
```

### 7.3 EditorConfig

```ini
# .editorconfig
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```

---

## 总结

| 环节 | 关键点 |
|------|--------|
| **目的** | 质量保障、知识共享 |
| **清单** | 规范、逻辑、安全、性能 |
| **技巧** | 建议式表达、对事不对人 |
| **标准** | 功能正确、可通过小问题 |
| **工具** | ESLint、Prettier、自动化 |

**我的思考：**

Code Review常见问题：

1. **审查者角度** - 不要挑剔，专注于重要问题
2. **被审查者角度** - 把reviewer当朋友，不是敌人
3. **团队角度** - 建立共同的规范和文化

记住：**Code Review是协作，不是对抗**。

---

## 扩展阅读

- [Git高级用法](/blog/git-advanced-usage)
- [前端代码质量](/blog/code-quality-guide)
- [CI/CD最佳实践](/blog/cicd-pipeline-guide)

---

**有问题评论区见！点赞 👍**