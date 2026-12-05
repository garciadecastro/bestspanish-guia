---
proyecto: BestSpanish
etapa: 1 - Fundación e Infraestructura
archivo: vite.config.js
nivel: Senior / Arquitectura Frontend
stack: [Vite 8, Vue 3, Workbox, Service Workers]
fecha: 2026-12-05
---

# 02. `vite.config.js` a Nivel Senior: Motor de Construcción y Arquitectura PWA

## 1. ¿Qué es realmente `vite.config.js` y dónde se ejecuta?

Un error común al empezar con frameworks modernos es confundir **el código que corre en el navegador del alumno** (`src/`) con **el código que corre en tu computadora durante el desarrollo y la compilación** (`vite.config.js`).

* **Entorno de ejecución:** `vite.config.js` **nunca llega al navegador del usuario**. Se ejecuta exclusivamente sobre **Node.js** en tu máquina local (o en el servidor de integración continua cuando despliegas).
* **Función arquitectónica:** Es el plano director que le indica a Vite cómo resolver rutas de archivos, cómo transformar código moderno (`.vue`, ESNext) en código estándar entendible por cualquier navegador, cómo empaquetar los recursos para producción (`npm run build`) y qué metadatos e interceptores de red (Service Workers) debe inyectar para convertir una web tradicional en una **Progressive Web App (PWA)**.

---

## 2. Anatomía Línea por Línea de tu Configuración

### A. Resolución de Rutas en Node.js (`node:url`)
```javascript
import { fileURLToPath, URL } from 'node:url'
```
* **Por qué lleva el prefijo `node:`:** Es una convención moderna de Node.js que exige explícitamente importar módulos nativos del sistema operativo y no buscar por error un paquete llamado `url` dentro de `node_modules/`.
* **Qué resuelve:** En módulos ES (`import`/`export`), las clásicas variables `__dirname` y `__filename` de CommonJS no existen. `new URL('./src', import.meta.url)` calcula la ruta absoluta de tu carpeta `src` relativa a la ubicación física de `vite.config.js`, y `fileURLToPath()` la convierte en una ruta válida para el sistema de archivos de Linux/Windows.

### B. El Contenedor de Configuración (`defineConfig`)
```javascript
import { defineConfig } from 'vite'

export default defineConfig({ ... })
```
* **Qué hace en tiempo de ejecución:** Nada. Devuelve exactamente el mismo objeto que le pasas.
* **Por qué se usa a nivel profesional:** Proporciona **tipado estático e IntelliSense** mediante JSDoc/TypeScript interno en VSCodium/VS Code. Si escribes mal una propiedad o pasas un número donde Vite espera un arreglo, el editor lo subraya antes de ejecutar nada.

### C. El Sistema de Plugins (`plugins: [...]`)
Vite se apoya en **Rollup** (para compilación de producción) y **esbuild / Rolldown** (para transpilación ultrarrápida en desarrollo). Los plugins son *middlewares* que interceptan archivos en el momento en que Vite los lee:

1. **`vue()` (`@vitejs/plugin-vue`):**
   * Toma cada archivo `.vue` (Single-File Component) y lo disecciona en tres flujos independientes: compila el `<template>` a funciones `render()` de JavaScript puro, transforma `<script setup>` y aísla `<style scoped>` añadiendo atributos únicos (`data-v-xxxxxxx`) tanto al HTML como al CSS.
2. **`vueDevTools()` (`vite-plugin-vue-devtools`):**
   * Solo actúa en modo desarrollo (`npm run dev`). Inyecta una capa visual en el navegador para inspeccionar el árbol de componentes, mutar variables reactivas en vivo y medir tiempos de renderizado. En producción (`npm run build`), Vite lo excluye automáticamente para no regalar información interna ni añadir peso al paquete final.
3. **`VitePWA({ ... })` (`vite-plugin-pwa`):**
   * Es el orquestador que integra **Workbox** (la librería estándar de Google para Service Workers) dentro del ciclo de vida de Vite.

### D. Alias de Importación (`resolve.alias`)
```javascript
resolve: {
  alias: {
    '@': fileURLToPath(new URL('./src', import.meta.url)),
  },
}
```
* **Problema que resuelve:** Evita el *"infierno de rutas relativas"* (`../../../stores/progreso.js`) cuando reorganizas carpetas.
* **Resultado:** `@/components/Tarjeta.vue` siempre apunta a `/ruta/absoluta/bestspanish/src/components/Tarjeta.vue`. Si mañana mueves un componente de subcarpeta, sus importaciones internas siguen funcionando sin tocar una sola línea.

---

## 3. Cómo Funciona la PWA por Dentro (Ciclo de Vida Real)

Cuando ejecutas `npm run build`, `VitePWA` genera dos piezas críticas en la carpeta `dist/`:

