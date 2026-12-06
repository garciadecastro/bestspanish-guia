# 16 - Sincronización de `index.html` con la Configuración PWA y CSS

## 1. ¿Por qué volvimos a ajustar `index.html`?

Al configurar `vite-plugin-pwa` en `vite.config.js` y los estilos _mobile-first_ en `src/assets/main.css`, detectamos tres detalles que debían estar sincronizados entre `index.html` y el resto del proyecto para evitar inconsistencias visuales en dispositivos móviles:

1. **Coherencia de `theme-color` (`#0f766e`):**
   - En la nota 05 habíamos puesto `#1e293b` (gris oscuro). Al definir `--color-acento: #0f766e` en `main.css` y `theme_color: "#0f766e"` en `vite.config.js`, igualamos también el `<meta name="theme-color">` de `index.html`.
   - **Efecto práctico:** Antes de que se cargue el manifiesto o en navegadores como Safari iOS (que priorizan la etiqueta `<meta>` del HTML), la barra superior del teléfono ya muestra el verde azulado oficial de **BestSpanish** sin cambios bruscos de color.
2. **`viewport-fit=cover` en móviles con pantalla completa:**
   - En `src/assets/main.css` usamos `env(safe-area-inset-top)` y `env(safe-area-inset-bottom)` para respetar el _notch_ y la barra de gestos inferior.
   - Los navegadores móviles (especialmente Safari en iPhone/iPad) **ignoran** `env(safe-area-inset-*)` a menos que `index.html` declare explícitamente `viewport-fit=cover` dentro de `<meta name="viewport">`.
3. **Enlaces preparados para `public/`:**
   - `<link rel="icon" href="/favicon.ico" />` y `<link rel="apple-touch-icon" href="/apple-touch-icon.png" />` quedan apuntando exactamente a los archivos estáticos que colocaremos en `public/`.
