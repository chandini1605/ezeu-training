
<script setup>
import { ref, computed } from 'vue'

const Password = ref('')
const showPassword = ref(false)

function hasMinLength() {
  return Password.value.length >= 8
}

function hasNumber() {
  return /\d/.test(Password.value)
}

function hasUppercase() {
  return /[A-Z]/.test(Password.value)
}

function hasSymbol() {
  return /[^a-zA-Z0-9]/.test(Password.value)
}

const strengthScore = computed(() => {
  return [
    hasMinLength(),
    hasNumber(),
    hasUppercase(),
    hasSymbol()
  ].filter(Boolean).length
})

const strengthLabel = computed(() => {
  if (Password.value.length === 0) return 'Not entered'
  if (strengthScore.value <= 1) return 'Weak'
  if (strengthScore.value <= 3) return 'Okay'
  return 'Strong'
})

const barColor = computed(() => {
  if (Password.value.length === 0) return 'transparent'
  if (strengthScore.value <= 1) return 'red'
  if (strengthScore.value <= 3) return 'orange'
  return 'green'
})
</script>

<template>
  <h1>Password Strength Meter</h1>

  <label for="password-input">Password</label>

  <input
    id="password-input"
    v-model="Password"
    :type="showPassword ? 'text' : 'password'"
    placeholder="Enter password"
  />

  <button
    type="button"
    @click="showPassword = !showPassword"
    :aria-pressed="showPassword"
  >
    {{ showPassword ? 'Hide Password' : 'Show Password' }}
  </button>

  <p>
    {{ hasMinLength() ? '✅' : '❌' }}
    At least 8 characters
  </p>

  <p>
    {{ hasNumber() ? '✅' : '❌' }}
    At least 1 Number
  </p>

  <p>
    {{ hasUppercase() ? '✅' : '❌' }}
    At least 1 uppercase character
  </p>

  <p>
    {{ hasSymbol() ? '✅' : '❌' }}
    At least 1 symbol
  </p>

  <p>Password Strength: {{ strengthScore }}</p>

  <p>Strength: {{ strengthLabel }}</p>

  <div class="strength-bar">
    <div
      class="strength-fill"
      :style="{
        width: (strengthScore / 4 * 100) + '%',
        backgroundColor: barColor
      }"
    ></div>
  </div>
</template>

<style scoped>
label {
  display: block;
  margin-bottom: 8px;
}

input {
  padding: 8px;
}

button {
  margin-left: 8px;
  cursor: pointer;
}

.strength-bar {
  width: 300px;
  height: 12px;
  background-color: lightgray;
}

.strength-fill {
  height: 100%;
}
</style>
