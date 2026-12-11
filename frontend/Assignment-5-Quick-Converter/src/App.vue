
<script setup>
import { ref, computed } from 'vue'

const rates = {
  USD: 1,
  EUR: 0.92,
  INR: 83.2,
  GBP: 0.79
}

const amount = ref(0)
const fromcurrency = ref('USD')
const tocurrency = ref('INR')

function convert() {
  if (
    !Number.isFinite(amount.value) ||
    amount.value < 0
  ) {
    return '0.00'
  }

  // Same currency: return the original amount
  if (fromcurrency.value === tocurrency.value) {
    return amount.value.toFixed(2)
  }

  const usd = amount.value / rates[fromcurrency.value]
  const result = usd * rates[tocurrency.value]

  return result.toFixed(2)
}

function swapCurrencies() {
  const temp = fromcurrency.value
  fromcurrency.value = tocurrency.value
  tocurrency.value = temp
}

const showUnits = ref(false)
const unitAmount = ref(1)
const unitType = ref('km')
const unitDirection = ref('forward')

function convertUnits() {
  let result

  if (unitType.value === 'km') {
    result = unitDirection.value === 'forward'
      ? unitAmount.value * 0.621371
      : unitAmount.value / 0.621371
  } else if (unitType.value === 'kg') {
    result = unitDirection.value === 'forward'
      ? unitAmount.value * 2.20462
      : unitAmount.value / 2.20462
  } else if (unitType.value === 'c') {
    result = unitDirection.value === 'forward'
      ? (unitAmount.value * 9 / 5) + 32
      : (unitAmount.value - 32) * 5 / 9
  }

  return result.toFixed(2)
}
</script>

<template>
  <h1>Quick Converter</h1>

  <button @click="showUnits = !showUnits">
    Switch to Units
  </button>

  <div v-if="!showUnits">
    <label>Amount</label>

    <input
      v-model.number="amount"
      type="number"
      min="0"
    />

    <label>From Currency</label>

    <select v-model="fromcurrency">
      <option
        v-for="currency in Object.keys(rates)"
        :key="currency"
        :value="currency"
      >
        {{ currency }}
      </option>
    </select>

    <label>To Currency</label>

    <select v-model="tocurrency">
      <option
        v-for="currency in Object.keys(rates)"
        :key="currency"
        :value="currency"
      >
        {{ currency }}
      </option>
    </select>

    <p>Converted Amount: {{ convert() }}</p>

    <button @click="swapCurrencies">
      Swap
    </button>
  </div>

  <div v-if="showUnits">
    <h2>Units Converter</h2>

    <label>Enter Value:</label>

    <input
      v-model.number="unitAmount"
      min="0"
      type="number"
    />

    <label>Unit Type:</label>

    <select v-model="unitType">
      <option value="km">Kilometers / Miles</option>
      <option value="kg">Kilograms / Pounds</option>
      <option value="c">Celsius / Fahrenheit</option>
    </select>

    <label>Direction:</label>

    <select v-model="unitDirection">
      <option value="forward">First to Second</option>
      <option value="reverse">Second to First</option>
    </select>

    <p>Converted Value: {{ convertUnits() }}</p>
  </div>
</template>

<style scoped>
input,
select {
  display: block;
  margin: 8px 0 15px;
  padding: 8px;
}

button {
  cursor: pointer;
  margin: 8px 0;
}
</style>
