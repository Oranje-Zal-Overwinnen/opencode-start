<script setup lang="ts">
type Todo = {
  id: string
  text: string
}

const props = defineProps<{ todo: Todo }>()
const emit = defineEmits<{ delete: [id: string] }>()

function deleteTodo(): void {
  emit('delete', props.todo.id)
}
</script>

<template>
  <li class="todo-item">
    <span class="todo-text">{{ todo.text }}</span>
    <button type="button" @click="deleteTodo">Verwijderen</button>
  </li>
</template>

<style scoped>
.todo-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 0.375rem;
  margin-bottom: 0.5rem;
}

.todo-item:hover {
  background: #f5f5f5;
}

.todo-text {
  overflow-wrap: anywhere;
}
</style>
