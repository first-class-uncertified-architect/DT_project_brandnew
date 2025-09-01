<template>
  <div class="dashboard">
    <img 
      src="/show.png" 
      alt="项目展示" 
      class="fullscreen-image"
    />
  </div>
</template>

<script setup>
// 简化的仪表板，只显示一张图片
</script>

<style scoped>
.dashboard {
  width: 100%;
  height: 100vh;
  margin: 0;
  padding: 0;
  overflow: hidden;
  position: relative;
}

.fullscreen-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  margin: 0;
  padding: 0;
  border: none;
  outline: none;
}
</style>