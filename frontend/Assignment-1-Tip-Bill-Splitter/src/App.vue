
<script setup>
import { ref, computed } from 'vue'

const billAmount = ref(0)
const tipPercent = ref(10)
const numberOfPeople = ref(1)

const tipAmount = computed(() => {
  return (billAmount.value * tipPercent.value) / 100
})

const totalBill = computed(() => {
  return billAmount.value + tipAmount.value
})

const amountPerPerson = computed(() => {
  if (numberOfPeople.value <= 0) {
    return 0
  }

  return totalBill.value / numberOfPeople.value
})

function resetForm() {
  billAmount.value = 0
  tipPercent.value = 10
  numberOfPeople.value = 1
}
</script>

<template>
  <h1>Tip & Bill Splitter</h1>

  <label>Bill Amount</label>
  <input v-model.number="billAmount" type="number">

  <label>Number of People</label>
  <input v-model.number="numberOfPeople" type="number" min="1">

  <button
    type="button"
    @click="tipPercent = 5"
    :class="{ selected: tipPercent === 5 }"
  >
    5% tip
  </button>

  <button
    type="button"
    @click="tipPercent = 10"
    :class="{ selected: tipPercent === 10 }"
  >
    10% tip
  </button>

  <button
    type="button"
    @click="tipPercent = 15"
    :class="{ selected: tipPercent === 15 }"
  >
    15% tip
  </button>

  <button
    type="button"
    @click="tipPercent = 20"
    :class="{ selected: tipPercent === 20 }"
  >
    20% tip
  </button>

  <h4>Tip Amount: ₹{{ tipAmount }}</h4>
  <h4>Total Bill: ₹{{ totalBill }}</h4>

  <div v-if="numberOfPeople > 0">
    <h2>Amount Per Person: ₹{{ amountPerPerson }}</h2>
  </div>

  <div v-else>
    <p>Please enter at least 1 person.</p>
  </div>

  <button type="button" @click="resetForm">
    Reset
  </button>
</template>

<style>
.selected {
  font-weight: bold;
  background-color: lightblue;
  color: black;
  font-style: italic;
}
</style>
