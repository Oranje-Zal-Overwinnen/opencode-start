<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'

type Todo = {
  id: string
  text: string
}

const STORAGE_KEY = 'todos'

const todos = ref<Todo[]>([])
const newText = ref('')
const todoCount = computed(() => todos.value.length)

function isTodo(value: unknown): value is Todo {
  if (typeof value !== 'object' || value === null) {
    return false
  }

  const record = value as Record<string, unknown>

  return typeof record.id === 'string' && typeof record.text === 'string'
}

function loadTodos(): Todo[] {
  const raw = localStorage.getItem(STORAGE_KEY)

  if (raw === null) {
    return []
  }

  try {
    const parsed: unknown = JSON.parse(raw)

    if (!Array.isArray(parsed)) {
      return []
    }

    return parsed.filter(isTodo)
  } catch {
    return []
  }
}

function saveTodos(): void {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(todos.value))
}

function addTodo(): void {
  const text = newText.value.trim()

  if (text.length === 0) {
    return
  }

  todos.value.push({
    id: crypto.randomUUID(),
    text,
  })
  newText.value = ''
  saveTodos()
}

function removeTodo(id: string): void {
  todos.value = todos.value.filter((todo) => todo.id !== id)
  saveTodos()
}

onMounted(() => {
  todos.value = loadTodos()
})
</script>

<template>
  <section class="todo-list">
    <h1>Todos</h1>

    <form class="todo-form" @submit.prevent="addTodo">
      <input
        v-model="newText"
        type="text"
        placeholder="Nieuwe todo"
        aria-label="Nieuwe todo"
        autocomplete="off"
      />
      <button type="submit">Toevoegen</button>
    </form>

    <p class="todo-count">{{ todoCount }} todo(s)</p>

    <p v-if="todoCount === 0" class="empty-state">
      Nog geen todos.
    </p>

    <ul v-else class="todo-items">
      <li v-for="todo in todos" :key="todo.id" class="todo-item">
        <span class="todo-text">{{ todo.text }}</span>
        <button type="button" @click="removeTodo(todo.id)">Verwijderen</button>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.todo-list {
  max-width: 32rem;
  margin: 2rem auto;
  padding: 1rem;
}

.todo-form {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.todo-form input {
  flex: 1;
  padding: 0.5rem;
}

.todo-items {
  list-style: none;
  padding: 0;
  margin: 0;
}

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

.todo-count {
  color: #666;
}

.empty-state {
  padding: 1rem;
  border: 1px dashed #ddd;
  border-radius: 0.375rem;
  color: #666;
}
</style>
