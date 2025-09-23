<template>
  <div class="settings-view">
    <div class="page-header">
      <h1>系统设置</h1>
      <p>配置系统基础参数和选项</p>
    </div>
    <Card>
      <p>系统设置页面正在开发中...</p>
    </Card>
  </div>
</template>

<script setup lang="ts">
import Card from '../components/Card.vue'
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

</style>