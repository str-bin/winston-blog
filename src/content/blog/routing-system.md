---
title: '前端路由系统：React Router与Vue Router深度对比'
description: '深入理解前端路由的核心概念，包括SPA路由原理、动态路由、路由守卫、懒加载等技术与实现。'
pubDate: '2024-01-23'
tags: ['框架']
---

# 前端路由系统：React Router与Vue Router深度对比

前端路由是单页应用（SPA）的核心技术，它允许在不刷新页面的情况下更新URL并展示不同的内容。本文将深入对比React Router和Vue Router的实现原理和使用方法。

## 路由基础概念

### SPA路由原理

```javascript
// 1. Hash模式 - 基于URL hash
// URL: https://example.com/#/user/profile
// 监听 hashchange 事件
window.addEventListener('hashchange', () => {
  const hash = window.location.hash.slice(1);
  renderRoute(hash);
});

// 2. History模式 - 基于History API
// URL: https://example.com/user/profile
// 使用 pushState / replaceState
// 监听 popstate 事件
window.addEventListener('popstate', () => {
  const path = window.location.pathname;
  renderRoute(path);
});

// 导航
function navigate(path) {
  window.history.pushState({}, ', path);
  renderRoute(path);
}

// 替换当前记录
function replace(path) {
  window.history.replaceState({}, ', path);
  renderRoute(path);
}
```

### 路由匹配算法

```javascript
// 简单路由匹配器
function matchRoute(pattern, path) {
  // 动态路由参数
  const paramNames = [];
  const regexPattern = pattern.replace(
    /:([^/]+)/g,
    (_, key) => {
      paramNames.push(key);
      return '([^/]+)';
    }
  );
  
  const match = path.match(new RegExp(`^${regexPattern}$`));
  
  if (!match) return null;
  
  // 提取参数
  const params = {};
  paramNames.forEach((name, index) => {
    params[name] = match[index + 1];
  });
  
  return { params };
}

// 示例
matchRoute('/user/:id/post/:postId', '/user/123/post/456');
// { params: { id: '123', postId: '456' } }
```

## React Router详解

### React Router v6基础

```jsx
import { 
  BrowserRouter, 
  Routes, 
  Route, 
  Link, 
  Navigate 
} from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">首页</Link>
        <Link to="/about">关于</Link>
        <Link to="/user/123">用户</Link>
      </nav>
      
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/user/:id" element={<User />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}

// 路由出口
function User() {
  return (
    <Routes>
      <Route index element={<UserList />} />
      <Route path=":userId" element={<UserProfile />} />
      <Route path=":userId/posts" element={<UserPosts />} />
    </Routes>
  );
}
```

### 路由参数与查询参数

```jsx
import { useParams, useSearchParams, useLocation } from 'react-router-dom';

// 动态路由参数
function UserProfile() {
  const { userId } = useParams();
  // URL: /user/123 → userId = "123"
  
  return <div>用户ID: {userId}</div>;
}

// 查询参数
function SearchPage() {
  const [searchParams, setSearchParams] = useSearchParams();
  
  // 读取参数
  const query = searchParams.get('q');
  const page = searchParams.get('page') || '1';
  
  // 设置参数
  const handleSearch = (term) => {
    setSearchParams({ q: term, page: '1' });
  };
  
  return (
    <div>
      <p>搜索: {query}</p>
      <p>页码: {page}</p>
    </div>
  );
}

// 使用location获取完整信息
function Component() {
  const location = useLocation();
  console.log(location);
  // {
  //   pathname: '/user/123',
  //   search: '?tab=info',
  //   hash: '#comments',
  //   state: { from: 'home' }
  // }
}
```

### 编程式导航

```jsx
import { useNavigate, useResolvedPath } from 'react-router-dom';

function LoginButton() {
  const navigate = useNavigate();
  
  const handleLogin = () => {
    // 简单导航
    navigate('/dashboard');
    
    // 带状态
    navigate('/dashboard', { state: { from: 'login' } });
    
    // 替换当前记录
    navigate('/dashboard', { replace: true });
  };
  
  return <button onClick={handleLogin}>登录</button>;
}

function Redirect() {
  const navigate = useNavigate();
  
  // 条件重定向
  const isAuthenticated = false;
  
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }
  
  return <div>受保护的内容</div>;
}

// 导航函数组件
function NavigationHelper() {
  const navigate = useResolvedPath('user/:id', { id: '123' });
  console.log(navigate); // "/user/123"
  
  return null;
}
```

