# 09 - Iniciando `src/assets/` y Estilos Globales Responsivos (`main.css`)

## 1. Diferencia clave en Vite: `src/assets/` vs. `public/`

En un proyecto con Vite existen dos carpetas para guardar archivos estáticos (hojas de estilo, imágenes, fuentes o audios), pero funcionan de manera muy distinta al compilar para producción:

| Característica               | `src/assets/` (Archivos procesados)                                                                                                          | `public/` (Archivos intocables)                                                                                             |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| **Cómo se usan**             | Se importan desde JavaScript o `.vue` (`import './assets/main.css'`).                                                                        | Se referencian por ruta absoluta desde la raíz (`/favicon.ico`).                                                            |
| **Qué hace Vite en `build`** | Los optimiza, comprime CSS/imágenes y les añade un _hash_ único al nombre (`main-B8x9k.css`) para evitar problemas de caché en el navegador. | Los copia tal cual a la raíz del servidor sin tocar ni renombrar nada.                                                      |
| **Qué guardamos aquí**       | Nuestro `main.css` global, logotipos internos de componentes e ilustraciones de la interfaz.                                                 | Iconos obligatorios de la PWA (`favicon.ico`, `apple-touch-icon.png`, `pwa-192x192.png`, `pwa-512x512.png`) y `robots.txt`. |

---

## 2. Limpieza de la carpeta `src/assets/`

La plantilla oficial de Vue trae tres archivos de demostración dentro de `src/assets/`:

1. **`logo.svg`** (eliminado): El logotipo verde de Vue de la pantalla inicial.
2. **`base.css`** (eliminado): Variables de color de Vue (`--vt-c-white`, `--vt-c-indigo`) y reglas base que ya integramos de forma limpia.
3. **`main.css`** (conservado y reescrito): Nuestra única hoja de estilos global, conectada en la primera línea de `src/main.js` mediante `import './assets/main.css'`.

---

## 3. Anatomía de nuestro `src/assets/main.css` (_Mobile-First_ y PWA)

```css
/* 1. Reset moderno y modelo de caja predecible */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* 2. Variables de diseño (fáciles de ajustar y sin fatiga visual) */
:root {
  --color-fondo: #f8fafc;
  --color-superficie: #ffffff;
  --color-texto: #1e293b;
  --color-texto-suave: #475569;
  --color-acento: #0f766e;
  --ancho-maximo: 960px;
}

/* 3. Base fluida para cualquier pantalla (celulares, tablets y escritorio) */
html {
  font-size: 16px;
  -webkit-text-size-adjust: 100%;
  scroll-behavior: smooth;
}

body {
  min-height: 100dvh;
  background-color: var(--color-fondo);
  color: var(--color-texto);
  font-family:
    system-ui,
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    Roboto,
    sans-serif;
  line-height: 1.6;
  /* Respeta los bordes curvos y barras de estado en iPhone/Android (PWA) */
  padding: env(safe-area-inset-top) env(safe-area-inset-right)
    env(safe-area-inset-bottom) env(safe-area-inset-left);
}

/* 4. Contenedor principal de Vue */
#app {
  width: 100%;
  max-width: var(--ancho-maximo);
  min-height: 100dvh;
  margin: 0 auto;
  padding: clamp(1rem, 3vw, 2rem);
  display: flex;
  flex-direction: column;
}

/* 5. Medios fluidos e interacción táctil limpia */
img,
svg,
video {
  display: block;
  max-width: 100%;
  height: auto;
}

button,
input,
select,
textarea {
  font: inherit;
  color: inherit;
}

button {
  cursor: pointer;
  touch-action: manipulation;
}
```

### Decisiones técnicas clave en este CSS

- **`box-sizing: border-box`**: Garantiza que `padding` y `border` nunca agranden el ancho de una caja por encima del `100%`, evitando el desbordamiento horizontal en celulares estrechos.
- **Variables CSS (`--color-*`)**: Centralizan la paleta en `:root`. Si mañana cambiamos un color, se actualiza toda la aplicación desde un único lugar.
- **`min-height: 100dvh`**: Usa _Dynamic Viewport Height_ (`dvh`) en lugar del clásico `vh`, evitando que la barra de direcciones retráctil de Chrome o Safari tape la parte inferior en teléfonos móviles.
- **`env(safe-area-inset-*)`**: Protege el contenido en iPhones y Android con _notch_ o gestos inferiores cuando la aplicación se instala como PWA a pantalla completa.
- **`clamp(1rem, 3vw, 2rem)`**: Calcula un margen interior fluido que se adapta solo desde celulares pequeños (`1rem`) hasta tablets y monitores (`2rem`) sin necesitar múltiples `@media queries`.
- **`touch-action: manipulation`**: Elimina el retraso táctil de 300 ms al pulsar botones en navegadores móviles.
