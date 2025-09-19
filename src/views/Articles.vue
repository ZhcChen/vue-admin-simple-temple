<template>
  <div class="articles-view">
    <div class="page-header">
      <h1>文章管理</h1>
      <p>创建和管理系统内容文章</p>
    </div>
    <div class="articles-content">
      <p>文章管理页面正在开发中...</p>
    </div>
  </div>
</template>

<script setup lang="ts">
// Articles logic will go here
</script>

<style scoped>
.articles-view {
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

.articles-content {
  background: var(--color-bg-primary);
  border-radius: var(--radius-lg);
  padding: var(--space-xl);
  box-shadow: var(--shadow-md);
}
</style>