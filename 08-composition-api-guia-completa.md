# 08 - Composition API con `<script setup>`: Guía Completa para BestSpanish

## 1. Regla de arquitectura del proyecto

En **BestSpanish** utilizamos **única y exclusivamente Composition API con `<script setup>`**.

No utilizamos Options API (`export default`, `data()`, `methods:`, `computed:`, `mounted()`) ni la sintaxis antigua de Composition API con `setup() { return { ... } }`. Todo lo que declares en el nivel superior de `<script setup>` queda expuesto automáticamente para usarse en `<template>`.

---

## 2. Reactividad: Cómo hacer que la pantalla cambie sola

En JavaScript normal, si cambias el valor de una variable (`let puntos = 5`), el HTML no se entera y no se actualiza. En Vue 3, la reactividad se construye con dos funciones principales: `ref()` y `reactive()`.

### A. `ref()` (El estándar para casi todo)

Sirve para cualquier tipo de dato: números, textos, booleanos, arrays y objetos.

- **Regla de oro:** Dentro de `<script setup>` se lee y se modifica usando **`.value`**. Dentro de `<template>` se escribe **sin `.value`** (Vue lo desenvuelve automáticamente).

```vue
<script setup>
import { ref } from "vue";

const nivel = ref("B1");
const aciertos = ref(0);
const respuestas = ref(["hablo", "hablas", "habla"]);

function registrarAcierto() {
  aciertos.value++;
  respuestas.value.push("hablamos");
}
</script>

<template>
  <p>Nivel actual: {{ nivel }}</p>
  <p>Aciertos: {{ aciertos }}</p>
  <button @click="registrarAcierto">Sumar acierto</button>
</template>
```

### B. `reactive()` (Solo para objetos agrupados)

Sirve únicamente para objetos (no funciona con números ni textos sueltos). No usa `.value`, pero si reasignas el objeto entero pierdes la reactividad. Por seguridad y consistencia, en BestSpanish preferiremos **`ref()`** como norma general.

```vue
<script setup>
import { reactive } from "vue";

const alumno = reactive({
  nombre: "Ana",
  nivel: "A2",
  racha: 4,
});

function subirRacha() {
  alumno.racha++; // Sin .value
}
</script>
```

---

## 3. Propiedades Computadas: `computed()`

Cuando necesitas un valor que **se calcula automáticamente** a partir de otros datos reactivos (por ejemplo, el porcentaje de aciertos o filtrar una lista de verbos), usas `computed()`.

- Vue guarda el resultado en caché y solo lo recalcula si cambia alguna de sus dependencias.
- Al igual que `ref()`, dentro de `<script setup>` se lee con `.value`.

```vue
<script setup>
import { ref, computed } from "vue";

const totales = ref(10);
const aciertos = ref(8);

const porcentaje = computed(() => {
  if (totales.value === 0) return 0;
  return Math.round((aciertos.value / totales.value) * 100);
});
</script>

<template>
  <p>Nota: {{ porcentaje }}%</p>
</template>
```

---

## 4. Observadores: `watch()`

Mientras `computed()` sirve para **calcular un dato**, `watch()` sirve para **ejecutar una acción secundaria** cuando un dato cambia (por ejemplo, guardar automáticamente el progreso en `localStorage` cada vez que cambia el nivel del alumno).

```vue
<script setup>
import { ref, watch } from "vue";

const nivel = ref("A1");

watch(nivel, (nuevoNivel, nivelAnterior) => {
  console.log(`El alumno pasó de ${nivelAnterior} a ${nuevoNivel}`);
  localStorage.setItem("nivel_bestspanish", nuevoNivel);
});
</script>
```

---

## 5. Ciclo de Vida del Componente (`onMounted`, `onUnmounted`)

Permite ejecutar código en momentos exactos de la existencia del componente en pantalla:

- **`onMounted()`**: Se ejecuta justo después de que Vue dibuja el HTML del componente en el navegador. Ideal para cargar datos iniciales, leer `localStorage` o enfocar un `<input>`.
- **`onUnmounted()`**: Se ejecuta justo antes de que el componente desaparezca de la pantalla. Ideal para limpiar temporizadores (`clearInterval`) o detener audios.

