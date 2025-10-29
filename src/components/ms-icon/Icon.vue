<template>
  <div :class="[props.iconClass, setColor()]"></div>
</template>

<script setup>
const props = defineProps(['iconClass', 'color'])

function setColor() {
  if (props.color === 'white') return 'whiteColor'
  else if (props.color === 'green') return 'success'
  else if (props.color === 'red') return 'warning'
  else return 'defaultColor' // màu mặc định (đen)
}
</script>

<style scoped>
/* --- Cấu hình chung cho tất cả icon --- */
[class^="icon-"] {
  mask-image: url('@/assets/icons/ICON.svg');
  mask-repeat: no-repeat;
  mask-size: 504px 754px; /* Kích thước SVG gốc */
  width: 24px;
  height: 24px;
  display: inline-block;
}

/* --- Vị trí từng icon trong sprite --- */
.icon-overview   { mask-position: -21px  -153px; }
.icon-asset      { mask-position: -65px  -197px; }
.icon-asset-htdb { mask-position: -110px -153px; }
.icon-tool       { mask-position: -153px -153px; }
.icon-category   { mask-position: -197px -155px; }
.icon-search     { mask-position: -241px -153px; }
.icon-report     { mask-position: -329px -153px; }

.icon-notification { mask-position: -332px -109px; }
.icon-grid         { mask-position: -199px -23px; }
.icon-help         { mask-position: -67px -67px; }
.icon-avatar       { mask-position: -23px -23px; }

/* --- Màu --- */
.defaultColor { background-color: #000; } /* Mặc định: đen */
.whiteColor   { background-color: var(--misa-c-white); }
.warning      { background-color: var(--misa-c-red); }
.success      { background-color: var(--misa-c-green); }
</style>
