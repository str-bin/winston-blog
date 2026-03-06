---
title: 'CSS 命名规范：写出可维护的样式代码'
description: '深入理解 BEM、OOCSS 等 CSS 命名规范，提升代码可读性和可维护性'
pubDate: '2026-03-02'
tags: ['前端基础']
---

CSS 命名规范是前端工程化的重要组成部分。好的命名让代码自解释、易维护、团队协作更顺畅。本文将介绍业界最流行的命名规范：BEM 和 OOCSS。

## 为什么需要命名规范？

- **可读性**：看到名字就知道作用
- **可维护性**：修改时不会影响其他样式
- **避免冲突**：防止样式相互覆盖
- **团队协作**：统一风格，减少沟通成本
- **CSS in JS 友好**：命名规范天然支持

---

## BEM 命名规范

BEM = Block（块） + Element（元素） + Modifier（修饰符）

### 核心思想

- **Block**：独立的功能块，可复用
- **Element**：块的组成部分，依赖块
- Modifier：块或元素的状态/变体

### 命名语法

```
block
block__element
block--modifier
block__element--modifier
```

### 示例

```html
<!-- Block: 按钮 -->
<button class="btn">点击</button>

<!-- Block + Modifier: 主要按钮 -->
<button class="btn btn--primary">主要</button>

<!-- Block + Modifier: 大按钮 -->
<button class="btn btn--large">大按钮</button>

<!-- Element: 按钮内的图标 -->
<button class="btn">
  <span class="btn__icon">🔥</span>
  <span class="btn__text">登录</span>
</button>

<!-- Element + Modifier: 主要按钮的图标 -->
<button class="btn btn--primary">
  <span class="btn__icon btn__icon--primary">✓</span>
</button>
```

### CSS 实现

```css
/* Block */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s;
}

/* Modifier */
.btn--primary {
  background: #3b82f6;
  color: #fff;
}

.btn--large {
  padding: 16px 32px;
  font-size: 18px;
}

/* Element */
.btn__icon {
  margin-right: 8px;
}

.btn__text {
  font-weight: 500;
}

/* Element + Modifier */
.btn__icon--primary {
  color: #fff;
}
```

### BEM 的优势

```html
<!-- 清晰的结构关系 -->
<form class="form form--login">
  <div class="form__group">
    <label class="form__label">用户名</label>
    <input class="form__input" type="text">
    <span class="form__error">必填</span>
  </div>
  <button class="form__submit form__submit--primary">提交</button>
</form>
```

### BEM 变体

**1. 简写 BEM（常用）**

```css
/* 使用单下划线代替双下划线 */
.card_title {}
.card_img {}
.card_btn {}
```

**2. BEM + 命名空间**

```css
/* 使用前缀区分组件 */
.l-btn {}  /* layout */
.c-btn {}  /* component */
.h-btn {}  /* helper */
.is-btn {}  /* state */
.js-btn {}  /* JS 钩子 */
```

**3. BEM + 其他技术**

```css
/* CSS Modules */
.btn__icon {}  /* 自动编译为 .Btn__icon__abc123 */

/* styled-components */
const Button = styled.button`
  &__icon { }
`;
```

---

## OOCSS 命名规范

OOCSS = Object-Oriented CSS（面向对象的 CSS）

### 核心原则

1. **结构与外观分离**
   - 结构：尺寸、布局、定位
   - 外观：颜色、边框、阴影

2. **容器与内容分离**
   - 避免位置依赖
   - 类名描述内容，而非位置

### 示例

```css
/* ❌ 传统方式：紧密耦合 */
.sidebar .btn {
  width: 100%;
  padding: 10px;
}

/* ✅ OOCSS：解耦 */
.btn {
  display: inline-block;
  padding: 12px 24px;
  border-radius: 8px;
}

.btn-full {
  width: 100%;
}
```

### OOCSS 实践

```html
<!-- 定义可复用的"对象" -->
<button class="btn btn--primary btn--full">主要按钮</button>
<button class="btn btn--secondary btn--full">次要按钮</button>
<div class="card card--elevated">卡片</div>
<div class="card card--outlined">边框卡片</div>
```

```css
/* 基础对象 */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s;
}

.card {
  padding: 20px;
  border-radius: 12px;
  background: #fff;
}

/* 修饰符 */
.btn--primary {
  background: #3b82f6;
  color: #fff;
}

.btn--secondary {
  background: #e5e7eb;
  color: #374151;
}

.btn--full {
  width: 100%;
}

.card--elevated {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.card--outlined {
  border: 1px solid #e5e7eb;
}
```

---

## BEM vs OOCSS 对比