### 路由守卫实现

```jsx
import { Routes, Route, Navigate, useLocation } from 'react-router-dom';

// 保护组件
function ProtectedRoute({ children, isAuthenticated }) {
  const location = useLocation();
  
  if (!isAuthenticated) {
    return (
      <Navigate 
        to="/login" 
        state={{ from: location }} 
        replace 
      />
    );
  }
  
  return children;
}

// 角色授权组件
function AuthorizeRoute({ children, allowedRoles }) {
  const { user } = useAuth();
  
  if (!allowedRoles.includes(user.role)) {
    return <Navigate to="/unauthorized" replace />;
  }
  
  return children;
}

// 使用
function App() {
  const { user, isAuthenticated } = useAuth();
  
  return (
    <Routes>
      <Route path="/login" element={<Login />} />
      
      <Route 
        path="/dashboard" 
        element={
          <ProtectedRoute isAuthenticated={isAuthenticated}>
            <Dashboard />
          </ProtectedRoute>
        } 
      />
      
      <Route 
        path="/admin" 
        element={
          <ProtectedRoute isAuthenticated={isAuthenticated}>
            <AuthorizeRoute allowedRoles={['admin']}>
              <AdminPanel />
            </AuthorizeRoute>
          </ProtectedRoute>
        } 
      />
    </Routes>
  );
}
```

### 路由懒加载

```jsx
import { Suspense, lazy } from 'react';
import { Routes, Route } from 'react-router-dom';

// 懒加载组件
const Home = lazy(() => import('./pages/Home'));
const About = lazy(() => import('./pages/About'));
const Dashboard = lazy(() => import('./pages/Dashboard'));

// 加载组件
function LoadingFallback() {
  return <div>加载中...</div>;
}

// 使用Suspense包裹
function App() {
  return (
    <Suspense fallback={<LoadingFallback />}>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/dashboard" element={<Dashboard />} />
      </Routes>
    </Suspense>
  );
}
```

## Vue Router详解

### Vue Router基础

```javascript
import { createRouter, createWebHistory } from 'vue-router';
import Home from './views/Home.vue';
import About from './views/About.vue';

// 定义路由
const routes = [
  { path: '/', name: 'Home', component: Home },
  { path: '/about', name: 'About', component: About },
  { path: '/user/:id', name: 'User', component: () => import('./views/User.vue') },
  { path: '/:pathMatch(.*)*', name: 'NotFound', component: NotFound }
];

// 创建路由实例
const router = createRouter({
  history: createWebHistory(), // History模式
  // history: createWebHashHistory(), // Hash模式
  routes
});

export default router;
```

### Vue Router导航

```javascript
// 模板中使用
<template>
  <router-link to="/">首页</router-link>
  <router-link :to="{ name: 'User', params: { id: 123 }}">
    用户
  </router-link>
  
  <router-view></router-view>
</template>

// 编程式导航
export default {
  methods: {
    navigate() {
      // 字符串路径
      this.$router.push('/user/123');
      
      // 对象
      this.$router.push({ path: '/user/123' });
      
      // 命名路由
      this.$router.push({ name: 'User', params: { id: 123 } });
      
      // 带查询参数
      this.$router.push({ path: '/search', query: { q: 'keyword' } });
      
      // 带状态
      this.$router.push({ path: '/dashboard', state: { from: 'home' } });
      
      // 替换
      this.$router.replace('/user/123');
      
      // 前进/后退
      this.$router.go(1);   // 前进
      this.$router.go(-1);  // 后退
    }
  }
}

// Composition API
import { useRouter, useRoute } from 'vue-router';

export default {
  setup() {
    const router = useRouter();
    const route = useRoute();
    
    // 路由参数
    const userId = route.params.id;
    const query = route.query.q;
    
    return { userId, query };
  }
}
```

### 路由守卫

