<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'

const modeLabel = '标准'
const ERROR_MESSAGE = '除数不能为零'
const expression = ref('')
const currentValue = ref('0')
const entryToken = ref(null)
const prevValue = ref(null)
const operator = ref(null)
const waitingForOperand = ref(false)
const lastOperator = ref(null)
const lastOperand = ref(null)
const justEvaluated = ref(false)
const isError = ref(false)
const history = ref([])
const isHistoryOpen = ref(false)
const keys = [
  '%', 'CE', 'C', '⌫',
  '1/x', 'x²', '²√x', '÷',
  '7', '8', '9', '×',
  '4', '5', '6', '−',
  '1', '2', '3', '+',
  '±', '0', '.', '=',
]

const currentSizeClass = computed(() => {
  const length = currentValue.value.length
  return {
    'current-s': length > 11 && length <= 17,
    'current-xs': length > 17,
  }
})

const keyboardMap = {
  '0': '0', '1': '1', '2': '2', '3': '3', '4': '4',
  '5': '5', '6': '6', '7': '7', '8': '8', '9': '9',
  '.': '.',
  '+': '+',
  '-': '−',
  '*': '×',
  '/': '÷',
  'Enter': '=',
  'Backspace': '⌫',
  'Escape': 'C',
  '%': '%',
}

function isDigit(label) {
  return label.length === 1 && '0123456789'.includes(label)
}

function isOperator(label) {
  return ['+', '−', '×', '÷'].includes(label)
}

function isUnary(label) {
  return ['1/x', 'x²', '²√x'].includes(label)
}

function formatNumber(value) {
  if (!Number.isFinite(value)) return String(value)

  if (Math.abs(value) >= 1e16) {
    return Number(value.toPrecision(15)).toExponential()
  }

  if (Number.isInteger(value)) return String(value)

  const r15 = Number(value.toPrecision(15))
  if (Number.isInteger(r15)) return String(r15)

  const r12 = Number(value.toPrecision(12))
  if (Math.abs(r15 - r12) <= Math.abs(r15) * 1e-14) return String(r12)

  return String(r15)
}

function compute(left, operatorSymbol, right) {
  const a = Number(left)
  const b = Number(right)

  switch (operatorSymbol) {
    case '+':
      return formatNumber(a + b)
    case '−':
      return formatNumber(a - b)
    case '×':
      return formatNumber(a * b)
    case '÷':
      return formatNumber(a / b)
    default:
      return String(right)
  }
}

function isDivideByZero(operatorSymbol, right) {
  return operatorSymbol === '÷' && Number(right) === 0
}

function pressDigit(digit) {
  if (!isDigit(digit)) return

  if (justEvaluated.value) {
    startNewEntry(digit)
    return
  }

  if (waitingForOperand.value) {
    currentValue.value = digit
    waitingForOperand.value = false
    return
  }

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
  if (justEvaluated.value) {
    startNewEntry('0.')
    return
  }

  if (waitingForOperand.value) {
    currentValue.value = '0.'
    waitingForOperand.value = false
    return
  }

  if (currentValue.value.includes('.')) return
  if (currentValue.value.length >= 16) return

  currentValue.value += '.'
}

function pressBackspace() {
  if (currentValue.value.includes('e')) {
    clearAll()
    return
  }

  const next = currentValue.value.slice(0, -1)

  if (justEvaluated.value) {
    clearAll()
  }

  waitingForOperand.value = false

  if (next === '' || next === '-') {
    currentValue.value = '0'
  } else {
    currentValue.value = next
  }
}

function clearAll() {
  currentValue.value = '0'
  expression.value = ''
  entryToken.value = null
  prevValue.value = null
  operator.value = null
  waitingForOperand.value = false
  lastOperator.value = null
  lastOperand.value = null
  justEvaluated.value = false
  isError.value = false
}

function startNewEntry(value) {
  clearAll()
  currentValue.value = value
}

function enterError(failedExpression, message = ERROR_MESSAGE) {
  clearAll()
  expression.value = failedExpression
  currentValue.value = message
  isError.value = true
}

function clearEntry() {
  currentValue.value = '0'
}

function clearHistory() {
  history.value = []
}

function recallHistory(item) {
  clearAll()
  expression.value = item.expression
  currentValue.value = item.result
  prevValue.value = item.result
  waitingForOperand.value = true
  isHistoryOpen.value = false
}

