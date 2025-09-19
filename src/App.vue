<script setup lang="ts">
import TopHeader from './components/TopHeader.vue'
import MainContentLayout from './components/MainContentLayout.vue'
</script>

<template>
  <div id="app">
    <TopHeader />
    <MainContentLayout />
  </div>
</template>

<style>
/* App.vue 使用统一的应用背景色，无其他装饰 */
#app {
  height: 100vh;
  width: 100vw;
  background: var(--color-app-bg);
}
</style>