```javascript
// 全局前置守卫
router.beforeEach((to, from, next) => {
  // to: 目标路由
  // from: 来源路由
  // next: 导航控制函数
  
  const isAuthenticated = checkAuth();
  
  if (to.meta.requiresAuth && !isAuthenticated) {
    next({ name: 'Login', query: { redirect: to.fullPath } });
  } else {
    next(); // 继续导航
  }
});

// 全局后置守卫
router.afterEach((to, from) => {
  console.log(`导航到: ${to.path}`);
});

// 路由独享守卫
const routes = [
  {
    path: '/admin',
    component: Admin,
    beforeEnter: (to, from, next) => {
      // 只对这个路由生效
      next();
    }
  }
];

// 组件内守卫
const UserProfile = {
  beforeRouteEnter(to, from, next) {
    // 导航进入组件前
    // 不能访问 this
    next(vm => {
      // 可以通过 vm 访问组件实例
      console.log(vm.userId);
    });
  },
  
  beforeRouteUpdate(to, from, next) {
    // 路由参数变化时
    // 可以访问 this
    this.userId = to.params.id;
    next();
  },
  
  beforeRouteLeave(to, from, next) {
    // 导航离开组件前
    const answer = window.confirm('确定要离开吗？');
    if (answer) {
      next();
    } else {
      next(false);
    }
  }
};
```

### 路由元信息

```javascript
// 定义路由时添加meta
const routes = [
  {
    path: '/admin',
    component: Admin,
    meta: { requiresAuth: true, role: 'admin' }
  },
  {
    path: '/user',
    component: User,
    meta: { requiresAuth: true }
  }
];

// 访问meta
router.beforeEach((to, from, next) => {
  if (to.meta.requiresAuth) {
    const hasPermission = checkPermission(to.meta.role);
    if (!hasPermission) {
      next('/unauthorized');
      return;
    }
  }
  next();
});

// 在组件中访问
export default {
  computed: {
    isAdmin() {
      return this.$route.meta.role === 'admin';
    }
  }
}
```

## 两者对比

### API对比表

| 功能 | React Router v6 | Vue Router 4 |
|------|----------------|--------------|
| 路由声明 | `<Routes><Route path="/" /></Routes>` | `[{ path: '/', component: ... }]` |
| 动态路由 | `useParams()` | `route.params` |
| 查询参数 | `useSearchParams()` | `route.query` |
| 编程导航 | `useNavigate()` | `useRouter()` |
| 导航守卫 | `<Navigate />` / `beforeEach` | `beforeEach` |
| 懒加载 | `lazy()` / `Suspense` | `() => import()` |
| 嵌套路由 | `<Routes><Route path="child" /></Routes>` | 路由配置 children |
| 路由出口 | `<Outlet />` | `<router-view />` |

### 实现原理对比

```javascript
// React Router: 基于React组件
// - 使用Context存储路由状态
// - Routes组件负责匹配
// - 组件即路由

// Vue Router: 基于配置对象
// - 使用matcher匹配路由
// - history管理URL
// - 响应式route对象
```

## 实战技巧

### 路由动画

```jsx
// React Router + Framer Motion
import { AnimatePresence, motion } from 'framer-motion';

function AnimatedRoutes() {
  const location = useLocation();
  
  return (
    <AnimatePresence mode="wait">
      <Routes location={location} key={location.pathname}>
        <Route 
          path="/:id" 
          element={
            <motion.div
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
            >
              <Component />
            </motion.div>
          } 
        />
      </Routes>
    </AnimatePresence>
  );
}

// Vue Router + Transition
<template>
  <router-view v-slot="{ Component }">
    <transition name="fade">
      <component :is="Component" />
    </transition>
  </router-view>
</template>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
```

### 路由状态管理

```javascript
// 将路由状态同步到store
// Vue
router.beforeEach((to, from) => {
  store.commit('setRoute', { to, from });
});

// React
function useRouteSync() {
  const location = useLocation();
  useEffect(() => {
    dispatch(setRoute({ location }));
  }, [location]);
}
```

## 总结

前端路由是SPA的核心技术：

1. **路由模式**：Hash模式兼容性好，History模式URL更美观
2. **动态路由**：通过参数实现灵活的资源定位
3. **路由守卫**：实现权限控制、登录验证等
4. **懒加载**：按需加载，优化首屏性能
5. **嵌套路由**：构建复杂的页面结构

选择框架时：
- React项目 → React Router
- Vue项目 → Vue Router
- 都要掌握 → 理解底层原理，一通百通