function toggleSign() {
  if (currentValue.value === '0') return

  waitingForOperand.value = false

  if (currentValue.value.startsWith('-')) {
    currentValue.value = currentValue.value.slice(1)
  } else {
    currentValue.value = '-' + currentValue.value
  }
}

function pressPercent() {
  if (justEvaluated.value) {
    clearAll()
  }

  let result

  if (prevValue.value !== null && operator.value !== null) {
    const left = Number(prevValue.value)
    const right = Number(currentValue.value)

    if (operator.value === '+' || operator.value === '−') {
      result = formatNumber((left * right) / 100)
    } else {
      result = formatNumber(right / 100)
    }

    expression.value = `${prevValue.value} ${operator.value} ${result}`
  } else {
    result = '0'
    expression.value = '0'
  }

  currentValue.value = result
  waitingForOperand.value = false
}

function pressUnary(label) {
  const x = Number(currentValue.value)
  const token = entryToken.value ?? currentValue.value
  let nextToken
  let result

  if (label === '1/x') {
    nextToken = `1/(${token})`
    if (x === 0) {
      enterError(nextToken)
      return
    }
    result = formatNumber(1 / x)
  } else if (label === 'x²') {
    nextToken = `sqr(${token})`
    result = formatNumber(x * x)
  } else if (label === '²√x') {
    nextToken = `√(${token})`
    if (x < 0) {
      enterError(nextToken, '无效输入')
      return
    }
    result = formatNumber(Math.sqrt(x))
  } else {
    return
  }

  if (justEvaluated.value) {
    clearAll()
  }

  waitingForOperand.value = false
  currentValue.value = result
  entryToken.value = nextToken
  expression.value =
    prevValue.value !== null && operator.value !== null
      ? `${prevValue.value} ${operator.value} ${nextToken}`
      : nextToken
}

function pressOperator(nextOperator) {
  if (justEvaluated.value) {
    justEvaluated.value = false
    lastOperator.value = null
    lastOperand.value = null
    prevValue.value = currentValue.value
    operator.value = nextOperator
    waitingForOperand.value = true
    expression.value = `${prevValue.value} ${nextOperator}`
    return
  }

  if (waitingForOperand.value) {
    operator.value = nextOperator
    expression.value = `${prevValue.value} ${nextOperator}`
    return
  }

  if (prevValue.value !== null && operator.value !== null) {
    const left = prevValue.value
    const op = operator.value
    const right = currentValue.value

    if (isDivideByZero(op, right)) {
      enterError(`${left} ${op} ${right} =`)
      return
    }

    currentValue.value = compute(left, op, right)
  }

  prevValue.value = currentValue.value
  operator.value = nextOperator
  waitingForOperand.value = true
  expression.value = `${prevValue.value} ${nextOperator}`
}

function pressEquals() {
  if (justEvaluated.value) {
    const left = currentValue.value
    const op = lastOperator.value
    const right = lastOperand.value

    if (isDivideByZero(op, right)) {
      enterError(`${left} ${op} ${right} =`)
      return
    }

    currentValue.value = compute(left, op, right)
    expression.value = `${left} ${op} ${right} =`
    history.value.push({ expression: expression.value, result: currentValue.value })
    return
  }

  if (prevValue.value === null || operator.value === null) return

  const left = prevValue.value
  const op = operator.value
  const right = currentValue.value

  if (isDivideByZero(op, right)) {
    enterError(`${left} ${op} ${right} =`)
    return
  }

  lastOperator.value = op
  lastOperand.value = right

  currentValue.value = compute(left, op, right)
  expression.value = `${left} ${op} ${entryToken.value ?? right} =`
  history.value.push({ expression: expression.value, result: currentValue.value })
  prevValue.value = null
  operator.value = null
  waitingForOperand.value = true
  justEvaluated.value = true
  entryToken.value = null
}

const keyActions = {
  '.': pressDot,
  '⌫': pressBackspace,
  'C': clearAll,
  'CE': clearEntry,
  '±': toggleSign,
  '%': pressPercent,
  '1/x': () => pressUnary('1/x'),
  'x²': () => pressUnary('x²'),
  '²√x': () => pressUnary('²√x'),
  '=': pressEquals,
}

