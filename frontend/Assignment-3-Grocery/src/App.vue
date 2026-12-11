<script setup>
import { ref, computed, nextTick } from 'vue'

const array = ref([])
const name = ref('')
const quantity = ref(1)
const errorMessage = ref('')
const searchText = ref('')
const nextId = ref(1)

const nameInput = ref(null)

function clearError() {
  errorMessage.value = ''
}

async function addItem() {
  const trimmedName = name.value.trim()

  // Validate item name
  if (!trimmedName) {
    errorMessage.value = 'Please enter an item name!'
    return
  }

  // Validate quantity
  if (
    quantity.value === '' ||
    !Number.isFinite(quantity.value) ||
    quantity.value <= 0
  ) {
    errorMessage.value = 'Quantity must be greater than zero!'
    return
  }

  // Prevent duplicate items
  const duplicate = array.value.some(
    item => item.name.toLowerCase() === trimmedName.toLowerCase()
  )

  if (duplicate) {
    errorMessage.value = 'This item already exists!'
    return
  }

  // Add exactly one item
  array.value.push({
    id: nextId.value++,
    name: trimmedName,
    quantity: quantity.value,
    bought: false
  })

  // Reset inputs
  name.value = ''
  quantity.value = 1
  errorMessage.value = ''

  // Day 20: Focus the name input after adding
  await nextTick()
  nameInput.value?.focus()
}

function deleteItem(id) {
  array.value = array.value.filter(item => item.id !== id)
}

function toggleBought(item) {
  item.bought = !item.bought
}

const remainingItems = computed(() => {
  return array.value.filter(item => !item.bought).length
})

const filteredItems = computed(() => {
  return array.value.filter(item =>
    item.name.toLowerCase().includes(
      searchText.value.trim().toLowerCase()
    )
  )
})
</script>

<template>
  <h1>Grocery List</h1>

  <!-- Day 18: Single form submission handler -->
  <form @submit.prevent="addItem">
    <input
      ref="nameInput"
      v-model="name"
      type="text"
      placeholder="Enter Item Name"
      @input="clearError"
    />

    <input
      v-model.number="quantity"
      type="number"
      min="1"
      placeholder="Enter quantity"
      @input="clearError"
    />

    <button type="submit">
      Add Item
    </button>
  </form>

  <p v-if="errorMessage" class="error">
    {{ errorMessage }}
  </p>

  <input
    v-model="searchText"
    type="text"
    placeholder="Search grocery items"
  />

  <p v-if="array.length === 0">
    Your grocery list is empty. Add your first item.
  </p>

  <p v-else-if="filteredItems.length === 0">
    No items match your search.
  </p>

  <ul v-else>
    <li
      v-for="item in filteredItems"
      :key="item.id"
      :class="{ bought: item.bought }"
    >
      <span @click="toggleBought(item)">
        {{ item.name }} — Quantity: {{ item.quantity }}
      </span>

      <button
        type="button"
        @click="deleteItem(item.id)"
      >
        ✕
      </button>
    </li>
  </ul>

  <p>
    {{ array.length }} items.
    {{ remainingItems }} still to buy.
  </p>
</template>

<style scoped>
.error {
  color: red;
}

.bought {
  text-decoration: line-through;
}

li {
  margin-bottom: 10px;
}

button {
  margin-left: 10px;
  cursor: pointer;
}
</style>