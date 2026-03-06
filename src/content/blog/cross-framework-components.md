---
title: '跨框架组件设计：构建可复用的UI组件库'
description: '深入探讨如何设计跨框架可用的组件，包括Web Components、Headless UI、跨框架架构模式等。'
pubDate: '2024-01-25'
tags: ['框架']
---

# 跨框架组件设计：构建可复用的UI组件库

在多框架并存的前端生态中，如何设计一套跨框架可用的组件库是每个团队都会面临的问题。本文将深入探讨跨框架组件的设计理念和实现方案。

## 跨框架组件的挑战

### 多框架生态现状

```javascript
// 当前前端框架格局
// React - 40%+ 市场份额
// Vue - 20%+ 市场份额
// Angular - 15%+ 市场份额
// Svelte - 快速增长中

// 问题：不同框架的组件无法直接复用
// React组件 → 无法在Vue中使用
// Vue组件 → 无法在React中使用

// 解决方案
// 1. Web Components - 浏览器原生标准
// 2. Headless UI - 逻辑与视图分离
// 3. 框架适配器 - 同一组件多个框架版本
```

### 组件封装层次

```javascript
// 组件封装金字塔
// ┌─────────────────────────────────┐
// │     平台特定实现 (React/Vue)     │ ← 最上层：特定框架使用
// ├─────────────────────────────────┤
// │       Headless UI 逻辑层        │ ← 核心：业务逻辑
// ├─────────────────────────────────┤
// │      Web Components 底层        │ ← 最底层：浏览器原生
// └─────────────────────────────────┘
```

## Web Components详解

### 自定义元素

