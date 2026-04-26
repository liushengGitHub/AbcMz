<template>
  <div class="right-section">
    <div class="section-container">
      <div class="section-header">
        <UpperSection />
      </div>
      <div class="section-content">
        <LowerSection />
      </div>
    </div>
  </div>
</template>

<script>
import UpperSection from './UpperSection.vue'
import LowerSection from './LowerSection.vue'

export default {
  components: {
    UpperSection,
    LowerSection
  }
}
</script>

<style scoped>
.right-section {
  width: 250px;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.section-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  border: 1px solid #e4e7ed;
  border-left: none;
  border-radius: 4px;
  overflow: hidden;
}

.section-header {
  height: 50px;
  border-bottom: 1px solid #e4e7ed;
  font-weight: bold;
  color: #303133;
}

.section-content {
  padding: 0;
  flex: 1;
  display: flex;
  flex-direction: column;
}
</style>