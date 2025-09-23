<template>
  <div class="analytics-view">
    <div class="page-header">
      <h1>数据分析</h1>
      <p>查看系统数据统计和分析报告</p>
    </div>
    <Card>
      <p>数据分析页面正在开发中...</p>
    </Card>
  </div>
</template>

<script setup lang="ts">
import Card from '../components/Card.vue'
// Analytics logic will go here
</script>

<style scoped>
.analytics-view {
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