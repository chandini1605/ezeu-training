
<script setup>
import { ref } from 'vue'

const travellers = ref([])
const travellerName = ref('')
const expenses = ref([])
const description = ref('')
const amount = ref(0)
const selectedPayer = ref('')
const filterBy = ref('All')
const errorMessage = ref('')

function addTraveller() {
  const name = travellerName.value.trim()

  if (name === '') {
    errorMessage.value = 'Please enter a traveller name.'
    return
  }

  if (
    travellers.value.some(
      traveller => traveller.toLowerCase() === name.toLowerCase()
    )
  ) {
    errorMessage.value = 'Traveller name already exists.'
    return
  }

  travellers.value.push(name)
  travellerName.value = ''
  errorMessage.value = ''
}

function deleteTraveller(index) {
  const name = travellers.value[index]

  const hasPaidExpenses = expenses.value.some(
    expense => expense.paidBy === name && expense.paid
  )

  if (hasPaidExpenses) {
    errorMessage.value = 'Cannot delete a traveller with paid expenses.'
    return
  }

  expenses.value = expenses.value.filter(
    expense => expense.paidBy !== name
  )

  travellers.value.splice(index, 1)

  if (selectedPayer.value === name) selectedPayer.value = ''
  if (filterBy.value === name) filterBy.value = 'All'

  errorMessage.value = ''
}

function addExpense() {
  if (
    description.value.trim() === '' ||
    amount.value <= 0 ||
    !selectedPayer.value ||
    !travellers.value.includes(selectedPayer.value)
  ) return

  expenses.value.push({
    id: Date.now(),
    description: description.value.trim(),
    amount: Number(amount.value),
    paidBy: selectedPayer.value,
    paid: false
  })

  description.value = ''
  amount.value = 0
  selectedPayer.value = ''
  errorMessage.value = ''
}

function togglePaid(id) {
  const expense = expenses.value.find(item => item.id === id)

  if (expense) {
    expense.paid = !expense.paid
    errorMessage.value = ''
  }
}

function deleteExpense(id) {
  const expense = expenses.value.find(item => item.id === id)

  if (!expense) return

  if (expense.paid) {
    errorMessage.value =
      'This expense is marked as paid and cannot be deleted.'
    return
  }

  expenses.value = expenses.value.filter(item => item.id !== id)
  errorMessage.value = ''
}

function totalSpent() {
  return expenses.value.reduce(
    (total, expense) => total + expense.amount,
    0
  )
}

function fairShare() {
  return travellers.value.length === 0
    ? 0
    : totalSpent() / travellers.value.length
}

function paidByTotal(name) {
  return expenses.value
    .filter(expense => expense.paidBy === name)
    .reduce((total, expense) => total + expense.amount, 0)
}

function paidBy(name) {
  return expenses.value.filter(expense => expense.paidBy === name)
}

function balance(name) {
  return paidByTotal(name) - fairShare()
}

// Day 27: Readable balance status
function balanceStatus(name) {
  const value = Number(balance(name).toFixed(2))

  if (value > 0) {
    return 'Gets back'
  }

  if (value < 0) {
    return 'Owes'
  }

  return 'Settled'
}

function filteredExpenses() {
  return filterBy.value === 'All'
    ? expenses.value
    : paidBy(filterBy.value)
}
</script>

<template>
  <h1>Travellers Expense Splitter</h1>

  <h2>Travellers</h2>

  <form @submit.prevent="addTraveller">
    <input
      v-model="travellerName"
      placeholder="Traveller name"
    />

    <button type="submit">Add Traveller</button>
  </form>

  <p v-if="travellers.length < 2">
    Add at least 2 travellers to split expenses.
  </p>

  <ul>
    <li
      v-for="(traveller, index) in travellers"
      :key="traveller"
    >
      {{ traveller }}

      <button @click="deleteTraveller(index)">
        Delete
      </button>
    </li>
  </ul>

  <h2>Expenses</h2>

  <form @submit.prevent="addExpense">
    <input
      v-model="description"
      placeholder="Description"
    />

    <input
      v-model.number="amount"
      type="number"
      min="0.01"
      step="0.01"
      placeholder="Amount"
    />

    <select v-model="selectedPayer">
      <option value="" disabled>Paid by</option>

      <option
        v-for="traveller in travellers"
        :key="traveller"
        :value="traveller"
      >
        {{ traveller }}
      </option>
    </select>

    <button
      type="submit"
      :disabled="travellers.length === 0"
    >
      Add Expense
    </button>
  </form>

  <p>Total Spent: {{ totalSpent().toFixed(2) }}</p>

  <p>
    Fair Share per Traveller:
    {{ fairShare().toFixed(2) }}
  </p>

  <p v-if="errorMessage" style="color: red">
    {{ errorMessage }}
  </p>

  <label>Filter by payer:</label>

  <select v-model="filterBy">
    <option value="All">All</option>

    <option
      v-for="traveller in travellers"
      :key="traveller"
      :value="traveller"
    >
      {{ traveller }}
    </option>
  </select>

  <ul v-if="filteredExpenses().length > 0">
    <li
      v-for="expense in filteredExpenses()"
      :key="expense.id"
    >
      {{ expense.description }} —
      {{ expense.amount.toFixed(2) }} —
      Paid by {{ expense.paidBy }}

      <strong v-if="expense.paid" style="color: green">
        (Paid)
      </strong>

      <strong v-else style="color: orange">
        (Unpaid)
      </strong>

      <button @click="togglePaid(expense.id)">
        {{ expense.paid ? 'Mark Unpaid' : 'Mark Paid' }}
      </button>

      <button
        @click="deleteExpense(expense.id)"
        :disabled="expense.paid"
      >
        Delete
      </button>
    </li>
  </ul>

  <p v-else>No expenses yet.</p>

  <h2>Settle Up</h2>

  <!-- Day 23: Clear zero-expense state -->
  <p v-if="travellers.length >= 2 && expenses.length === 0">
    No expenses added yet. All travellers have a zero balance.
  </p>

  <p v-if="travellers.length < 2">
    Add at least 2 travellers to calculate balances.
  </p>

  <table v-else>
    <thead>
      <tr>
        <th>Name</th>
        <th>Paid</th>
        <th>Fair Share</th>
        <th>Balance</th>

        <!-- Day 27: Status column -->
        <th>Status</th>
      </tr>
    </thead>

    <tbody>
      <tr
        v-for="traveller in travellers"
        :key="traveller"
      >
        <td>{{ traveller }}</td>

        <td>
          {{ paidByTotal(traveller).toFixed(2) }}
        </td>

        <td>{{ fairShare().toFixed(2) }}</td>

        <td
          :style="{
            color: balanceStatus(traveller) === 'Gets back'
              ? 'green'
              : balanceStatus(traveller) === 'Owes'
                ? 'red'
                : 'black'
          }"
        >
          {{ balance(traveller).toFixed(2) }}
        </td>

        <!-- Day 27: Status independent of colour -->
        <td>
          {{ balanceStatus(traveller) }}
        </td>
      </tr>
    </tbody>

    <tfoot>
      <tr>
        <th>Total</th>

        <th>{{ totalSpent().toFixed(2) }}</th>

        <th>
          {{ (fairShare() * travellers.length).toFixed(2) }}
        </th>

        <th>
          {{
            travellers.reduce(
              (total, traveller) => total + balance(traveller),
              0
            ).toFixed(2)
          }}
        </th>

        <td></td>
      </tr>
    </tfoot>
  </table>
</template>

<style scoped>
button:disabled {
  cursor: not-allowed;
  opacity: 0.5;
}
</style>
