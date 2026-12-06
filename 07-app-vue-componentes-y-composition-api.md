# 07 - `src/App.vue`: Componentes SFC, Sintaxis de Vue 3 y Composition API

## 1. ¿Qué papel cumple `src/App.vue`?

En la cadena de arranque (`index.html` $\rightarrow$ `src/main.js` $\rightarrow$ `src/App.vue`), **`App.vue` es el componente raíz (el padre de toda la interfaz)**.

Todo lo que el usuario ve e interactúa en BestSpanish vive dentro de `App.vue` o dentro de componentes hijos que `App.vue` importa y renderiza. Mientras `index.html` es el marco exterior fijo de la página, `App.vue` es el lienzo vivo que cambia dinámicamente sin recargar el navegador.

---

## 2. ¿Qué es un archivo `.vue` (Single-File Component / SFC)?

Un archivo `.vue` es un **Componente de Archivo Único** (_Single-File Component_ o SFC). Su propósito es encapsular en un solo archivo las tres piezas de una pieza de interfaz:

1. **Lógica (JavaScript):** datos, estado y funciones (`<script setup>`).
2. **Estructura (HTML enriquecido):** qué se dibuja en pantalla (`<template>`).
3. **Diseño (CSS):** cómo se ve esa pieza (`<style scoped>`).

### Anatomía de nuestro `src/App.vue` base

```vue
<script setup></script>

<template>
  <main>
    <h1>BestSpanish</h1>
    <p>Plataforma interactiva de español</p>
  </main>
</template>

<style scoped></style>
```

- **`<script setup>`**: Aquí va la lógica de JavaScript del componente. El atributo `setup` activa la sintaxis moderna y directa de Vue 3 (las variables y funciones que declares aquí quedan disponibles automáticamente para el `<template>` sin necesidad de exportar nada manualmente).
- **`<template>`**: Contiene el HTML del componente. Vite compila este bloque a funciones de JavaScript ultrarrápidas. En Vue 3 puedes tener uno o varios elementos HTML hermanos directamente dentro de `<template>`.
- **`<style scoped>`**: Contiene las reglas CSS exclusivas de este componente. La palabra clave **`scoped`** es fundamental: Vite añade automáticamente un identificador único a las etiquetas HTML de este archivo para que los estilos que escribas aquí **no se filtren ni rompan otros componentes** de la aplicación.

---

## 3. ¿Cómo entiende Vite un archivo `.vue`?

El navegador web **no entiende** archivos `.vue` de forma nativa (solo entiende HTML, CSS y JavaScript estándar).

Aquí entra el plugin `@vitejs/plugin-vue` configurado en nuestro `vite.config.js`:

1. Cuando `main.js` importa `App.vue`, Vite intercepta el archivo al vuelo.
2. Separa los tres bloques (`<script>`, `<template>`, `<style>`).
3. Transforma todo en JavaScript y CSS estándar que el navegador ejecuta al instante.
4. Gracias al **HMR (Hot Module Replacement)** de Vite, si editas el CSS o el texto dentro de `App.vue` y guardas, el navegador actualiza el cambio en milisegundos sin perder el estado de la aplicación.

---

## 4. Las dos formas de escribir Vue: Options API vs. Composition API

Históricamente existen dos estilos para escribir la lógica dentro de `<script>` en Vue:

| Característica                        | Options API (Estilo clásico / Vue 2)                                                             | Composition API con `<script setup>` (Estilo moderno / Vue 3)                         |
| :------------------------------------ | :----------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------ |
| **Cómo se organiza**                  | Obliga a separar el código por bloques rígidos (`data()`, `methods:`, `computed:`, `mounted()`). | Código JavaScript libre y lineal; agrupa cada funcionalidad junta donde la necesitas. |
| **Código repetitivo (_boilerplate_)** | Alto (`export default { ... }`, uso constante de `this.`).                                       | Mínimo. No existe `this` ni `export default`.                                         |
| **Reutilización de lógica**           | Difícil (_mixins_ propensos a colisiones de nombres).                                            | Limpia y modular mediante funciones reutilizables (_composables_).                    |
| **Estado actual**                     | Mantenida por compatibilidad con proyectos antiguos.                                             | **Estándar oficial recomendado por Vue 3.**                                           |

### Decisión fija de arquitectura para BestSpanish

En todo el proyecto **BestSpanish** utilizaremos **única y exclusivamente Composition API con `<script setup>`**. Nunca mezclaremos _Options API_ (`export default`, `data()`, `methods`).

---

## 5. Sintaxis esencial de Vue 3 que usaremos en `<template>` y `<script setup>`

Aunque ahora nuestro `App.vue` es estático, estas son las 4 piezas sintácticas fundamentales que usaremos en todos los componentes:

1. **Interpolación de texto (`{{ }}`)**: Imprime una variable de JavaScript dentro del HTML.
   ```vue
   <h1>{{ titulo }}</h1>
   ```
2. **Reactividad (`ref`)**: En Vue 3, para que un cambio en una variable actualice la pantalla automáticamente, se envuelve con `ref()`. En `<script setup>` se accede con `.value`; en `<template>` se usa directamente sin `.value`.

   ```vue
   <script setup>
   import { ref } from "vue";
   const aciertos = ref(0);
   function sumarAcierto() {
     aciertos.value++;
   }
   </script>

   <template>
     <button @click="sumarAcierto">Aciertos: {{ aciertos }}</button>
   </template>
   ```

3. **Eventos (`@evento`)**: Atajo de `v-on:` para reaccionar a acciones del usuario (`@click`, `@submit.prevent`, `@input`).
4. **Atributos dinámicos (`:atributo`)**: Atajo de `v-bind:` para pasar valores dinámicos de JavaScript a atributos HTML (`:disabled="cargando"`, `:class="{ activo: esCorrecto }"`).
