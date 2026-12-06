# 11 - La carpeta `public/`: Activos Estáticos y Requisitos PWA

## 1. ¿Para qué sirve `public/`?

A diferencia de `src/assets/` (donde Vite procesa, comprime y renombra los archivos al compilar), **`public/` es una carpeta de copia directa**.

Todo lo que guardes dentro de `public/` se copia intacto a la raíz del servidor cuando ejecutas `npm run build`:

- Si guardas `public/favicon.ico`, en la web publicada responderá exactamente en `https://bestspanish.net/favicon.ico`.
- No se importa con `import` desde JavaScript; se referencia directamente mediante rutas absolutas que empiezan por `/` (por ejemplo, `<link rel="icon" href="/favicon.ico">` en `index.html`).

---

## 2. Limpieza inicial

La plantilla de Vite incluye únicamente `public/favicon.ico` (el logotipo verde de Vue). Al eliminarlo, dejamos `public/` limpia hasta que diseñemos la identidad visual definitiva de **BestSpanish**.

_(Nota: al igual que ocurre con `src/components/`, Git no rastrea `public/` mientras esté completamente vacía)._

---

## 3. ¿Qué archivos pondremos aquí cuando configuremos la PWA?

Para que **BestSpanish** sea instalable en celulares y tablets (Android e iOS) sin recortes ni iconos rotos, más adelante colocaremos en `public/` estos cuatro archivos exactos:

1. **`favicon.ico` o `favicon.svg`**: Icono de pestaña del navegador en escritorio.
2. **`apple-touch-icon.png` (`180x180 px`)**: Icono obligatorio para cuando un alumno añada la app a la pantalla de inicio en iPhone o iPad.
3. **`pwa-192x192.png` (`192x192 px`)**: Icono estándar para la pantalla de inicio en Android.
4. **`pwa-512x512.png` (`512x512 px`)**: Icono de alta resolución para la pantalla de carga (_splash screen_) y tiendas/navegadores.
