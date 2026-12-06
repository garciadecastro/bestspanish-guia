# 13 - `.gitignore` y `jsconfig.json`: Higiene del Repositorio y Alias de Rutas

## 1. `.gitignore` en `bestspanish/` (Qué no sube nunca a GitHub)

Este archivo protege el repositorio de código fuente para que solo se guarden nuestros archivos reales y configuraciones reproducibles.

### Reglas críticas que incluye:

- **`node_modules`**: Carpeta pesada (cientos de megabytes) con todas las librerías descargadas por `npm`. Nunca se sube a Git; en cualquier computadora se reconstruye ejecutando `npm install` gracias a `package.json` y `package-lock.json`.
- **`dist` y `dist-ssr`**: Carpeta generada automáticamente al ejecutar `npm run build` con el resultado compilado. Es código derivado, no código fuente.
- **`*.local`**: Archivos de variables de entorno locales (`.env.local`) donde guardaremos futuras claves privadas de API sin exponerlas jamás en GitHub.
- **`.vscode/*` con excepción `!.vscode/extensions.json`**: Ignora la configuración personal de tu editor VSCodium, pero permite compartir la lista de extensiones recomendadas del proyecto.
- **`logs`, `*.log` y `*.timestamp-*-*.mjs`**: Archivos temporales de errores de `npm` y compilación interna de Vite.

---

## 2. `jsconfig.json` (El alias `@/` para importaciones limpias)

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "exclude": ["node_modules", "dist"]
}
```

### ¿Para qué sirve este archivo?

- **Sin `jsconfig.json`:** Si un componente profundo en `src/components/ejercicios/verbos/TablaVerbos.vue` quisiera importar un archivo de `src/composables/`, tendría que escribir rutas relativas frágiles como `../../../composables/useAudio.js`. Si mueves el componente de carpeta, la ruta se rompe.
- **Con `jsconfig.json`:** Define el alias **`@/`** apuntando siempre a la raíz de **`./src/`** (en coordinación con `vite.config.js`). Así, desde cualquier profundidad del proyecto escribimos siempre la ruta limpia:
  ```javascript
  import { useAudio } from "@/composables/useAudio.js";
  import BotonBase from "@/components/ui/BotonBase.vue";
  ```
- Además, le indica al autocompletado de VSCodium (IntelliSense) cómo resolver esas rutas y le ordena ignorar `node_modules` y `dist` para que el editor funcione rápido y sin consumir memoria innecesaria.
