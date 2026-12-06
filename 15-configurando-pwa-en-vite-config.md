# 15 - Configurando la PWA en `vite.config.js` (`vite-plugin-pwa`)

## 1. ¿Qué convierte una web normal en una PWA real?

Para que Android, iOS y los navegadores de escritorio reconozcan **BestSpanish** como una aplicación instalable y capaz de abrirse sin conexión, hacen falta dos piezas técnicas que **`vite-plugin-pwa`** genera automáticamente al compilar (`npm run build`):

1. **Web App Manifest (`manifest.webmanifest`)**: Archivo JSON que le dice al sistema operativo cómo llamarse, qué icono mostrar en el escritorio del celular, qué color tiene la barra superior y que debe abrirse sin barra de direcciones del navegador.
2. **Service Worker (`sw.js`)**: Un pequeño script en segundo plano gestionado por **Workbox** que guarda en la caché del dispositivo los archivos HTML, CSS, JavaScript y fuentes para que la app cargue al instante y siga funcionando si el alumno entra en el metro o se queda sin datos.

---

## 2. Explicación de cada parámetro configurado en `vite.config.js`

- **`registerType: "autoUpdate"`**: Cuando publiques una actualización con nuevos ejercicios en el servidor, la PWA descarga silenciosamente la nueva versión y actualiza la aplicación del alumno sin que tenga que borrar caché ni reinstalar nada.
- **`includeAssets`**: Indica al _Service Worker_ que incluya también en la caché offline los iconos estáticos guardados en `public/`.
- **`manifest`**:
  - **`name` y `short_name`**: `BestSpanish` es el nombre corto que aparece debajo del icono en la pantalla del teléfono (donde el espacio es limitado).
  - **`theme_color: "#0f766e"` y `background_color: "#f8fafc"`**: Coinciden exactamente con `--color-acento` y `--color-fondo` de `src/assets/main.css` para que la transición entre la pantalla de carga (_splash screen_) y la aplicación sea imperceptible.
  - **`display: "standalone"`**: Oculta la barra de direcciones y botones del navegador; la web se comporta visualmente como una app nativa instalada desde Google Play o App Store.
  - **`start_url: "/"` y `scope: "/"`**: Define la ruta de inicio y el límite de navegación que pertenece a la aplicación.
  - **`icons` (`192x192` y `512x512` + `maskable`)**: Tamaños obligatorios exigidos por Chrome/Android. El atributo `maskable` permite que Android recorte el icono en círculo, cuadrado redondeado o gota según el fabricante del teléfono sin dejar bordes blancos feos.
- **`workbox.globPatterns`**: Define qué extensiones de archivos compilados (`js`, `css`, `html`, `ico`, `png`, `svg`, `woff2`) se guardan automáticamente en la caché local del dispositivo.