```vue
<script setup>
import { ref, onMounted } from "vue";

const progresoGuardado = ref(null);

onMounted(() => {
  progresoGuardado.value = localStorage.getItem("nivel_bestspanish") || "A1";
});
</script>
```

---

## 6. Comunicación entre Componentes: `defineProps` y `defineEmits`

Una aplicación Vue es un árbol de componentes (un componente padre contiene componentes hijos, como `App.vue` conteniendo `TarjetaEjercicio.vue`). La comunicación sigue siempre una regla estricta: **los datos bajan con Props y los eventos suben con Emits**.

### En el componente hijo (`TarjetaEjercicio.vue`):

```vue
<script setup>
// 1. Datos que el hijo RECIBE del padre (solo lectura)
const props = defineProps({
  pregunta: { type: String, required: true },
  puntos: { type: Number, default: 1 },
});

// 2. Eventos que el hijo ENVÍA al padre
const emit = defineEmits(["responder"]);

function confirmarRespuesta() {
  emit("responder", props.puntos);
}
</script>

<template>
  <div>
    <p>{{ pregunta }}</p>
    <button @click="confirmarRespuesta">Responder (+{{ puntos }})</button>
  </div>
</template>
```

### En el componente padre (`App.vue`):

```vue
<script setup>
import { ref } from "vue";
import TarjetaEjercicio from "./components/TarjetaEjercicio.vue";

const puntuacionTotal = ref(0);

function sumarPuntos(puntosGanados) {
  puntuacionTotal.value += puntosGanados;
}
</script>

<template>
  <p>Total: {{ puntuacionTotal }}</p>
  <TarjetaEjercicio
    :puntos="2"
    @responder="sumarPuntos"
    pregunta="Conjuga 'ir' en pretérito indefinido (yo)"
  />
</template>
```

---

## 7. Directivas esenciales en `<template>`

Las directivas son atributos especiales de Vue que empiezan por `v-`:

1. **`v-if` / `v-else-if` / `v-else`**: Renderiza o elimina elementos del DOM según una condición.
   ```vue
   <p v-if="esCorrecto">¡Correcto!</p>
   <p v-else>Inténtalo de nuevo.</p>
   ```
2. **`v-show`**: Oculta o muestra un elemento usando CSS (`display: none`), sin destruirlo del DOM. Mejor que `v-if` si el elemento cambia de visibilidad muy rápido.
3. **`v-for`**: Repite un bloque HTML por cada elemento de un array. **Siempre exige `:key`** con un identificador único.
   ```vue
   <ul>
     <li v-for="verbo in verbos" :key="verbo.id">
       {{ verbo.infinitivo }}
     </li>
   </ul>
   ```
4. **`v-model`**: Enlace bidireccional para formularios (`<input>`, `<select>`, `<textarea>`). Lo que escribe el usuario actualiza la variable `ref` al instante, y viceversa.
   ```vue
   <input v-model="respuestaUsuario" placeholder="Escribe tu respuesta..." />
   ```

---

## 8. Composables (`src/composables/`)

Son la mayor ventaja de Composition API. Un **composable** es un archivo `.js` normal (nombrado por convención empezando por `use`, como `useAudio.js` o `useProgreso.js`) que encapsula lógica reactiva reutilizable entre distintos componentes.

### Ejemplo (`src/composables/useContador.js`):

```javascript
import { ref } from "vue";

export function useContador(inicial = 0) {
  const valor = ref(inicial);
  const incrementar = () => valor.value++;
  const reiniciar = () => (valor.value = inicial);

  return { valor, incrementar, reiniciar };
}
```

Cualquier componente `.vue` puede importarlo y usarlo en dos líneas sin duplicar código.

---

## 9. Orden interno obligatorio de cada archivo `.vue`

Para que todos los componentes de BestSpanish sean idénticos en estructura y fáciles de leer, seguiremos siempre este orden exacto:

```vue
<script setup>
// 1. Importaciones (Vue, composables, componentes hijos)
// 2. Props y Emits (defineProps, defineEmits)
// 3. Estado reactivo (ref)
// 4. Propiedades computadas (computed)
// 5. Funciones / Lógica
// 6. Observadores y Ciclo de vida (watch, onMounted)
</script>

<template>
  <!-- Estructura HTML semántica -->
</template>

<style scoped>
/* Estilos CSS aislados del componente */
</style>
```
