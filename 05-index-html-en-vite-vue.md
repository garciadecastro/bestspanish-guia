# 05 - Función de `index.html` en Vite y Vue 3

## 1. El punto de entrada real en Vite

A diferencia de otras herramientas antiguas donde `index.html` era un archivo secundario escondido en `public/`, en **Vite** `index.html` vive en la **raíz del proyecto** y es el verdadero punto de entrada de la aplicación.

Cuando abres la aplicación en el navegador, Vite sirve primero este archivo y desde él arranca toda la cadena de JavaScript.

## 2. Anatomía línea por línea de nuestro `index.html`

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>BestSpanish</title>
    <meta
      name="description"
      content="Plataforma interactiva para aprender español"
    />
    <meta name="theme-color" content="#1e293b" />
    <link rel="icon" href="/favicon.ico" />
    <link rel="apple-touch-icon" href="/apple-touch-icon.png" />
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

### Etiquetas clave dentro de `<head>`

- `<html lang="es">`: Indica a navegadores, lectores de pantalla y buscadores que el idioma principal de la aplicación es el español.
- `<meta name="viewport" ...>`: Obligatorio para diseño responsivo; evita que los teléfonos móviles reduzcan la página como si fuera una pantalla de escritorio.
- `<title>` y `<meta name="description">`: Definen el nombre de la pestaña del navegador y la descripción para SEO y enlaces compartidos.
- `<meta name="theme-color" content="#1e293b">`: Pinta la barra superior del navegador móvil y el marco de la ventana cuando la PWA se instala en Android/iOS.
- `<link rel="icon">` y `<link rel="apple-touch-icon">`: Definen el favicon de pestaña y el icono de pantalla de inicio en dispositivos Apple. (Nota: en producción, `vite-plugin-pwa` inyectará aquí automáticamente `<link rel="manifest" href="/manifest.webmanifest">`).

### El puente hacia Vue dentro de `<body>`

Estas dos líneas son el corazón de la conexión entre HTML estático y Vue 3:

1. **`<div id="app"></div>`**: Es el contenedor vacío ("el escenario"). Inicialmente no tiene texto; Vue lo tomará como punto de montaje para dibujar dentro toda la interfaz dinámica.
2. **`<script type="module" src="/src/main.js"></script>`**: Carga el archivo principal de JavaScript como un módulo nativo moderno (`type="module"`), que es lo que permite a Vite trabajar sin empaquetar todo en desarrollo y cargar cada archivo al instante.

## 3. ¿Por qué al editar `index.html` no cambió el contenido de la pantalla?

Porque `index.html` es únicamente el **marco exterior** (pestaña, metadatos, iconos y contenedor `#app`). Todo lo que se dibuja dentro de `<div id="app">` pertenece a Vue (arrancando desde `src/main.js` hacia `src/App.vue`).
