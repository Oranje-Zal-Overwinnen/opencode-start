# Tasks: Todo component

Small, testable tasks to build the todo component from `AGENTS.md`
(add/delete + `localStorage`, Vue 3 + TypeScript + `<script setup>`).
Order: types -> state -> methods -> template. Each task ~30 min-4 h.

## Types

- [ ] Create `src/components/TodoList.vue` with `<script setup lang="ts">`.
- [ ] Define `Todo` type: `{ id: string; text: string }`. No `any`; no enums.
- [ ] Use `import type` for type-only imports (`verbatimModuleSyntax`).

## State

- [ ] `todos = ref<Todo[]>([])`.
- [ ] `newText = ref('')` for the input.
- [ ] `todoCount = computed(() => todos.value.length)` (derived state).
- [ ] Choose a `localStorage` key constant, e.g. `todos`.

## Methods

- [ ] `saveTodos()`: `localStorage.setItem(key, JSON.stringify(todos.value))`.
- [ ] `loadTodos(): Todo[]`: read `localStorage`, `JSON.parse` in try/catch,
      validate `unknown`, fall back to `[]`.
- [ ] `addTodo()`: trim `newText`, ignore empty, `todos.value.push(...)`
      (`todos = ref<Todo[]>`), clear input, persist. `id = crypto.randomUUID()`.
- [ ] `removeTodo(id: string)`: filter out by id, persist.
- [ ] Load on `onMounted`; call `saveTodos()` after every mutation.

## Template

- [ ] `<form @submit.prevent="addTodo">` with `v-model="newText"` + Add button.
- [ ] `v-for="todo in todos" :key="todo.id"`; Delete button calls
      `removeTodo(todo.id)`.
- [ ] Show `todoCount`; show an empty state when `todos` is empty.
- [ ] Style todo items with scoped CSS (`<style scoped>`): padding, border, hover.
- [ ] Wire `App.vue` to render `<TodoList />` instead of `<HelloWorld />`.

## Verification

- [ ] `npx vue-tsc -b` passes (strict; no unused).
- [ ] `npm run build` passes (`vue-tsc -b && vite build`).
- [ ] Test: voeg 3 todos toe, check rendering + `localStorage`, delete one,
      reload -> persistence.
