<template>
  <div class="app-container">
    <div class="main-content">
      <LeftSection />
      <CenterSection />
      <RightSection />
    </div>
  </div>
</template>

<script setup>
import LeftSection from './components/LeftSection.vue'
import CenterSection from './components/CenterSection.vue'
import RightSection from './components/RightSection.vue'
</script>

<style >

html, body {
  height: 100%;
  margin: 0;
  padding: 0;
}
#app {
  height: 100%;
  margin: 0;
  padding: 0;
}
</style>
<style scoped>

.app-container {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.main-content {
  flex: 1;
  display: flex;
  overflow:hidden;
  gap: 0;
  height: 100%;
}
</style>