### Pieza 1: El Web App Manifest (`manifest.webmanifest`)
Es un archivo JSON estático que Vite enlaza automáticamente en el `<head>` del `index.html` compilado (`<link rel="manifest" href="/manifest.webmanifest">`).

* **`registerType: 'autoUpdate'`:**
  * **Qué ocurre sin esto:** Por defecto, un Service Worker espera a que el alumno cierre *todas* las pestañas abiertas de la app para activar una versión nueva.
  * **Qué hace `'autoUpdate'`:** En cuanto subes una mejora o un ejercicio nuevo a producción y el alumno abre la app con internet, el nuevo Service Worker se descarga, toma el control de inmediato (`skipWaiting` + `clientsClaim`) y recarga la vista para que nunca estudie con código obsoleto.
* **`display: 'standalone'`:**
  * Elimina la barra de direcciones, botones de navegación y pestañas del navegador móvil. El sistema operativo (Android/iOS) abre BestSpanish en su propia ventana independiente dentro del selector de aplicaciones recientes.
* **`orientation: 'portrait'`:**
  * Sugiere al sistema operativo bloquear la vista en vertical al abrirse desde el icono de inicio, ideal para ejercicios de lectura y audio en móviles.
* **`purpose: 'any maskable'` en iconos:**
  * Android aplica máscaras dinámicas (círculos, cuadrados redondeados, gotas) según el fabricante del teléfono. Un icono `maskable` garantiza que el logotipo de BestSpanish tenga margen de seguridad suficiente para no quedar recortado en los bordes.

### Pieza 2: El Service Worker (`sw.js`) y el Motor Workbox
Un **Service Worker** es un hilo de ejecución de JavaScript independiente del hilo principal de Vue. **No tiene acceso al DOM** (no puede tocar el HTML), pero actúa como un **proxy programable de red** situado entre tu aplicación Vue y el internet real.

```
[ App Vue (BestSpanish) ]
          │
          ▼  (Pide audio.mp3 o ejercicio.json)
[ Service Worker (sw.js) ] ──► ¿Está en Caché Storage? ──► SÍ: Devuelve al instante (0 ms, Offline)
          │
          ▼ NO (o requiere red)
[ Internet / Servidor ] ──► Descarga, guarda copia en caché y entrega a Vue
```

#### ¿Qué hace exactamente `workbox.globPatterns`?
```javascript
workbox: {
  globPatterns: ['**/*.{js,css,html,ico,png,svg,mp3,ogg,json}'],
}
```
* **Precaching (Pre-almacenamiento en caché):** Durante la compilación (`npm run build`), Workbox escanea toda la carpeta `dist/` buscando archivos que coincidan con esos patrones (`**/*` = en cualquier subcarpeta).
* Genera un inventario criptográfico (con *hashes* MD5/SHA por archivo) dentro de `sw.js`.
* La primera vez que un alumno entra a BestSpanish, el Service Worker descarga silenciosamente en segundo plano todos esos `.js`, `.css`, `.html`, `.json` y audios `.mp3`/`.ogg` al almacenamiento local del navegador (**Cache Storage**).
* **Diferencia entre `includeAssets` y `globPatterns`:**
  * `globPatterns` captura todo lo que Vite procesa o compila hacia `dist/`.
  * `includeAssets` fuerza explícitamente a incluir archivos sueltos de la carpeta `public/` (como `favicon.ico` o `apple-touch-icon.png`) que no siempre son referenciados dentro del código JavaScript de Vue.

---

## 4. Dos Reglas de Oro para No Romperte la Cabeza Desarrollando

1. **En `npm run dev` NO hay Service Worker activo (por diseño):**
   * Si el Service Worker cacheara tus archivos mientras estás programando, guardarías un cambio en Vue, refrescarías el navegador y seguirías viendo la versión vieja.
   * **Cómo probar la PWA real:** Siempre debes compilar y levantar el servidor de previsualización:
     ```bash
     npm run build && npm run preview
     ```
2. **El límite de tamaño de archivos en Precaching (2 MB por defecto):**
   * Workbox ignora por seguridad cualquier archivo individual mayor a **2 MiB** para no saturar el plan de datos móviles del alumno al instalar la app.
   * **Implicación directa para BestSpanish:** Tus locuciones en español (`.mp3` u `.ogg` comprimidos a 64-96 kbps mono) pesarán entre 100 KB y 600 KB, por lo que entrarán sin problemas en el precaching offline. Si en el futuro incluyes videos largos, deberán cargarse bajo demanda (*runtime caching*) y no en `globPatterns`.

---

## 5. Checklist de Dominio de este Módulo
- [x] Comprendo que `vite.config.js` corre en Node.js y no en el navegador.
- [x] Sé para qué sirve el alias `@` y por qué evita rutas relativas frágiles.
- [x] Entiendo la diferencia entre el **Manifest** (apariencia e instalación) y el **Service Worker** (proxy offline de red).
- [x] Sé por qué necesito `npm run build && npm run preview` para auditar la PWA.