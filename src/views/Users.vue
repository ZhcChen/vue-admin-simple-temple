<template>
  <div class="users-view">
    <div class="page-header">
      <h1>用户管理</h1>
      <p>管理系统用户和权限</p>
    </div>

    <Card>
      <template #header>
        <div class="card-header">
          <h2>用户列表</h2>
          <button class="btn-primary">添加用户</button>
        </div>
      </template>

      <div class="users-table">
        <table>
          <thead>
            <tr>
              <th>用户名</th>
              <th>邮箱</th>
              <th>角色</th>
              <th>状态</th>
              <th>操作</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="user in users" :key="user.id">
              <td>{{ user.name }}</td>
              <td>{{ user.email }}</td>
              <td>{{ user.role }}</td>
              <td>
                <span class="status" :class="user.status">
                  {{ user.status === 'active' ? '活跃' : '禁用' }}
                </span>
              </td>
              <td>
                <button class="btn-sm">编辑</button>
                <button class="btn-sm btn-danger">删除</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </Card>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Card from '../components/Card.vue'

interface User {
  id: number
  name: string
  email: string
  role: string
  status: 'active' | 'inactive'
}

const users = ref<User[]>([
  { id: 1, name: '张三', email: 'zhangsan@example.com', role: '管理员', status: 'active' },
  { id: 2, name: '李四', email: 'lisi@example.com', role: '编辑', status: 'active' },
  { id: 3, name: '王五', email: 'wangwu@example.com', role: '用户', status: 'inactive' }
])
</script>

<style scoped>
.users-view {
  padding: 0;
}

.page-header {
  margin-bottom: var(--space-2xl);
}

.page-header h1 {
  font-size: 28px;
  font-weight: 600;
  color: var(--color-text-primary);
  margin: 0 0 var(--space-sm) 0;
}

.page-header p {
  color: var(--color-text-tertiary);
  margin: 0;
}


.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card-header h2 {
  font-size: 18px;
  font-weight: 600;
  color: var(--color-text-primary);
  margin: 0;
}

.btn-primary {
  background: var(--color-primary);
  color: var(--color-text-white);
  border: none;
  padding: var(--space-sm) var(--space-lg);
  border-radius: var(--radius-md);
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.btn-primary:hover {
  background: var(--color-primary-hover);
}

.users-table {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  background: var(--color-bg-primary);
}

th, td {
  text-align: left;
  padding: var(--space-md);
  border-bottom: 1px solid var(--color-border-primary);
}

th {
  font-weight: 600;
  color: var(--color-text-secondary);
  background: var(--color-bg-tertiary);
}

td {
  color: var(--color-text-tertiary);
}

.status {
  padding: var(--space-xs) var(--space-sm);
  border-radius: var(--radius-sm);
  font-size: 12px;
  font-weight: 500;
}

.status.active {
  background: var(--color-success-bg);
  color: var(--color-success-text);
}

.status.inactive {
  background: var(--color-danger-bg);
  color: var(--color-danger-text);
}

.btn-sm {
  padding: var(--space-xs) var(--space-sm);
  border: 1px solid var(--color-border-secondary);
  background: var(--color-bg-primary);
  border-radius: var(--radius-sm);
  font-size: 12px;
  cursor: pointer;
  margin-right: var(--space-sm);
  transition: all 0.2s ease;
}

.btn-sm:hover {
  background: var(--color-bg-tertiary);
}

.btn-danger {
  border-color: var(--color-danger);
  color: var(--color-danger);
}

.btn-danger:hover {
  background: var(--color-danger-bg);
}
</style>