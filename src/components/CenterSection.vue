<template>
  <div class="center-section">
    <div class="section-container">
      <div class="section-header">
         <CenterTopSection />
      </div>
      <div class="section-content">
        <CenterBottomSection />
      </div>
    </div>
  </div>
</template>

<script setup>
import CenterTopSection from './CenterTopSection.vue'
import CenterBottomSection from './CenterBottomSection.vue'
</script>

<style scoped>
.center-section {
  flex: 1;
  border-right: 1px solid #e4e7ed;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.section-container {
  margin-bottom: 20px;
  height: 100%;
  display: flex;
  flex-direction: column;
  border: 1px solid #e4e7ed;
  border-radius: 4px;
  overflow: hidden;
}

.section-header {
  height: 50px;
  border-bottom: 1px solid #e4e7ed;
  font-weight: bold;
  color: #303133;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.section-content {
  padding: 0;
  flex: 1;
  display: flex;
  flex-direction: column;
}
</style>