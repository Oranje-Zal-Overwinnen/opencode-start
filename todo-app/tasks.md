# Tasks: Todo component

Small, testable tasks to build the todo component from `AGENTS.md`
(add/delete + `localStorage`, Vue 3 + TypeScript + `<script setup>`).
Order: types -> state -> methods -> template. Each task ~30 min-4 h.

## Types

- [x] Create `src/components/TodoList.vue` with `<script setup lang="ts">`.
- [x] Define `Todo` type: `{ id: string; text: string }`. No `any`; no enums.
- [x] Use `import type` for type-only imports (`verbatimModuleSyntax`).
      Note: currently there are no type-only imports; `Todo` is local. Any
      future type-only import must use `import type`.

## State

- [x] `todos = ref<Todo[]>([])`.
- [x] `newText = ref('')` for the input.
- [x] `todoCount = computed(() => todos.value.length)` (derived state).
- [x] Choose a `localStorage` key constant, e.g. `todos`.

## Methods

- [x] `saveTodos()`: `localStorage.setItem(key, JSON.stringify(todos.value))`.
- [x] `loadTodos(): Todo[]`: read `localStorage`, `JSON.parse` in try/catch,
      validate `unknown`, fall back to `[]`.
- [x] `addTodo()`: trim `newText`, ignore empty, `todos.value.push(...)`
      (`todos = ref<Todo[]>`), clear input, persist. `id = crypto.randomUUID()`.
- [x] `deleteTodo(id: string)`: filter out by id, persist.
- [x] Load on `onMounted`; call `saveTodos()` after every mutation.

## Template

- [x] `<form @submit.prevent="addTodo">` with `v-model="newText"` + Add button.
- [x] `TodoItem` rendered with `v-for`, `:key="todo.id"`, `:todo="todo"`;
      delete button `type="button"` emits `delete` with `todo.id`;
      parent `@delete="deleteTodo"`.
- [x] Show `todoCount`; show an empty state when `todos` is empty.
- [x] Style todo items with scoped CSS (`<style scoped>`): padding, border, hover
      (`TodoItem.vue`).
- [x] Wire `App.vue` to render `<TodoList />` instead of `<HelloWorld />`.

## Verification

- [x] `npx vue-tsc -b` passes (strict; no unused).
- [x] `npm run build` passes (`vue-tsc -b && vite build`).
- [ ] Test: voeg 3 todos toe, check rendering + `localStorage`, delete one,
      reload -> persistence.
      Niet gedaan in deze sessie; alleen `npx vue-tsc -b` en `npm run build`
      zijn gedraaid.

## Implementation notes

- Component: `src/components/TodoList.vue`; `App.vue` renders `<TodoList />`.
- `Todo` is local `{ id: string; text: string }`; no separate type file, no
  `any`, no enums.
- `localStorage` key: `STORAGE_KEY = 'todos'`; stores JSON `Todo[]`.
- `loadTodos()` on `onMounted`; `JSON.parse` in `try/catch`; `unknown`
  validated with `isTodo`; non-array/invalid/missing data falls back to `[]`.
- `saveTodos()` called after every mutation; no `watch`; save format is
  `JSON.stringify(todos.value)`.
- `addTodo()` trims, ignores empty, uses `crypto.randomUUID()`, clears input,
  persists; `deleteTodo(id)` filters by id, persists.
- `todoCount` is `computed`; empty state when no todos; `v-for` keyed by
  `todo.id`; delete button `type="button"`; no direct DOM manipulation.
- No props/emits for this standalone component; no `defineProps` needed.
  Future child props should use `defineProps<{ ... }>()`; no direct prop
  mutation.
- No type-only imports currently; use `import type` for type-only imports.
- No tests added; no test/lint scripts.
