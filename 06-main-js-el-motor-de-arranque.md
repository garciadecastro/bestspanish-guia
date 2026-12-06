# 06 - `src/main.js`: El Motor de Arranque de Vue 3

## 1. ¿Qué papel cumple `src/main.js`?

Si `index.html` es el escenario vacío (`<div id="app"></div>`), **`src/main.js` es el director de escena** que enciende el motor de Vue 3, toma el componente raíz (`App.vue`) y lo proyecta dentro del navegador.

Es el primer archivo de JavaScript que ejecuta `index.html` mediante `<script type="module" src="/src/main.js"></script>`.

## 2. Anatomía línea por línea de nuestro `src/main.js`

```javascript
import { createApp } from "vue";
import App from "./App.vue";

createApp(App).mount("#app");
```

1. **`import { createApp } from 'vue'`**: Importa desde la librería oficial de Vue la función encargada de fabricar una instancia independiente de la aplicación.
2. **`import App from './App.vue'`**: Importa nuestro componente raíz (`App.vue`), que funcionará como el contenedor padre de todas las pantallas, menús y ejercicios de BestSpanish.
3. **`createApp(App)`**: Crea la aplicación en memoria usando `App.vue` como pieza central.
4. **`.mount('#app')`**: Busca en `index.html` el elemento HTML cuyo atributo sea `id="app"` (`#app` usa sintaxis de selector CSS) y reemplaza su interior con todo lo que renderice `App.vue`.

## 3. ¿Por qué borramos `import './assets/main.css'`?

La plantilla inicial de Vite incluye `import './assets/main.css'` para aplicar estilos de demostración (colores verdes, rejillas centradas y tipografías por defecto). Al eliminar esa línea en `main.js`, dejamos la aplicación completamente limpia de estilos ajenos antes de construir nuestro propio diseño.

## 4. ¿Qué más se configurará aquí más adelante?

A medida que crezca BestSpanish, `src/main.js` será el único lugar donde registraremos herramientas globales antes de llamar a `.mount('#app')`, usando el método `.use(...)`:

- **Estilos globales propios** (nuestro CSS base o Tailwind).
- **Vue Router** (`app.use(router)`): para navegar entre pantallas (`/`, `/ejercicios`, `/gramatica`) sin recargar la página.
- **Pinia** (`app.use(pinia)`): para guardar el estado global (progreso del alumno, nivel A1–C2, puntuación).
- **Registro del Service Worker (PWA)**: para gestionar actualizaciones offline cuando sea necesario.

### Ejemplo de cómo se verá en el futuro (referencia):

```javascript
import { createApp } from "vue";
import App from "./App.vue";
// import router from './router'
// import './assets/estilos-globales.css'

const app = createApp(App);
// app.use(router)
app.mount("#app");
```
