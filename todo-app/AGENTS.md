# AGENTS.md

## Goal

- Build a todo component (Vue 3 SFC) with add/delete, persisted in `localStorage`.

## Tech stack

- Vue 3 `^3.5`, TypeScript `~6.0`, Vite `^8`, `@vitejs/plugin-vue`, `vue-tsc`.

## Architectuur

- Single-file component, Composition API `<script setup lang="ts">`.
  Scoped CSS (`<style scoped>`).
  Entry `index.html` -> `src/main.ts` mounts `src/App.vue` on `#app`.
- Todos in `ref`/`reactive`; load from `localStorage` on mount, save on change.
  `TodoList.vue` uses `ref<Todo[]>` and saves explicitly after every mutation;
  no `watch`.
- Props down / emits up; no direct DOM manipulation.
- Build `npm run build` = `vue-tsc -b && vite build` -> `dist/`;
  typecheck `npx vue-tsc -b`; `npm run dev`. No test/lint scripts.

## Key Rules

- Vue 3 best practices: `<script setup>`, Composition API, no Options API, no `this`.
- Gebruik `computed()` voor afgeleide state.
- Gebruik `defineProps<{ ... }>` voor type-safe props wanneer een component
  props heeft; componenten zonder props hoeven geen `defineProps`.
  Geen directe prop-mutatie.
- TypeScript strict mode: `strict`, `noUnusedLocals`, `noUnusedParameters`,
  `noFallthroughCasesInSwitch`, `erasableSyntaxOnly`, `verbatimModuleSyntax`
  (`import type`), no `any`.
- Verify with `npx vue-tsc -b`, then `npm run build`.
- No `any`; no `enum`; `erasableSyntaxOnly`; type-only imports use `import type`.

## Todo implementation conventions

- Todo component: `src/components/TodoList.vue`; `App.vue` renders
  `<TodoList />`. No separate type file.
- `Todo` type: `{ id: string; text: string }`.
- `localStorage` key: `STORAGE_KEY = 'todos'`; store JSON `Todo[]`.
- `loadTodos()` on `onMounted`; `saveTodos()` after every mutation; no `watch`.
- `saveTodos()`: `localStorage.setItem(STORAGE_KEY, JSON.stringify(todos.value))`.
- `loadTodos()`: read `localStorage`, `JSON.parse` in `try/catch`, validate
  `unknown` with a type guard, non-array/invalid/missing data -> `[]`.
- `addTodo()`: trim, ignore empty, `crypto.randomUUID()`, clear input, persist.
- `deleteTodo(id: string)`: filter by `id`, persist.
- `todoCount`: `computed(() => todos.value.length)`; empty state when no todos.
- `<form @submit.prevent="addTodo">`, `v-model`, add button, `v-for` keyed by
  `todo.id`, delete button `type="button"`; no direct DOM manipulation.
- No props/emits for standalone `TodoList`; props down / emits up for children.

## Git

- Proper atomic conventional commits; do not commit unrelated files.
- Use double `-m`: `git commit -m "<subject>" -m "<body>"`.
- `git diff --cached --check` before commit; clean `git status --short` after.
