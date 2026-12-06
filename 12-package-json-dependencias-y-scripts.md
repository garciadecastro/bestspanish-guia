# 12 - `package.json`: El Manifiesto del Proyecto, Scripts y Dependencias

## 1. ¿Para qué sirve `package.json`?

Es el **documento de identidad y lista de materiales** de todo proyecto moderno en JavaScript/Node.js. Sin este archivo, ni `npm` ni Vite sabrían qué comandos existen, qué librerías necesita la aplicación para funcionar ni qué versión de Node.js exige el entorno.

Además, funciona junto a **`package-lock.json`** (generado automáticamente por `npm`), que congela la versión exacta de cada sub-dependencia para que si clonas `bestspanish` en otra computadora dentro de dos años, se instale exactamente el mismo árbol de código sin sorpresas.

---

## 2. Anatomía línea por línea de nuestro `package.json`

```json
{
  "name": "bestspanish",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "vue": "^3.5.42"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^6.0.8",
    "vite": "^8.2.2",
    "vite-plugin-pwa": "^2.0.0",
    "vite-plugin-vue-devtools": "^8.2.1"
  },
  "engines": {
    "node": "^22.18.0 || >=24.12.0"
  }
}
```

### A. Identidad y configuración del módulo

- **`"name": "bestspanish"`**: Nombre interno del paquete.
- **`"version": "0.0.0"`**: Versión inicial en fase de desarrollo antes del primer lanzamiento (`1.0.0`).
- **`"private": true`**: Seguro de protección que impide publicar por accidente el código fuente en el registro público de `npm`.
- **`"type": "module"`**: Indica a Node.js que todo el proyecto usa módulos estándar modernos de ES (`import` / `export`) en lugar del antiguo sistema `require()` de CommonJS.

### B. `scripts` (Los comandos de terminal que ejecutamos con `npm run ...`)

- **`"dev": "vite"`**: Arranca el servidor de desarrollo local con recarga instantánea (HMR) para programar viendo los cambios en vivo.
- **`"build": "vite build"`**: Compila, minifica y empaqueta toda la aplicación en la carpeta `dist/` lista para subir a un servidor real.
- **`"preview": "vite preview"`**: Levanta un servidor local que sirve la carpeta `dist/` ya compilada para probar cómo se comportará la PWA en producción antes de publicarla.

### C. `dependencies` vs. `devDependencies` (Diferencia clave)

- **`dependencies` (Producción)**: Librerías que viajan dentro del código final que descarga el navegador del alumno:
  - `"vue"`: El núcleo de Vue 3 que gestiona la reactividad y el renderizado en el dispositivo del usuario.
- **`devDependencies` (Solo desarrollo)**: Herramientas que solo funcionan en nuestra máquina para compilar y depurar, pero **no** se envían al navegador final:
  - `"vite"`: El empaquetador y servidor de desarrollo.
  - `"@vitejs/plugin-vue"`: Traduce nuestros archivos `.vue` a JavaScript puro.
  - `"vite-plugin-pwa"`: Genera automáticamente el `manifest.webmanifest` y el _Service Worker_ para que BestSpanish sea instalable y funcione sin conexión.
  - `"vite-plugin-vue-devtools"`: Añade la barra de inspección visual de Vue en el navegador durante el desarrollo.

### D. `engines` y el símbolo `^` (Caret)

- **`"engines"`**: Documenta las versiones mínimas de Node.js compatibles con este stack (`22.18+` o `24.12+`).
- **El símbolo `^` (ejemplo: `^3.5.42`)**: Significa _SemVer compatible_. Permite actualizar automáticamente parches de seguridad y mejoras menores (`3.5.43`, `3.6.0`), pero bloquea saltos mayores (`4.0.0`) que puedan romper el código.
