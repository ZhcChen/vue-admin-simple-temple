<template>
  <div class="main-content-layout">
    <aside class="sidebar">
      <nav class="sidebar-nav">
        <div class="nav-group" v-for="group in menuGroups" :key="group.title">
          <h3 class="nav-group-title">{{ group.title }}</h3>
          <ul class="nav-menu">
            <li v-for="item in group.items" :key="item.id" class="nav-item">
              <router-link
                :to="item.href"
                class="nav-link"
                :class="{ active: $route.path === item.href }"
              >
                <span class="nav-icon" v-if="item.icon" v-html="item.icon"></span>
                <span class="nav-text">{{ item.name }}</span>
              </router-link>
            </li>
          </ul>
        </div>
      </nav>
    </aside>
    <main class="content-area">
      <div class="content-wrapper">
        <slot>
          <router-view />
        </slot>
      </div>
    </main>
  </div>
</template>

<script setup lang="ts">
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

interface Props {
  menuGroups?: MenuGroup[]
}

withDefaults(defineProps<Props>(), {
  menuGroups: () => [
    {
      title: '主要功能',
      items: [
        {
          id: 'dashboard',
          name: '仪表盘',
          href: '/dashboard',
          icon: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 13L12 2L21 13H19V21H14V16H10V21H5V13H3Z" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/></svg>'
        },
        {
          id: 'analytics',
          name: '数据分析',
          href: '/analytics',
          icon: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M18 20V10M12 20V4M6 20V14" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>'
        }
      ]
    },
    {
      title: '用户管理',
      items: [
        {
          id: 'users',
          name: '用户列表',
          href: '/users',
          icon: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M20 21V19C20 17.9391 19.5786 16.9217 18.8284 16.1716C18.0783 15.4214 17.0609 15 16 15H8C6.93913 15 5.92172 15.4214 5.17157 16.1716C4.42142 16.9217 4 17.9391 4 19V21" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="7" r="4" stroke="currentColor" stroke-width="2"/></svg>'
        },
        {
          id: 'roles',
          name: '角色权限',
          href: '/roles',
          icon: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M9 12L11 14L15 10M21 12C21 16.9706 16.9706 21 12 21C7.02944 21 3 16.9706 3 12C3 7.02944 7.02944 3 12 3C16.9706 3 21 7.02944 21 12Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>'
        }
      ]
    },
    {
      title: '内容管理',
      items: [
        {
          id: 'articles',
          name: '文章管理',
          href: '/articles',
          icon: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14 2H6C5.46957 2 4.96086 2.21071 4.58579 2.58579C4.21071 2.96086 4 3.46957 4 4V20C4 20.5304 4.21071 21.0391 4.58579 21.4142C4.96086 21.7893 5.46957 22 6 22H18C18.5304 22 19.0391 21.7893 19.4142 21.4142C19.7893 21.0391 20 20.5304 20 20V8L14 2Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/><polyline points="14,2 14,8 20,8" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>'
        },
        {
          id: 'media',
          name: '媒体库',
          href: '/media',
          icon: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="3" width="18" height="18" rx="2" ry="2" stroke="currentColor" stroke-width="2"/><circle cx="8.5" cy="8.5" r="1.5" stroke="currentColor" stroke-width="2"/><polyline points="21,15 16,10 5,21" stroke="currentColor" stroke-width="2"/></svg>'
        }
      ]
    },
    {
      title: '系统设置',
      items: [
        {
          id: 'settings',
          name: '基础设置',
          href: '/settings',
          icon: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="3" stroke="currentColor" stroke-width="2"/><path d="M19.4 15C19.2669 15.3016 19.2272 15.6362 19.286 15.9606C19.3448 16.285 19.4995 16.5843 19.73 16.82L19.79 16.88C19.976 17.0657 20.1235 17.2863 20.2241 17.5291C20.3248 17.7719 20.3766 18.0322 20.3766 18.295C20.3766 18.5578 20.3248 18.8181 20.2241 19.0609C20.1235 19.3037 19.976 19.5243 19.79 19.71C19.6043 19.896 19.3837 20.0435 19.1409 20.1441C18.8981 20.2448 18.6378 20.2966 18.375 20.2966C18.1122 20.2966 17.8519 20.2448 17.6091 20.1441C17.3663 20.0435 17.1457 19.896 16.96 19.71L16.9 19.65C16.6643 19.4195 16.365 19.2648 16.0406 19.206C15.7162 19.1472 15.3816 19.1869 15.08 19.32C14.7842 19.4468 14.532 19.6572 14.3543 19.9255C14.1766 20.1938 14.0813 20.5082 14.08 20.83V21C14.08 21.5304 13.8693 22.0391 13.4942 22.4142C13.1191 22.7893 12.6104 23 12.08 23C11.5496 23 11.0409 22.7893 10.6658 22.4142C10.2907 22.0391 10.08 21.5304 10.08 21V20.91C10.0723 20.579 9.96512 20.2573 9.77251 19.9854C9.5799 19.7135 9.31074 19.5043 9 19.38C8.69838 19.2469 8.36381 19.2072 8.03941 19.266C7.71502 19.3248 7.41568 19.4795 7.18 19.71L7.12 19.77C6.93425 19.956 6.71368 20.1035 6.47088 20.2041C6.22808 20.3048 5.96783 20.3566 5.705 20.3566C5.44217 20.3566 5.18192 20.3048 4.93912 20.2041C4.69632 20.1035 4.47575 19.956 4.29 19.77C4.10405 19.5843 3.95653 19.3637 3.85588 19.1209C3.75523 18.8781 3.70343 18.6178 3.70343 18.355C3.70343 18.0922 3.75523 17.8319 3.85588 17.5891C3.95653 17.3463 4.10405 17.1257 4.29 16.94L4.35 16.88C4.58054 16.6443 4.73519 16.345 4.794 16.0206C4.85282 15.6962 4.81312 15.3616 4.68 15.06C4.55324 14.7642 4.34276 14.512 4.07447 14.3343C3.80618 14.1566 3.49179 14.0613 3.17 14.06H3C2.46957 14.06 1.96086 13.8493 1.58579 13.4742C1.21071 13.0991 1 12.5904 1 12.06C1 11.5296 1.21071 11.0209 1.58579 10.6458C1.96086 10.2707 2.46957 10.06 3 10.06H3.09C3.42099 10.0523 3.742 9.94512 4.01389 9.75251C4.28578 9.5599 4.49502 9.29074 4.62 8.98C4.75312 8.67838 4.79282 8.34381 4.734 8.01941C4.67519 7.69502 4.52054 7.39568 4.29 7.16L4.23 7.1C4.04405 6.91425 3.89653 6.69368 3.79588 6.45088C3.69523 6.20808 3.64343 5.94783 3.64343 5.685C3.64343 5.42217 3.69523 5.16192 3.79588 4.91912C3.89653 4.67632 4.04405 4.45575 4.23 4.27C4.41575 4.08405 4.63632 3.93653 4.87912 3.83588C5.12192 3.73523 5.38217 3.68343 5.645 3.68343C5.90783 3.68343 6.16808 3.73523 6.41088 3.83588C6.65368 3.93653 6.87425 4.08405 7.06 4.27L7.12 4.33C7.35568 4.56054 7.65502 4.71519 7.97941 4.774C8.30381 4.83282 8.63838 4.79312 8.94 4.66C9.23579 4.53324 9.48802 4.32276 9.66571 4.05447C9.8434 3.78618 9.93866 3.47179 9.94 3.15V3C9.94 2.46957 10.1507 1.96086 10.5258 1.58579C10.9009 1.21071 11.4096 1 11.94 1C12.4704 1 12.9791 1.21071 13.3542 1.58579C13.7293 1.96086 13.94 2.46957 13.94 3V3.09C13.9413 3.41179 14.0366 3.72618 14.2143 3.99447C14.392 4.26276 14.6442 4.47324 14.94 4.6C15.2416 4.73312 15.5762 4.77282 15.9006 4.714C16.225 4.65519 16.5243 4.50054 16.76 4.27L16.82 4.21C17.0057 4.02405 17.2263 3.87653 17.4691 3.77588C17.7119 3.67523 17.9722 3.62343 18.235 3.62343C18.4978 3.62343 18.7581 3.67523 19.0009 3.77588C19.2437 3.87653 19.4643 4.02405 19.65 4.21C19.836 4.39575 19.9835 4.61632 20.0841 4.85912C20.1848 5.10192 20.2366 5.36217 20.2366 5.625C20.2366 5.88783 20.1848 6.14808 20.0841 6.39088C19.9835 6.63368 19.836 6.85425 19.65 7.04L19.59 7.1C19.3595 7.33568 19.2048 7.63502 19.146 7.95941C19.0872 8.28381 19.1269 8.61838 19.26 8.92C19.3868 9.21579 19.5972 9.46802 19.8655 9.64571C20.1338 9.8234 20.4482 9.91866 20.77 9.92H20.93C21.4604 9.92 21.9691 10.1307 22.3442 10.5058C22.7193 10.8809 22.93 11.3896 22.93 11.92C22.93 12.4504 22.7193 12.9591 22.3442 13.3342C21.9691 13.7093 21.4604 13.92 20.93 13.92H20.84C20.5182 13.9213 20.2038 14.0166 19.9355 14.1943C19.6672 14.372 19.4568 14.6242 19.33 14.92V15Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>'
        }
      ]
    }
  ]
})
</script>

