<script setup>
import { ref } from 'vue'

const modeLabel = '标准'
const expression = ''
const currentValue = ref('0')
const keys = [
  '%', 'CE', 'C', '⌫',
  '1/x', 'x²', '²√x', '÷',
  '7', '8', '9', '×',
  '4', '5', '6', '−',
  '1', '2', '3', '+',
  '±', '0', '.', '=',
]

function isDigit(label) {
  return label.length === 1 && '0123456789'.includes(label)
}

function pressDigit(digit) {
  if (!isDigit(digit)) return

  if (currentValue.value === '0') {
    if (digit !== '0') {
      currentValue.value = digit
    }
    return
  }

  if (currentValue.value.length >= 16) return

  currentValue.value += digit
}

function pressDot() {
  if (currentValue.value.includes('.')) return
  if (currentValue.value.length >= 16) return

  currentValue.value += '.'
}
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

    <div class="keys">
      <template v-for="label in keys" :key="label">
        <button
          v-if="isDigit(label)"
          type="button"
          :data-key="label"
          @click="pressDigit(label)"
        >
          {{ label }}
        </button>
        <button
          v-else-if="label === '.'"
          type="button"
          :data-key="label"
          @click="pressDot()"
        >
          {{ label }}
        </button>
        <button v-else type="button" :data-key="label">
          {{ label }}
        </button>
      </template>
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

.keys {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 48px;
  gap: 4px;
  padding: 4px 6px 6px;
}

.keys button {
  padding: 12px 0;
  font-size: 16px;
}
</style>
