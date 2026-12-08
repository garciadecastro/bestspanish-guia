---
titulo: "19 - Router y pantalla de bienvenida"
fecha: 2026-11-13
tags: [bestspanish, vue-router, vue, pwa, hito-a]
---

# 19 · Router y pantalla de bienvenida (Hito A)

## Objetivo

Convertir la app de "una sola página metida en App.vue" a una estructura de
múltiples pantallas navegables por URL, base obligatoria para login/registro
y zona privada.

## Piezas creadas/modificadas

- `src/router/index.js`: define la ruta `/` → `PantallaBienvenida`.
- `src/views/PantallaBienvenida.vue`: primera pantalla real, con `<script setup>`,
  template y `<style scoped>` usando variables de `main.css`.
- `src/main.js`: registra el router con `.use(router)`.
- `src/App.vue`: pasa a ser envoltorio que dibuja `<RouterView />`.

## Conceptos clave

- **SFC (.vue):** VSCodium no resalta su sintaxis por defecto (el editor lo ve
  blanco); Vite sí lo compila sin problema. Pendiente opcional: extensión
  Vue - Official (Volar) para resaltado en el editor.
- **createWebHistory():** URLs limpias (`/`, `/login`...) sin el `#` de hash.
- **scoped:** el CSS de un componente solo afecta a ese componente.
- **Bundle:** instalar vue-router/pinia NO aumentó el bundle (63 kB) porque
  Vite solo incluye código que se importa y usa.

## Incidentes resueltos

1. `Found another Vite dev process` → servidor viejo vivo; se mató con
   `kill <PID>` o `Ctrl+C` en su terminal.
2. 4 vulnerabilidades moderadas de `glob`/`minimatch` (dependencias de build
   de vite-plugin-pwa): sin vector de ataque real; NO se aplicó
   `npm audit fix --force` (hubiera downgradeado vite-plugin-pwa 2→1.1,
   breaking change). Decisión: documentar y seguir.

## Punto de verificación

- `npm run dev` → http://localhost:5173/ muestra la bienvenida (título en
  `--color-acento`).
- `npm run build` → sigue limpio, mismo bundle.

## Reversión

- `npm uninstall vue-router pinia` y recuperar App.vue/main.js del commit
  anterior (a9b12e7).