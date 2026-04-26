<template>
  <div class="center-top-section">
    <p>这是一个基于 Vite 和 Element Plus 搭建的基础项目</p>
    <el-button type="primary" @click="showMessage">点击测试</el-button>
  </div>
</template>

<script setup>
import { ElMessage } from 'element-plus'

const showMessage = () => {
  ElMessage.success('测试成功！这是一个 Element Plus 的消息提示')
}
</script>

<style scoped>
.center-top-section {
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  border-bottom: 1px solid #e4e7ed;
}
</style>