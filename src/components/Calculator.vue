<script setup>
const modeLabel = '标准'
const expression = ''
const currentValue = '0'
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

    <div class="display">
      <div class="expression">{{ expression }}</div>
      <div class="current">{{ currentValue }}</div>
    </div>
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

.display {
  padding: 12px 16px;
  text-align: right;
}

.expression {
  min-height: 1.5em;
  font-size: 14px;
  line-height: 1.5;
}

.current {
  font-size: 48px;
  line-height: 1.1;
}
</style>