<style scoped>
.main-content-layout {
  display: flex;
  height: calc(100vh - var(--header-height));
}

.sidebar {
  min-width: var(--sidebar-min-width);
  overflow-y: auto;
}

.sidebar-nav {
  padding: var(--space-xl) 8px;
}

.nav-group {
  margin-bottom: var(--space-xl);
}

.nav-group:last-child {
  margin-bottom: 0;
}

.nav-group-title {
  font-size: 12px;
  font-weight: 600;
  color: var(--color-text-quaternary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin: 0 0 var(--space-md) 12px;
}

.nav-menu {
  list-style: none;
  margin: 0;
  padding: 0;
}

.nav-item {
  margin: 0 0 4px 0;
}

.nav-item:last-child {
  margin-bottom: 0;
}

.nav-link {
  display: flex;
  align-items: center;
  gap: var(--space-md);
  padding: 10px 12px;
  text-decoration: none;
  color: var(--color-text-tertiary);
  font-weight: 500;
  transition: all 0.2s ease;
  border-radius: 20px;
}

.nav-link:hover {
  color: var(--color-primary);
  background-color: var(--color-bg-tertiary);
  border-radius: 20px;
}

.nav-link.active {
  color: var(--color-primary);
  background-color: var(--color-primary-light);
  border-radius: 20px;
}

.nav-icon {
  display: flex;
  align-items: center;
  color: inherit;
}

.nav-text {
  font-size: 14px;
}

.content-area {
  flex: 1;
  overflow: hidden;
}

.content-wrapper {
  height: 100%;
  padding: var(--space-xl);
  overflow-y: auto;
}
</style>