<template>
  <div class="left-section">
    <div class="section-part top-part">
      <TopSection />
    </div>
    <div class="section-part middle-part">
      <MiddleSection />
    </div>
    <div class="section-part bottom-part">
      <BottomSection />
    </div>
  </div>
</template>

<script setup>
import TopSection from './TopSection.vue';
import MiddleSection from './MiddleSection.vue';
import BottomSection from './BottomSection.vue';
</script>

<style scoped>
.left-section {
  width: 250px;
  border-right: 1px solid #e4e7ed;
  border-right: none;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.section-part {
  border-bottom: 1px solid #e4e7ed;
}

.section-part:last-child {
  border-bottom: none;
}

.top-part {
  height: 50px;
}

.middle-part {
  flex: 1;
}

.bottom-part {
  
}
</style>