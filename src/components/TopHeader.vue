<template>
  <header class="top-header">
    <div class="header-left">
      <div class="site-brand">
        <div class="site-icon">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M12 2L2 7L12 12L22 7L12 2Z" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/>
            <path d="M2 17L12 22L22 17" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/>
            <path d="M2 12L12 17L22 12" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/>
          </svg>
        </div>
        <h1 class="site-title">{{ siteTitle }}</h1>
      </div>
      <nav class="main-categories">
        <a
          v-for="category in categories"
          :key="category.id"
          :href="category.href"
          class="category-link"
          :class="{ active: category.active }"
        >
          {{ category.name }}
        </a>
      </nav>
    </div>
    <div class="header-right">
      <div class="header-actions">
        <ThemeSwitcher />
      </div>
      <div class="user-section">
        <div class="user-avatar">
          <img :src="user.avatar" :alt="user.name" />
        </div>
        <span class="user-name">{{ user.name }}</span>
        <div class="user-dropdown">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M6 9L12 15L18 9" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import ThemeSwitcher from './ThemeSwitcher.vue'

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

interface Props {
  siteTitle?: string
  categories?: Category[]
  user?: User
}

withDefaults(defineProps<Props>(), {
  siteTitle: 'Admin Dashboard',
  categories: () => [
    { id: 'dashboard', name: '仪表盘', href: '/dashboard', active: true },
    { id: 'users', name: '用户管理', href: '/users' },
    { id: 'content', name: '内容管理', href: '/content' },
    { id: 'system', name: '系统设置', href: '/system' }
  ],
  user: () => ({
    name: '管理员',
    avatar: 'https://via.placeholder.com/32x32?text=A'
  })
})
</script>

<style scoped>
.top-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: var(--header-height);
  padding: 0 var(--space-xl);
}

.header-left {
  display: flex;
  align-items: center;
  gap: var(--space-2xl);
}

.site-brand {
  display: flex;
  align-items: center;
  gap: var(--space-md);
}

.site-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  color: var(--color-primary);
}

.site-title {
  font-size: 18px;
  font-weight: 600;
  color: var(--color-text-primary);
  margin: 0;
}

.main-categories {
  display: flex;
  align-items: center;
  gap: var(--space-xl);
}

.category-link {
  padding: var(--space-sm) var(--space-lg);
  text-decoration: none;
  color: var(--color-text-primary);
  font-weight: 700;
  font-size: 15px;
  border-radius: var(--radius-md);
}

/* 移除悬浮和激活状态样式 */
.category-link:hover {
  color: var(--color-text-primary);
}

.category-link.active {
  color: var(--color-text-primary);
}

.header-right {
  display: flex;
  align-items: center;
  gap: var(--space-lg);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: var(--space-md);
}

.user-section {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  padding: var(--space-xs) var(--space-md);
  border-radius: var(--radius-lg);
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.user-section:hover {
  background-color: var(--color-bg-tertiary);
}

.user-avatar {
  width: 32px;
  height: 32px;
  border-radius: var(--radius-full);
  overflow: hidden;
}

.user-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.user-name {
  font-size: 14px;
  font-weight: 500;
  color: var(--color-text-secondary);
}

.user-dropdown {
  display: flex;
  align-items: center;
  color: var(--color-text-quaternary);
}
</style>