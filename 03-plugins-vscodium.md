---
proyecto: BestSpanish
etapa: 1 - Fundación e Infraestructura
herramienta: VSCodium (Linux Mint)
extensiones: [Vue.volar, dbaeumer.vscode-eslint, esbenp.prettier-vscode]
fecha: 2026-12-05
---

# 03. Entorno de Desarrollo en VSCodium: Extensiones Esenciales para Vue 3 y Vite

## 1. Filosofía del Entorno: Minimalismo Funcional
Para trabajar con fluidez en un proyecto **Vue 3 + Vite**, el editor debe aportar inteligencia de código y formato automático sin consumir memoria innecesaria ni generar conflictos entre formateadores.

En **VSCodium** (compilación libre sin telemetría de VS Code), las extensiones se descargan desde **Open VSX** (el registro abierto equivalente al Marketplace de Microsoft). Con **3 extensiones específicas** cubrimos el ciclo completo de desarrollo.

---

## 2. Las 3 Extensiones Instaladas y su Función Técnica

### A. Vue (Official) — `Vue.volar`
* **Publicador:** `Vue`
* **Qué hace:** Es el servidor de lenguaje (*Language Server*) oficial para Vue 3.
* **Capacidades clave:**
  * Analiza los tres bloques de un *Single-File Component* (`.vue`) de forma unificada: `<script setup>`, `<template>` y `<style scoped>`.
  * Autocompleta directivas propias de Vue (`v-if`, `v-for`, `v-model`, `@click`) y nombres de props entre componentes padre e hijo.
  * Permite hacer `Ctrl + Clic` sobre cualquier componente importado para saltar directamente a su archivo fuente.
* **Regla de mantenimiento:** Nunca instalar *Vetur* (extensión obsoleta de Vue 2), ya que entra en conflicto directo con *Vue (Official)*.

### B. ESLint — `dbaeumer.vscode-eslint`
* **Publicador:** `dbaeumer`
* **Qué hace:** Integra el analizador estático de código (**linter**) directamente en el editor.
* **Diferencia entre Linter y Formateador:**
  * **ESLint** vigila la **calidad y lógica del código** (detecta variables declaradas que nunca se usan, errores de sintaxis en JavaScript, mutaciones indebidas de props en Vue o malas prácticas que provocarían fallos en tiempo de ejecución).
  * Subraya en rojo (errores) o amarillo (advertencias) antes siquiera de que guardes el archivo.

### C. Prettier - Code formatter — `esbenp.prettier-vscode`
* **Publicador:** `Prettier`
* **Qué hace:** Es un formateador de código determinista (*opinionated formatter*).
* **Capacidades clave:**
  * Se encarga exclusivamente de la **estética y legibilidad**: sangría (indentación), saltos de línea, comillas simples o dobles y cierre de etiquetas HTML/Vue.
  * Garantiza que todos los archivos `.vue`, `.js`, `.json` y `.css` de **BestSpanish** mantengan exactamente la misma estructura visual.

---

## 3. Configuración Recomendada en VSCodium (`settings.json`)

Para que **Prettier** ordene automáticamente tus archivos `.vue` cada vez que pulses `Ctrl + S` (guardar), conviene definirlo como formateador predeterminado en VSCodium:

1. En VSCodium pulsa `Ctrl + ,` (o menú *Archivo $\rightarrow$ Preferencias $\rightarrow$ Configuración*).
2. Busca **`Format On Save`** y marca la casilla (`editor.formatOnSave`).
3. Busca **`Default Formatter`** (`editor.defaultFormatter`) y selecciona **`Prettier - Code formatter`** (`esbenp.prettier-vscode`).

---

## 4. Verificación Rápida del Entorno
- [x] `Vue (Official)` instalada y habilitada.
- [x] `ESLint` instalada y habilitada.
- [x] `Prettier - Code formatter` instalada y habilitada.
- [ ] Al abrir `src/App.vue`, el código aparece coloreado por bloques y sin alertas de extensión faltante.