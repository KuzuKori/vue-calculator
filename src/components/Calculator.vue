<script setup>
const modeLabel = '标准'
</script>

<template>
  <section class="calculator">
    <header class="top-bar">
      <div class="top-bar-left">
        <span>☰</span>
        <span>{{ modeLabel }}</span>
      </div>

      <div class="top-bar-right">
        <span>—</span>
        <span>□</span>
        <span>✕</span>
      </div>
    </header>
  </section>
</template>

<style scoped>
.calculator {
  width: 320px;
}

.top-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.top-bar-left,
.top-bar-right {
  display: flex;
  align-items: center;
  gap: 12px;
}
</style>
