<script setup>
import Calculator from './components/Calculator.vue'
</script>

<template>
  <main class="app">
    <Calculator />
  </main>
</template>

<style scoped>
.app {
  box-sizing: border-box;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 24px 0;
}
</style>
