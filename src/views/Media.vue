<template>
  <div class="media-view">
    <div class="page-header">
      <h1>媒体库</h1>
      <p>管理系统媒体文件和资源</p>
    </div>
    <div class="media-content">
      <p>媒体库页面正在开发中...</p>
    </div>
  </div>
</template>

<script setup lang="ts">
// Media logic will go here
</script>

<style scoped>
.media-view {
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

.media-content {
  background: var(--color-bg-primary);
  border-radius: var(--radius-lg);
  padding: var(--space-xl);
  box-shadow: var(--shadow-md);
}
</style>