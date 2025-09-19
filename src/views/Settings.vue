<template>
  <div class="settings-view">
    <div class="page-header">
      <h1>系统设置</h1>
      <p>配置系统基础参数和选项</p>
    </div>
    <div class="settings-content">
      <p>系统设置页面正在开发中...</p>
    </div>
  </div>
</template>

<script setup lang="ts">
// Settings logic will go here
</script>

<style scoped>
.settings-view {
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

.settings-content {
  background: var(--color-bg-primary);
  border-radius: var(--radius-lg);
  padding: var(--space-xl);
  box-shadow: var(--shadow-md);
}
</style>