```javascript
// 定义自定义元素
class MyButton extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
  }
  
  // 生命周期回调
  connectedCallback() {
    this.render();
  }
  
  attributeChangedCallback(name, oldValue, newValue) {
    if (name === 'variant') {
      this.render();
    }
  }
  
  static get observedAttributes() {
    return ['variant', 'disabled'];
  }
  
  render() {
    const variant = this.getAttribute('variant') || 'primary';
    const disabled = this.hasAttribute('disabled');
    
    this.shadowRoot.innerHTML = `
      <style>
        button {
          padding: 8px 16px;
          border-radius: 4px;
          border: none;
          cursor: ${disabled ? 'not-allowed' : 'pointer'};
          opacity: ${disabled ? 0.6 : 1};
        }
        button.primary {
          background: #3498db;
          color: white;
        }
        button.secondary {
          background: #ecf0f1;
          color: #2c3e50;
        }
      </style>
      <button class="${variant}" ${disabled ? 'disabled' : '}>
        <slot></slot>
      </button>
    `;
  }
}

// 注册自定义元素
customElements.define('my-button', MyButton);
```

### Shadow DOM

```javascript
// Shadow DOM - 样式隔离
class IsolatedComponent extends HTMLElement {
  constructor() {
    super();
    // open: 可从外部访问
    // closed: 完全封闭
    this.attachShadow({ mode: 'open' });
  }
  
  connectedCallback() {
    this.shadowRoot.innerHTML = `
      <style>
        /* 这些样式不会泄露到外部 */
        :host {
          display: block;
        }
        :host([hidden]) {
          display: none;
        }
        /* 外部样式无法影响内部 */
        .item {
          color: blue;
        }
      </style>
      <div class="item">内容</div>
    `;
  }
}

// 插槽 - 内容分发
class CardComponent extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
  }
  
  connectedCallback() {
    this.shadowRoot.innerHTML = `
      <style>
        :host {
          display: block;
          border: 1px solid #ddd;
          border-radius: 8px;
          padding: 16px;
        }
        .header {
          font-weight: bold;
          margin-bottom: 8px;
        }
      </style>
      <div class="header">
        <slot name="header">默认标题</slot>
      </div>
      <div class="content">
        <slot></slot>
      </div>
    `;
  }
}
```

### HTML模板

```javascript
// 使用 <template> 定义可复用的模板
const template = document.createElement('template');
template.innerHTML = `
  <style>
    :host {
      display: inline-flex;
      align-items: center;
    }
    .icon {
      width: 20px;
      height: 20px;
      margin-right: 8px;
    }
    :host([size="small"]) {
      font-size: 12px;
    }
    :host([size="large"]) {
      font-size: 18px;
    }
  </style>
  <img class="icon" />
  <span><slot></slot></span>
`;

class IconButton extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
    // 克隆模板内容
    this.shadowRoot.appendChild(template.content.cloneNode(true));
  }
  
  static get observedAttributes() {
    return ['src', 'size'];
  }
  
  attributeChangedCallback(name, oldValue, newValue) {
    if (name === 'src') {
      this.shadowRoot.querySelector('.icon').src = newValue;
    }
  }
}

customElements.define('icon-button', IconButton);
```

## Headless UI模式

### 什么是Headless UI？

```javascript
// Headless UI - 无样式UI库
// 只提供逻辑，不提供样式
// 开发者可以完全控制外观

// 常见Headless UI库
// - Radix UI (React)
// - Headless UI (React/Vue)
// - React Aria
// - Kobalte (Solid)

// 优势
// 1. 框架无关的逻辑
// 2. 100% 可定制样式
// 3. 无样式泄露
// 4. 易于测试
```

### 构建自定义Headless组件

```javascript
// 一个简单的Dropdown组件
import { createSignal, createEffect, onCleanup } from 'solid-js';

function createDropdown() {
  const [isOpen, setIsOpen] = createSignal(false);
  const [selectedIndex, setSelectedIndex] = createSignal(0);
  let triggerRef;
  let dropdownRef;
  
  // 键盘导航
  function handleKeyDown(e) {
    if (!isOpen()) return;
    
    switch (e.key) {
      case 'ArrowDown':
        e.preventDefault();
        setSelectedIndex(i => Math.min(i + 1, options.length - 1));
        break;
      case 'ArrowUp':
        e.preventDefault();
        setSelectedIndex(i => Math.max(i - 1, 0));
        break;
      case 'Enter':
      case ' ':
        e.preventDefault();
        selectOption(selectedIndex());
        break;
      case 'Escape':
        closeDropdown();
        break;
    }
  }
  
  // 点击外部关闭
  function handleClickOutside(e) {
    if (dropdownRef && !dropdownRef.contains(e.target)) {
      closeDropdown();
    }
  }
  
  createEffect(() => {
    if (isOpen()) {
      document.addEventListener('click', handleClickOutside);
    } else {
      document.removeEventListener('click', handleClickOutside);
    }
  });
  
  onCleanup(() => {
    document.removeEventListener('click', handleClickOutside);
  });
  
  return {
    isOpen,
    selectedIndex,
    triggerRef,
    dropdownRef,
    open: () => setIsOpen(true),
    close: () => setIsOpen(false),
    handleKeyDown
  };
}
```

### 跨框架组件实现

```javascript
// 创建一个可复用的Modal逻辑
function createModalLogic() {
  const [isOpen, setIsOpen] = createSignal(false);
  const [active, setActive] = createSignal(false);
  
  let previousActiveElement;
  
  function open() {
    previousActiveElement = document.activeElement;
    setIsOpen(true);
    // 延迟打开以允许CSS过渡
    setTimeout(() => setActive(true), 10);
    // 锁定body滚动
    document.body.style.overflow = 'hidden';
  }
  
  function close() {
    setActive(false);
    setTimeout(() => {
      setIsOpen(false);
      document.body.style.overflow = ';
      // 恢复焦点
      previousActiveElement?.focus();
    }, 300);
  }
  
  function handleEscape(e) {
    if (e.key === 'Escape' && isOpen()) {
      close();
    }
  }
  
  // React适配器
  function useModalReact() {
    return {
      isOpen: isOpen(),
      active: active(),
      open,
      close,
      // ... 绑定事件处理
    };
  }
  
  // Vue适配器
  function useModalVue() {
    return {
      isOpen: readonly(isOpen),
      active: readonly(active),
      open,
      close
    };
  }
  
  return { open, close, isOpen, active };
}
```

## 框架适配器模式

### 统一组件接口

```javascript
// 组件接口定义
const ComponentInterface = {
  props: {
    // 基础props
    variant: ['primary', 'secondary', 'outline'],
    size: ['sm', 'md', 'lg'],
    disabled: Boolean,
    // 事件
    onClick: Function,
    onChange: Function,
    // 插槽
    default: String,
    icon: String,
    footer: String
  },
  events: ['click', 'change', 'focus', 'blur'],
  slots: ['default', 'icon', 'footer']
};

// React版本
import React from 'react';
import { Button as BaseButton } from './base';

export const Button = React.forwardRef((props, ref) => {
  return (
    <BaseButton
      {...props}
      ref={ref}
      onClick={(e) => props.onClick?.(e.nativeEvent)}
    />
  );
});

// Vue版本
import { Button as BaseButton } from './base';

export default {
  name: 'AppButton',
  props: BaseButton.props,
  emits: ['click', 'change'],
  setup(props, { slots, emit }) {
    return () => (
      <BaseButton
        {...props}
        onClick={(e) => emit('click', e)}
      >
        {slots.default?.()}
      </BaseButton>
    );
  }
};
```

### 跨框架状态管理

```javascript
// 使用Web Components作为状态容器
class AppState extends HTMLElement {
  constructor() {
    super();
    this._state = {};
    this._listeners = new Map();
  }
  
  getState() {
    return { ...this._state };
  }
  
  setState(newState) {
    const oldState = { ...this._state };
    this._state = { ...this._state, ...newState };
    this._notify(oldState, this._state);
  }
  
  subscribe(key, callback) {
    if (!this._listeners.has(key)) {
      this._listeners.set(key, new Set());
    }
    this._listeners.get(key).add(callback);
    
    return () => {
      this._listeners.get(key).delete(callback);
    };
  }
  
  _notify(oldState, newState) {
    this._listeners.forEach((callbacks, key) => {
      if (oldState[key] !== newState[key]) {
        callbacks.forEach(cb => cb(newState[key], oldState[key]));
      }
    });
    
    // 分发自定义事件
    this.dispatchEvent(new CustomEvent('statechange', {
      detail: { oldState, newState }
    }));
  }
}

customElements.define('app-state', AppState);

// React中使用
function useAppState(selector) {
  const [state, setState] = React.useState(() => {
    const appState = document.querySelector('app-state');
    return selector ? selector(appState?.getState()) : appState?.getState();
  });
  
  React.useEffect(() => {
    const appState = document.querySelector('app-state');
    const unsubscribe = appState?.subscribe(selector, setState);
    return unsubscribe;
  }, []);
  
  return state;
}
```

## 实战：构建跨框架按钮组件

### 第一步：定义核心逻辑

```javascript
// button/button.js - 核心逻辑（框架无关）
export function createButtonLogic() {
  const [isPressed, setIsPressed] = createSignal(false);
  const [isFocused, setIsFocused] = createSignal(false);
  
  function handleClick(event) {
    // 处理点击逻辑
  }
  
  function handleKeyDown(event) {
    if (event.key === 'Enter' || event.key === ' ') {
      event.preventDefault();
      handleClick(event);
    }
  }
  
  return {
    isPressed,
    isFocused,
    handlers: {
      onClick: handleClick,
      onKeyDown: handleKeyDown,
      onFocus: () => setIsFocused(true),
      onBlur: () => setIsFocused(false)
    }
  };
}
```

### 第二步：创建基础组件

```javascript
// button/button-base.js - Web Component基础
import { createButtonLogic } from './button.js';

class ButtonBase extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
    this._logic = createButtonLogic();
  }
  
  static get observedAttributes() {
    return ['variant', 'size', 'disabled'];
  }
  
  connectedCallback() {
    this.render();
  }
  
  get variant() {
    return this.getAttribute('variant') || 'primary';
  }
  
  get size() {
    return this.getAttribute('size') || 'md';
  }
  
  get disabled() {
    return this.hasAttribute('disabled');
  }
  
  render() {
    const { handlers, isPressed, isFocused } = this._logic;
    
    this.shadowRoot.innerHTML = `
      <style>
        :host {
          display: inline-block;
        }
        button {
          font-family: inherit;
          cursor: pointer;
          border: none;
          border-radius: 4px;
          transition: all 0.2s;
        }
        button:focus {
          outline: 2px solid blue;
          outline-offset: 2px;
        }
        button:disabled {
          opacity: 0.5;
          cursor: not-allowed;
        }
        /* 变体 */
        button.primary { background: #3498db; color: white; }
        button.secondary { background: #ecf0f1; color: #2c3e50; }
        /* 尺寸 */
        button.sm { padding: 4px 8px; font-size: 12px; }
        button.md { padding: 8px 16px; font-size: 14px; }
        button.lg { padding: 12px 24px; font-size: 16px; }
      </style>
      <button 
        class="${this.variant} ${this.size}"
        ?disabled=${this.disabled}
        ${this._logic.attributes()}
      >
        <slot></slot>
      </button>
    `;
  }
}
```

### 第三步：创建框架适配器

```javascript
// React: button/button-react.jsx
import React, { forwardRef } from 'react';
import { createButtonLogic } from '../button/button.js';

export const Button = forwardRef(function Button(props, ref) {
  const logic = createButtonLogic();
  
  return (
    <button
      ref={ref}
      {...props}
      {...logic.handlers}
      className={`btn btn-${props.variant} ${props.className || '}`}
    >
      {props.children}
    </button>
  );
});

// Vue: button/button-vue.js
import { createButtonLogic } from '../button/button.js';

export default {
  name: 'AppButton',
  props: {
    variant: { type: String, default: 'primary' },
    size: { type: String, default: 'md' },
    disabled: { type: Boolean, default: false }
  },
  emits: ['click'],
  setup(props, { slots, emit }) {
    const logic = createButtonLogic();
    
    return () => (
      <button
        class={`btn btn-${props.variant} btn-${props.size}`}
        disabled={props.disabled}
        onClick={(e) => {
          emit('click', e);
          logic.handleClick(e);
        }}
      >
        {slots.default?.()}
      </button>
    );
  }
};
```

## 最佳实践

### 组件设计原则

```javascript
// 1. 单一职责
// 每个组件只做一件事
// Modal组件只处理弹窗逻辑
// 具体样式由使用方决定

// 2. Props设计
// 使用TypeScript定义强类型接口
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'danger';
  size: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  loading?: boolean;
  icon?: React.ReactNode;
  children: React.ReactNode;
  onClick?: (e: React.MouseEvent) => void;
}

// 3. 事件设计
// 使用原生事件名
// onClick, onFocus, onBlur
// 避免自定义事件名

// 4. 样式策略
// 推荐使用CSS-in-JS或Tailwind
// 避免直接操作style
// 允许通过className覆盖

// 5. 访问性
// 遵循WAI-ARIA规范
// 支持键盘导航
// 提供合适的role和aria属性
```

### 文档与测试

```javascript
// Storybook - 组件文档与开发
import { Meta, StoryObj } from '@storybook/react';

const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'danger']
    },
    onClick: { action: 'clicked' }
  }
};

export default meta;
export const Primary: StoryObj<typeof Button> = {
  args: {
    variant: 'primary',
    children: 'Primary Button'
  }
};
```

## 总结

跨框架组件设计的核心要点：

1. **Web Components**：浏览器原生标准，跨框架基础
2. **Headless UI**：逻辑与样式分离，完全可定制
3. **适配器模式**：同一逻辑，多个框架实现
4. **统一接口**：一致的API设计，降低学习成本
5. **关注点分离**：核心逻辑、视图、框架分离

通过合理的架构设计，我们可以构建出真正可复用的组件库，不受限于任何特定框架，同时保持良好的开发体验。
