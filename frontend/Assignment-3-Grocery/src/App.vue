
<script setup>
import { ref, computed } from 'vue'

const array = ref([])
const name = ref('')
const quantity = ref(1)
const errorMessage = ref('')
const nextId = ref(1)

function addItem() {
  const trimmedName = name.value.trim()

  if (!trimmedName) {
    errorMessage.value = 'Please enter an item name!'
    return
  }

  // Check for duplicate names (case-insensitive)
  const duplicate = array.value.some(
    item => item.name.toLowerCase() === trimmedName.toLowerCase()
  )

  if (duplicate) {
    errorMessage.value = 'This item is already in your grocery list!'
    return
  }

  array.value.push({
    id: nextId.value++,
    name: trimmedName,
    quantity: quantity.value,
    bought: false
  })

  name.value = ''
  quantity.value = 1
  errorMessage.value = ''
}

function deleteItem(id) {
  array.value = array.value.filter(item => item.id !== id)
}

function toggleBought(item) {
  item.bought = !item.bought
}

// Calculate the number of items still to buy
const remainingItems = computed(() => {
  return array.value.filter(item => !item.bought).length
})
</script>

<template>
  <h1>Grocery List</h1>

  <form @submit.prevent="addItem">
    <input
      v-model="name"
      type="text"
      placeholder="Enter Item Name"
    />

    <input
      v-model.number="quantity"
      type="number"
      min="1"
      placeholder="Enter quantity"
    />

    <button type="submit">Add Item</button>
  </form>

  <p v-if="errorMessage" class="error">
    {{ errorMessage }}
  </p>

  <p v-if="array.length === 0">
    Your grocery list is empty. Add your first item.
  </p>

  <ul v-else>
    <li
      v-for="item in array"
      :key="item.id"
      :class="{ b: item.bought }"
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

.b {
  text-decoration: line-through;
}
</style>
