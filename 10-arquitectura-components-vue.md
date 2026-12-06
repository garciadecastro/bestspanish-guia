# 10 - `src/components/`: Arquitectura y Convenciones de Componentes en Vue 3

## 1. ¿Para qué sirve la carpeta `src/components/`?

Si `src/App.vue` es el contenedor principal de la aplicación, **`src/components/` es la caja de piezas reutilizables** con las que construimos toda la interfaz.

En lugar de escribir 1.500 líneas de HTML y lógica dentro de `App.vue`, dividimos la interfaz en piezas pequeñas, independientes y especialistas:

- Una barra de navegación (`BarraSuperior.vue`)
- Una tarjeta de ejercicio (`TarjetaEjercicio.vue`)
- Un reproductor de audio para pronunciación (`ReproductorAudio.vue`)
- Un botón de opción múltiple (`BotonOpcion.vue`)

### ¿Qué eliminamos de la plantilla inicial?

Al crear el proyecto, Vite incluye archivos de demostración dentro de `src/components/` (`HelloWorld.vue`, `TheWelcome.vue`, `WelcomeItem.vue` y la subcarpeta `icons/`). Eliminamos todo ese contenido para dejar `src/components/` completamente limpia y lista para nuestras propias piezas de **BestSpanish**.

_(Nota sobre Git: Git no rastrea carpetas completamente vacías; en cuanto guardemos el primer componente `.vue` dentro, volverá a aparecer en el control de versiones)._

---

## 2. Reglas de nombrado y estructura en BestSpanish

Para mantener orden absoluto cuando la aplicación crezca:

1. **PascalCase obligatorio (mínimo dos palabras):** Todos los archivos dentro de `src/components/` se nombran empezando con mayúscula y usando al menos dos palabras (`TarjetaVerbo.vue`, `SelectorNivel.vue`, `BarraProgreso.vue`). Esto evita colisiones con etiquetas estándar de HTML (`<header>`, `<button>`, `<audio>`).
2. **Componentes base vs. Componentes de dominio:**
   - `src/components/ui/`: Piezas genéricas reutilizables en cualquier pantalla (`BotonBase.vue`, `ModalBase.vue`, `TarjetaBase.vue`).
   - `src/components/ejercicios/`: Piezas específicas de la enseñanza de español (`EjercicioHuecos.vue`, `TablaConjugacion.vue`).
3. **Un archivo, una responsabilidad:** Si un componente supera las ~150-200 líneas o hace dos tareas distintas, se divide en dos componentes más pequeños.

---

## 3. Cómo se conecta un componente hijo dentro de `App.vue`

Con **Composition API (`<script setup>`)**, importar y usar un componente hijo requiere solo dos pasos (no hace falta registrarlo en ningún objeto `components:`):

```vue
<script setup>
// 1. Se importa el archivo .vue desde src/components/
import TarjetaEjercicio from "./components/TarjetaEjercicio.vue";
</script>

<template>
  <!-- 2. Se usa directamente como una etiqueta HTML -->
  <TarjetaEjercicio />
</template>
```