function handleKey(label) {
  if (isError.value) {
    if (isDigit(label)) {
      startNewEntry(label)
    } else if (label === 'C') {
      clearAll()
    }
    return
  }

  if (isUnary(label)) {
    pressUnary(label)
    return
  }

  if (label !== '=') {
    entryToken.value = null
  }

  if (isDigit(label)) {
    pressDigit(label)
  } else if (isOperator(label)) {
    pressOperator(label)
  } else {
    keyActions[label]()
  }
}

function handleKeydown(event) {
  if (event.ctrlKey || event.metaKey || event.altKey) return

  const label = keyboardMap[event.key]

  if (!label) return

  if (event.key === '/' || event.key === 'Enter') {
    event.preventDefault()
  }

  handleKey(label)
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <section class="calculator">
    <header class="title-bar">
      <div class="title-bar-left">
        <span class="icon app-icon">&#xE8EF;</span>
        <span>计算器</span>
      </div>

      <div class="caption-buttons">
        <span class="icon">&#xE921;</span>
        <span class="icon">&#xE922;</span>
        <span class="icon">&#xE8BB;</span>
      </div>
    </header>

    <header class="top-bar">
      <div class="top-bar-left">
        <span class="icon menu-icon" title="打开导航">&#xE700;</span>
        <span class="mode-label">{{ modeLabel }}</span>
        <span class="icon pin-icon" title="保持在顶部 (Alt+Up)">&#xEE49;</span>
      </div>

      <div class="top-bar-right">
        <span class="icon history-icon" title="历史记录 (Ctrl+H)" @click="isHistoryOpen = !isHistoryOpen">&#xE81C;</span>
      </div>
    </header>

    <div class="display">
      <div class="expression">{{ expression }}</div>
      <div class="current" :class="currentSizeClass">{{ currentValue }}</div>
    </div>

    <div class="keys">
      <template v-for="label in keys" :key="label">
        <button
          type="button"
          :data-key="label"
          :class="{
            'key-digit': isDigit(label) || label === '.' || label === '±',
            'key-equals': label === '=',
          }"
          @click="handleKey(label)"
        >
          {{ label }}
        </button>
      </template>
    </div>

    <template v-if="isHistoryOpen">
      <div class="history-overlay" @click="isHistoryOpen = false"></div>
      <div class="history-panel">
        <p v-if="history.length === 0" class="history-empty">尚无历史记录。</p>
        <div v-else class="history-list">
          <button
            v-for="(item, index) in history.slice().reverse()"
            :key="index"
            type="button"
            class="history-item"
            @click="recallHistory(item)"
          >
            <span class="history-expression">{{ item.expression }}</span>
            <span class="history-result">{{ item.result }}</span>
          </button>
        </div>
        <div class="history-footer">
          <button
            v-if="history.length > 0"
            type="button"
            class="icon history-clear"
            title="清除所有历史记录"
            @click="clearHistory"
          >&#xE74D;</button>
        </div>
      </div>
    </template>
  </section>
</template>

<style scoped>
.calculator {
  position: relative;
  width: 340px;
  background-color: #f3f3f3;
  border-radius: 8px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.18);
  overflow: hidden;
}

.icon {
  font-family: "Segoe Fluent Icons", "Segoe MDL2 Assets";
  font-style: normal;
  font-weight: 400;
  line-height: 1;
}

.title-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 32px;
  padding-left: 16px;
  color: #1a1a1a;
  font-size: 12px;
}

.title-bar-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.app-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  font-size: 16px;
}

.caption-buttons {
  display: flex;
  align-items: center;
}

.caption-buttons .icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 46px;
  height: 32px;
  margin: 0;
  padding: 0;
  border-radius: 0;
  font-size: 10px;
  transition: background-color 0.1s;
}

.caption-buttons .icon:hover {
  background-color: #e6e6e6;
}

.caption-buttons .icon:last-child:hover {
  background-color: #c42b1c;
  color: #ffffff;
}

.top-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 48px;
  padding: 0;
  color: #1a1a1a;
}

.top-bar-left {
  display: flex;
  align-items: center;
  font-size: 20px;
  font-weight: 600;
}

.top-bar .icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  transition: background-color 0.1s;
}

.top-bar .icon:hover {
  background-color: #e9e9e9;
}

.top-bar .menu-icon {
  width: 40px;
  margin: 0 4px;
  font-size: 14px;
}

.mode-label {
  margin-top: -3px;
}

.pin-icon {
  margin-left: 10px;
}

