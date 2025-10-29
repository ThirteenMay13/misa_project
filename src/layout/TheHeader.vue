<template>
  <header class="header">
    <!-- BÊN TRÁI -->
    <div class="header-left">
      <h1 class="page-title">Danh sách tài sản</h1>
    </div>

    <!-- BÊN PHẢI -->
    <div class="header-right">
      <!-- Tên đơn vị (chỉ là chữ, không dropdown) -->
      <div class="org-name">Sở tài chính</div>

      <!-- Năm -->
      <div class="dropdown year">
        <select aria-label="Chọn năm">
          <option>Năm 2021</option>
          <option>Năm 2022</option>
          <option>Năm 2023</option>
          <option>Năm 2024</option>
        </select>
      </div>

      <!-- Icon group -->
      <div class="icon-group">
        <Icon icon-class="icon-notification"  />
        <Icon icon-class="icon-grid"  />
        <Icon icon-class="icon-help"  />
        <Icon icon-class="icon-avatar"  />
      </div>
    </div>
  </header>
</template>

<script setup>
import Icon from '@/components/ms-icon/Icon.vue'
</script>

<style scoped>
.header {
  width: 100%;
  height: 52px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
  box-sizing: border-box;
  background-color: #fff;
  border-bottom: 1px solid #e9ecef;
}

/* LEFT */
.header-left .page-title {
  font-size: 14px;
  font-weight: 700;
  color: #111827;
  margin: 0;
}

/* RIGHT */
.header-right {
  display: flex;
  align-items: center;
  gap: 18px;
}

/* Tên đơn vị (chỉ chữ) */
.org-name {
  font-size: 14px;
  color: #1f2937;
  font-weight: 500;
  white-space: nowrap;
  padding-left: 6px;
  padding-right: 6px;
}

/* Năm select */
.dropdown {
  display: flex;
  align-items: center;
  gap: 6px;
}

.dropdown select {
  border: none;
  background-color: #e6f4f9; /* màu nền xanh nhạt */
  border-radius: 6px;
  padding: 6px 10px;
  font-size: 13px;
  color: #111; /* 🔹 chữ màu đen */
  outline: none;
  cursor: pointer;
}

.dropdown select option {
  color: #111; /* 🔹 chữ trong danh sách cũng màu đen */
}

/* icon group */
.icon-group {
  display: flex;
  align-items: center;
  gap: 14px;
}

/* Icon style */
:deep(.icon-notification),
:deep(.icon-grid),
:deep(.icon-help),
:deep(.icon-avatar) {
  width: 20px;
  height: 20px;
  cursor: pointer;
  transition: opacity 0.15s ease, transform 0.15s ease;
}

:deep(.icon-notification):hover,
:deep(.icon-grid):hover,
:deep(.icon-help):hover,
:deep(.icon-avatar):hover {
  opacity: 0.7;
  transform: translateY(-1px);
}
</style>
