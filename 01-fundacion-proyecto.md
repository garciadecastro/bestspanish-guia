---
proyecto: BestSpanish
etapa: 1 - Fundación e Infraestructura
stack: [Vue 3, Vite, PWA]
fecha: 2026-12-05
estado: En progreso
---

# Etapa 1: Fundación del Proyecto (Vite + Vue 3 + PWA)

## 1. Objetivo Técnico y Pedagógico
Sentar las bases de **BestSpanish**, una aplicación web progresiva (**PWA**) diseñada para la enseñanza interactiva de español (ELE) online y offline. El uso de **Vite** como empaquetador permite un entorno de desarrollo instantáneo y una compilación optimizada para dispositivos móviles y de escritorio.

## 2. Arquitectura Inicial
* **Framework:** Vue 3 (JavaScript moderno ES6+, sin TypeScript).
* **Motor / Bundler:** Vite (`v8.4.1`).
* **Soporte Offline / Instalable:** `vite-plugin-pwa` (generación automática de *Web App Manifest* y *Service Worker*).
* **Ubicación local:** `~/Escritorio/carlos/00 best spanish/bestspanish`

## 3. Bitácora de Comandos Ejecutados

### Inicialización del esqueleto Vue 3
```bash
npm create vue@latest .
```
* **Configuración seleccionada:** Nombre del paquete `bestspanish`, sin TypeScript, sin características experimentales y conservando la estructura de ejemplo inicial (`Skip example code: No`).

### Instalación de dependencias base y módulo PWA
```bash
npm install
npm install -D vite-plugin-pwa
```
* `npm install`: Descarga Vue 3, Vite y el plugin oficial `@vitejs/plugin-vue` en `node_modules/`.
* `-D vite-plugin-pwa`: Instala el generador de PWA como dependencia de desarrollo (`devDependencies` en `package.json`).

### Verificación del servidor local
```bash
npm run dev
```
* Levanta el entorno de desarrollo en `http://localhost:5173/` con recarga instantánea (HMR). Se detiene en terminal con `Ctrl + C`.

## 4. Estructura de Archivos Generada
* `index.html`: Punto de entrada único (SPA) donde se monta la aplicación en `<div id="app">`.
* `package.json`: Manifiesto de dependencias y scripts (`dev`, `build`, `preview`).
* `vite.config.js`: Archivo de configuración del motor Vite (pendiente configurar el manifiesto PWA).
* `public/`: Archivos estáticos públicos que se copian tal cual al compilar (iconos, `favicon.ico`).
* `src/`: Código fuente de la aplicación (`main.js`, `App.vue`, `components/`, `assets/`).

## 5. Próximos Pasos
- [ ] Configurar `vite.config.js` con los metadatos de la PWA (`manifest` y caché offline).
- [ ] Añadir los iconos PWA (`192x192` y `512x512`) en `public/`.
- [ ] Inicializar Git y vincular el repositorio remoto en GitHub.