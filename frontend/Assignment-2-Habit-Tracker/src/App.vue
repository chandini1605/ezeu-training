
<script setup>
import { ref, computed } from 'vue'


const habits = ref([
  { id: 1, name: 'Reading', done: false },
  { id: 2, name: 'Exercise', done: false },
  { id: 3, name: 'Coding', done: false },
  { id: 4, name: 'Walking', done: false },
  { id: 5, name: 'Drinking Water', done: false }
])

// const habits = ref([])
function toggleHabit(habit) {
  habit.done = !habit.done
}

const completedCount = computed(() => {
  return habits.value.filter(habit => habit.done).length
})

function resetAll() {
  habits.value.forEach(habit => {
    habit.done = false
  })
}
</script>

<template>
  <h1>Habit Tracker</h1>

  <p v-if="habits.length === 0">
    No habits available. Add some habits to get started!
  </p>

  <ul v-else>
    <li
      v-for="habit in habits"
      :key="habit.id"
      :class="{ completed: habit.done }"
    >
      {{ habit.name }}

      <button @click="toggleHabit(habit)">
        <span v-if="!habit.done">Mark done</span>
        <span v-else>Undo</span>
      </button>
    </li>
  </ul>

  <p v-if="habits.length > 0">
    {{ completedCount }} of {{ habits.length }} completed
  </p>

  <button v-if="habits.length > 0" @click="resetAll">
    Reset all
  </button>
</template>

<style>
.completed {
  color: grey;
  text-decoration: line-through;
}

li {
  margin-bottom: 12px;
}

button {
  margin-left: 10px;
  cursor: pointer;
}
</style>