.top-bar-right {
  display: flex;
  align-items: center;
}

.history-icon {
  margin-right: 8px;
}

.display {
  padding: 0 12px 8px;
  text-align: right;
}

.expression {
  min-height: 1.5em;
  font-size: 14px;
  line-height: 1.5;
  color: #5f5f5f;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.current {
  font-size: 46px;
  font-weight: 600;
  color: #1a1a1a;
  white-space: nowrap;
}

.current.current-s {
  font-size: 32px;
}

.current.current-xs {
  font-size: 24px;
}

.history-overlay {
  position: absolute;
  top: 32px;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 1;
  background-color: rgba(0, 0, 0, 0.3);
}

.history-panel {
  position: absolute;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 2;
  display: flex;
  flex-direction: column;
  /* 按键区高度：6 行 × 48px + 5 个间距 × 4px + 上下内边距 4px + 6px = 318px */
  height: 318px;
  background-color: #f3f3f3;
  border-radius: 8px 8px 0 0;
  overflow: hidden;
  animation: history-slide-in 0.2s ease-out;
}

@keyframes history-slide-in {
  from {
    transform: translateY(100%);
  }

  to {
    transform: translateY(0);
  }
}

.history-empty {
  flex: 1;
  margin: 0;
  padding: 8px 0 0 12px;
  color: #1a1a1a;
  font-size: 14px;
}

.history-list {
  flex: 1;
  min-height: 0;
  box-sizing: border-box;
  padding: 24px 10px 0 2px;
  overflow-y: auto;
}

.history-list::-webkit-scrollbar {
  width: 10px;
}

.history-list::-webkit-scrollbar-track {
  background-color: transparent;
}

.history-list::-webkit-scrollbar-thumb {
  border-left: 2px solid transparent;
  border-right: 6px solid transparent;
  border-radius: 999px;
  background-color: #818181;
  background-clip: content-box;
}

.history-item {
  display: block;
  box-sizing: border-box;
  width: 100%;
  margin: 0 0 20px 0;
  padding: 6px 25px 6px 12px;
  border: none;
  border-radius: 4px;
  background-color: transparent;
  color: #1a1a1a;
  font-family: inherit;
  text-align: right;
  cursor: pointer;
  appearance: none;
}

.history-item:hover {
  background-color: #eaeaea;
}

.history-item:active {
  background-color: #dbdbdb;
}

.history-expression {
  display: block;
  margin-bottom: 4px;
  color: #5f5f5f;
  font-size: 14px;
  line-height: 20px;
}

.history-result {
  display: block;
  color: #1a1a1a;
  font-size: 20px;
  line-height: 28px;
}

.history-footer {
  display: flex;
  flex-shrink: 0;
  justify-content: flex-end;
  align-items: flex-end;
  height: 40px;
}

.history-clear {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  margin: 0 8px 8px 0;
  padding: 0;
  border: none;
  border-radius: 4px;
  background-color: transparent;
  color: #1a1a1a;
  font-size: 16px;
  cursor: pointer;
  appearance: none;
}

.history-clear:hover {
  background-color: #e9e9e9;
}

.keys {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 48px;
  gap: 4px;
  padding: 4px 6px 6px;
}

.keys button {
  appearance: none;
  border: 1px solid #cccccc;
  border-radius: 4px;
  padding: 0;
  color: #1a1a1a;
  font-family: inherit;
  font-size: 14px;
  font-weight: 400;
  background-color: #f9f9f9;
  cursor: pointer;
  outline: none;
  transition: background-color 0.1s;
}

.keys button:hover {
  background-color: #f6f6f6;
}

.keys button:active {
  background-color: #f4f4f4;
}

.keys button:focus-visible {
  outline: 2px solid #1a1a1a;
  outline-offset: -2px;
}

.keys button.key-digit {
  background-color: #ffffff;
  font-size: 18px;
}

.keys button.key-digit:hover {
  background-color: #fcfcfc;
}

.keys button.key-digit:active {
  background-color: #f9f9f9;
}

.keys button.key-equals {
  background-color: #1f3d46;
  border-color: transparent;
  color: #ffffff;
}

.keys button.key-equals:hover {
  background-color: #274c58;
}

.keys button.key-equals:active {
  background-color: #2e5c6a;
}

.keys button.key-equals:focus-visible {
  outline-color: #ffffff;
}
</style>