| 特性 | BEM | OOCSS |
|------|-----|-------|
| 复杂度 | 中 | 低 |
| 学习成本 | 中 | 低 |
| 可读性 | 高 | 中 |
| 复用性 | 高 | 高 |
| 适合场景 | 大型项目 | 中小型项目 |

**实际上**：BEM 是 OOCSS 的一种实现方式，两者可以结合使用。

---

## 实战：构建组件库

### 1. 按钮组件

```html
<button class="btn">默认</button>
<button class="btn btn--primary">主要</button>
<button class="btn btn--success">成功</button>
<button class="btn btn--danger">危险</button>
<button class="btn btn--outline">描边</button>
<button class="btn btn--large">大</button>
<button class="btn btn--small">小</button>
<button class="btn btn--full">全宽</button>
<button class="btn btn--disabled" disabled>禁用</button>
```

```css
/* 基础按钮 */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 24px;
  font-size: 16px;
  font-weight: 500;
  line-height: 1;
  border: 1px solid transparent;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
}

/* 颜色修饰符 */
.btn--primary { background: #3b82f6; color: #fff; }
.btn--success { background: #10b981; color: #fff; }
.btn--danger { background: #ef4444; color: #fff; }
.btn--warning { background: #f59e0b; color: #fff; }

/* 描边变体 */
.btn--outline {
  background: transparent;
  border-color: currentColor;
}
.btn--outline.btn--primary { color: #3b82f6; }
.btn--outline.btn--success { color: #10b981; }

/* 尺寸修饰符 */
.btn--large { padding: 16px 32px; font-size: 18px; }
.btn--small { padding: 8px 16px; font-size: 14px; }

/* 状态修饰符 */
.btn--full { width: 100%; }
.btn--disabled,
.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

### 2. 卡片组件

```html
<article class="card">
  <img class="card__image" src="..." alt="">
  <div class="card__body">
    <h3 class="card__title">标题</h3>
    <p class="card__text">内容</p>
    <div class="card__footer">
      <span class="card__tag">标签</span>
      <button class="btn btn--small">操作</button>
    </div>
  </div>
</article>
```

```css
.card {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border-radius: 12px;
  background: #fff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.card__image {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.card__body {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 20px;
}

.card__title {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
}

.card__text {
  margin: 0;
  font-size: 14px;
  color: #6b7280;
  line-height: 1.6;
}

.card__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 8px;
}

.card__tag {
  padding: 4px 12px;
  font-size: 12px;
  background: #f3f4f6;
  border-radius: 9999px;
}
```

### 3. 表单组件

```html
<form class="form">
  <div class="form__group">
    <label class="form__label" for="email">邮箱</label>
    <input 
      class="form__input" 
      type="email" 
      id="email"
      placeholder="请输入邮箱"
    >
    <span class="form__error">格式错误</span>
  </div>
  
  <div class="form__group">
    <label class="form__label" for="password">密码</label>
    <input 
      class="form__input form__input--error" 
      type="password" 
      id="password"
    >
    <span class="form__error form__error--visible">密码不能为空</span>
  </div>
  
  <button class="btn btn--primary btn--full">登录</button>
</form>
```

```css
.form {
  display: flex;
  flex-direction: column;
  gap: 20px;
  max-width: 400px;
  margin: 0 auto;
}

.form__group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form__label {
  font-size: 14px;
  font-weight: 500;
  color: #374151;
}

.form__input {
  padding: 12px 16px;
  font-size: 16px;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.form__input:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.form__input--error {
  border-color: #ef4444;
}

.form__error {
  font-size: 12px;
  color: #ef4444;
  display: none;
}

.form__error--visible {
  display: block;
}
```

---

## 常见问题

### 1. 类名太长？

BEM 确实较长，但换来的是清晰的结构。可以使用工具简化：

```css
/* CSS Modules 自动处理 */
.styles.btn__icon => .Btn__icon__hash
```

### 2. 如何处理嵌套组件？

```html
<!-- 卡片内包含按钮 -->
<article class="card">
  <div class="card__body">
    <button class="btn card__btn">查看</button>
  </div>
</article>
```

### 3. 何时用 BEM？

- 团队协作项目
- 需要长期维护的项目
- 组件库开发
- 中大型项目

---

## 总结

BEM/OOCSS 核心要点：

1. **BEM 语法**：`block__element--modifier`
2. **OOCSS 原则**：结构与外观分离
3. **修饰符复用**：一个类只做一件事
4. **语义化命名**：见名知意
5. **保持一致**：团队统一规范

好的命名规范让 CSS 像乐高一样积木式搭建，易于扩展和维护。关注我们，下一篇将介绍 CSS 性能优化！

---

有问题欢迎在评论区讨论！
