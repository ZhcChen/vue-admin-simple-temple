<template>
  <div class="roles-view">
    <div class="page-header">
      <h1>角色权限</h1>
      <p>管理系统角色和权限配置</p>
    </div>
    <Card>
      <p>角色权限页面正在开发中...</p>
    </Card>
  </div>
</template>

<script setup lang="ts">
import Card from '../components/Card.vue'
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

</style>