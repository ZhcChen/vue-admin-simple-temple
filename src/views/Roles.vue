<template>
  <div class="roles-view">
    <div class="page-header">
      <h1>角色权限</h1>
      <p>管理系统角色和权限配置</p>
    </div>
    <div class="roles-content">
      <p>角色权限页面正在开发中...</p>
    </div>
  </div>
</template>

<script setup lang="ts">
// Roles logic will go here
</script>

<style scoped>
.roles-view {
  padding: 0;
}

.page-header h1 {
  font-size: 28px;
  font-weight: 600;
  color: var(--color-text-primary);
  margin: 0 0 var(--space-sm) 0;
}

.page-header p {
  color: var(--color-text-tertiary);
  margin: 0 0 var(--space-2xl) 0;
}

.roles-content {
  background: var(--color-bg-primary);
  border-radius: var(--radius-lg);
  padding: var(--space-xl);
  box-shadow: var(--shadow-md);
}
</style>