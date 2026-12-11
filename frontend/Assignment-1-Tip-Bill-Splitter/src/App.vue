<script setup>
import { ref, computed } from 'vue'

const billAmount = ref(0)
const tipPercent = ref(10)
const numberOfPeople = ref(1)

const errorMessage = computed(() => {
  if (!Number.isFinite(billAmount.value) || billAmount.value < 0) {
    return 'Bill amount cannot be negative.'
  }

  if (
    !Number.isInteger(numberOfPeople.value) ||
    numberOfPeople.value <= 0
  ) {
    return 'Number of people must be a positive whole number.'
  }

  return ''
})

const tipamount = computed(() => {
  if (errorMessage.value) return 0

  return (billAmount.value * tipPercent.value) / 100
})

const totalbill = computed(() => {
  if (errorMessage.value) return 0

  return billAmount.value + tipamount.value
})

const amountPerPerson = computed(() => {
  if (errorMessage.value) return 0

  return totalbill.value / numberOfPeople.value
})

function reset() {
  billAmount.value = 0
  tipPercent.value = 10
  numberOfPeople.value = 1
}
</script>

<template>
  <h1>Tip Splitter</h1>

  <div>
    <label>Bill Amount:</label>
    <input
      v-model.number="billAmount"
      type="number"
      min="0"
      placeholder="Enter bill amount"
    />
  </div>

  <div>
    <label>Tip Percentage:</label>
    <input
      v-model.number="tipPercent"
      type="number"
      min="0"
    />
  </div>

  <div>
    <label>Number of People:</label>
    <input
      v-model.number="numberOfPeople"
      type="number"
      min="1"
      step="1"
    />
  </div>

  <p v-if="errorMessage" class="error">
    {{ errorMessage }}
  </p>

  <div v-else>
    <p>Tip Amount: ₹{{ tipamount.toFixed(2) }}</p>
    <p>Total Bill: ₹{{ totalbill.toFixed(2) }}</p>
    <p>Amount Per Person: ₹{{ amountPerPerson.toFixed(2) }}</p>
  </div>

  <button @click="reset">Reset</button>
</template>

<style scoped>
.error {
  color: red;
  font-weight: bold;
}

input {
  display: block;
  margin: 8px 0 15px;
  padding: 8px;
}

button {
  cursor: pointer;
}
</style>