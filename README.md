# Vue Admin Simple Template

一个现代化的 Vue 3 + TypeScript 管理后台模板，提供完整的布局组件和路由结构。

## 特性

- ✨ Vue 3 + TypeScript + Vite
- 🎨 现代化的管理后台设计
- 📱 响应式布局
- 🧩 模块化组件设计
- 🚀 开箱即用的路由配置

## 快速开始

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build
```

## 组件文档

### TopHeader - 顶部导航栏组件

`src/components/TopHeader.vue`

现代化的顶部导航栏组件，包含站点图标、标题、主要分类导航和用户信息。

#### Props

| 属性名 | 类型 | 默认值 | 描述 |
|--------|------|--------|------|
| siteTitle | string | 'Admin Dashboard' | 站点标题 |
| categories | Category[] | 默认分类 | 主要分类导航 |
| user | User | 默认用户 | 用户信息 |

#### 类型定义

```typescript
interface Category {
  id: string
  name: string
  href: string
  active?: boolean
}

interface User {
  name: string
  avatar: string
}
```

#### 使用示例

```vue
<template>
  <TopHeader
    :siteTitle="'我的管理后台'"
    :categories="customCategories"
    :user="currentUser"
  />
</template>

<script setup>
import TopHeader from '@/components/TopHeader.vue'

const customCategories = [
  { id: 'home', name: '首页', href: '/' },
  { id: 'products', name: '商品管理', href: '/products' }
]

const currentUser = {
  name: '张三',
  avatar: '/images/avatar.jpg'
}
</script>
```

#### 样式特性

- 固定高度 60px
- 左右布局结构
- 悬停状态效果
- 支持主题色自定义

---

### MainContentLayout - 主内容布局组件

`src/components/MainContentLayout.vue`

主内容区域布局组件，包含左侧菜单栏和右侧内容区域，支持路由导航。

#### Props

| 属性名 | 类型 | 默认值 | 描述 |
|--------|------|--------|------|
| menuGroups | MenuGroup[] | 默认菜单 | 菜单分组配置 |

#### 类型定义

```typescript
interface MenuItem {
  id: string
  name: string
  href: string
  icon?: string
}

interface MenuGroup {
  title: string
  items: MenuItem[]
}
```

#### 使用示例

```vue
<template>
  <MainContentLayout :menuGroups="customMenuGroups">
    <!-- 自定义内容区域 -->
    <div class="custom-content">
      <h1>自定义页面内容</h1>
    </div>
  </MainContentLayout>
</template>

<script setup>
import MainContentLayout from '@/components/MainContentLayout.vue'

const customMenuGroups = [
  {
    title: '主要功能',
    items: [
      {
        id: 'dashboard',
        name: '仪表盘',
        href: '/dashboard',
        icon: '<svg>...</svg>' // SVG 图标
      }
    ]
  }
]
</script>
```

#### Slot 支持

- **默认 slot**: 主内容区域，如果不提供内容则显示 `<router-view />`

#### 样式特性

- 左侧固定宽度 260px 侧边栏
- 右侧自适应内容区域
- 菜单项悬停和激活状态
- 滚动条自定义样式

---

## 项目结构

```
src/
├── components/          # 组件目录
│   ├── TopHeader.vue   # 顶部导航栏
│   └── MainContentLayout.vue # 主内容布局
├── views/              # 页面视图
│   ├── Dashboard.vue   # 仪表盘页面
│   └── Users.vue       # 用户管理页面
├── router/             # 路由配置
│   └── index.ts        # 路由定义
├── App.vue             # 根组件
└── main.ts             # 应用入口
```

## 路由配置

项目使用 Vue Router 4，支持以下路由：

- `/` - 重定向到仪表盘
- `/dashboard` - 仪表盘页面
- `/users` - 用户管理页面
- `/analytics` - 数据分析页面（懒加载）
- `/roles` - 角色权限页面（懒加载）
- `/articles` - 文章管理页面（懒加载）
- `/media` - 媒体库页面（懒加载）
- `/settings` - 系统设置页面（懒加载）

## 自定义主题

### CSS 变量系统

项目使用完整的 CSS 变量系统，支持亮色和暗色主题无缝切换：

```css
/* 主要颜色变量 */
:root {
  --color-primary: #3b82f6;
  --color-primary-hover: #2563eb;
  --color-primary-light: #eff6ff;

  /* 文本颜色 */
  --color-text-primary: #1f2937;
  --color-text-secondary: #374151;
  --color-text-tertiary: #6b7280;

  /* 背景颜色 */
  --color-bg-primary: #ffffff;
  --color-bg-secondary: #f8fafc;
  --color-bg-tertiary: #f9fafb;

  /* 更多变量... */
}

/* 暗色主题 */
[data-theme="dark"] {
  --color-primary: #60a5fa;
  --color-text-primary: #f9fafb;
  --color-bg-primary: #1f2937;
  /* ... */
}
```

### 主题切换组件

内置 `ThemeSwitcher` 组件提供主题切换功能：

- 🌞 支持亮色/暗色主题切换
- 💾 自动保存用户偏好到 localStorage
- 🎯 响应系统主题偏好设置
- ⚡ 即时切换，无闪烁

#### 使用方法

```vue
<template>
  <ThemeSwitcher />
</template>

<script setup>
import ThemeSwitcher from '@/components/ThemeSwitcher.vue'
</script>
```

### 自定义主题色

通过修改 CSS 变量轻松自定义主题：

```css
:root {
  --color-primary: #10b981; /* 绿色主题 */
  --color-primary-hover: #059669;
  --color-primary-light: #d1fae5;
}
```

## 开发指南

1. **添加新页面**: 在 `src/views/` 目录下创建 Vue 组件
2. **配置路由**: 在 `src/router/index.ts` 中添加路由配置
3. **自定义菜单**: 通过 `MainContentLayout` 的 `menuGroups` prop 配置
4. **样式修改**: 修改组件内的 scoped CSS 或全局样式

## 许可证

MIT License
