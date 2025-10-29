<template>
  <div class="layout">
    <!-- Thanh bên trái -->
    <TheNavBar />

    <!-- Phần bên phải -->
    <div class="rightbody">
      <TheHeader />
      <main class="content">
        <RouterView />
      </main>
    </div>
  </div>
</template>

<script setup>
import TheNavBar from '@/layout/TheNavBar.vue'
import TheHeader from '@/layout/TheHeader.vue'
import { RouterView } from 'vue-router'
</script>

<style scoped>
.layout {
  display: flex;
  height: 100vh;
  background-color: #f6f8fc;
}

.rightbody {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.content {
  flex: 1;
  background-color: #f5f8ff;
}
</style>
