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
- Props down / emits up; no direct DOM manipulation.
- Build `npm run build` = `vue-tsc -b && vite build` -> `dist/`;
  typecheck `npx vue-tsc -b`; `npm run dev`. No test/lint scripts.

## Key Rules

- Vue 3 best practices: `<script setup>`, Composition API, no Options API, no `this`.
- Gebruik `computed()` voor afgeleide state.
- Gebruik `defineProps<{ ... }>` voor type-safe props.
- TypeScript strict mode: `strict`, `noUnusedLocals`, `noUnusedParameters`,
  `noFallthroughCasesInSwitch`, `erasableSyntaxOnly`, `verbatimModuleSyntax`
  (`import type`), no `any`.
- Verify with `npx vue-tsc -b`, then `npm run build`.
