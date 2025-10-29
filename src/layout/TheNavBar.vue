<template>
  <div class="leftbody" :class="{ collapsed: isCollapsed }">
    <div>
      <RouterLink
        v-for="(item, index) in menuItems"
        :key="index"
        :to="item.router"
        custom
        v-slot="{ navigate, isActive }"
      >
        <div
          :class="[
            isActive ? 'btn-focus' : 'btn-navbar',
            index === 0 ? 'btn-top' : '',
            isCollapsed ? 'btn-collapsed' : ''
          ]"
          @click="navigate"
        >
          <Icon :icon-class="item.icon" color="white" />
          <p v-if="!isCollapsed">{{ item.label }}</p>
        </div>
      </RouterLink>
    </div>

    <div class="btn-close" :class="{ 'btn-collapsed': isCollapsed }" @click="toggleCollapse">
      <i class="fa-solid" :class="isCollapsed ? 'fa-chevron-right' : 'fa-chevron-left'"></i>
    </div>
  </div>
</template>

<script setup>
import { RouterLink } from 'vue-router'
import Icon from '@/components/ms-icon/Icon.vue'
import { ref } from 'vue'

const menuItems = [
  { icon: 'icon-overview', label: 'Tổng quan', router: '/overview' },
  { icon: 'icon-asset', label: 'Tài sản', router: '/asset' },
  { icon: 'icon-asset-htdb', label: 'Tài sản HT-ĐB', router: '/asset-htdb' },
  { icon: 'icon-tool', label: 'Công cụ dụng cụ', router: '/tool' },
  { icon: 'icon-category', label: 'Danh mục', router: '/category' },
  { icon: 'icon-search', label: 'Tra cứu', router: '/search' },
  { icon: 'icon-report', label: 'Báo cáo', router: '/report' },
]

const isCollapsed = ref(false)
function toggleCollapse() {
  isCollapsed.value = !isCollapsed.value
}
</script>

<style scoped>
.leftbody {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  background-color: #1e2d3d;
  color: white;
  width: 250px;
  min-width: 250px;
  transition: all 0.3s ease;
  padding: 20px 10px;
  box-sizing: border-box;
}

.collapsed {
  width: 70px;
  min-width: 70px;
  padding: 20px 5px;
}

.btn-navbar,
.btn-focus {
  display: flex;
  align-items: center;
  gap: 10px;
  height: 44px;
  border-radius: 8px;
  cursor: pointer;
  padding: 0 10px;
  transition: all 0.25s ease;
  margin-bottom: 8px;
}

.btn-navbar:hover {
  background-color: #2d3e50;
}

.btn-focus {
  background-color: #3d5873;
}

.btn-collapsed {
  justify-content: center;
  padding: 0 !important;
}

.btn-close {
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 8px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}
.btn-close:hover {
  background-color: #2d3e50;
}
</style>
