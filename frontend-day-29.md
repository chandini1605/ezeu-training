# Day 29 – Explain One Computed Value

## Application
Grocery List (Assignment 3)

## Computed Property
`remainingItems`

```javascript
const remainingItems = computed(() => {
  return array.value.filter(item => !item.bought).length
})
```

## Explanation

- **Input:** Grocery items and their purchased status.
- **Calculation:** Filters items that have not been purchased and counts them.
- **Output:** Total number of remaining grocery items.

## Why Use a Computed Property?

Vue automatically updates the remaining item count whenever grocery items are added, deleted, or their purchased status changes.

Storing the count separately could cause inconsistent results if we forget to update it after an operation.

## Learning Outcome

Understood how computed properties maintain consistent derived values without manually updating additional state.

## Result

Verified the computed property through manual testing. No application code changes were required.