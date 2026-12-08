# 17 - Generación de los Iconos Base PWA en `public/`

## 1. ¿Por qué son obligatorios estos 4 archivos antes de compilar?
Tanto `index.html` como el manifiesto generado por `vite-plugin-pwa` en `vite.config.js` declaran cuatro rutas de iconos estáticos en la raíz del servidor (`/`):

| Archivo en `public/` | Dimensiones | Función específica |
| :--- | :--- | :--- |
| **`favicon.ico`** | `32x32 px` | Pestaña del navegador en escritorio y marcadores. |
| **`apple-touch-icon.png`** | `180x180 px` | Icono de pantalla de inicio en iOS / iPadOS (Safari ignora el manifiesto y exige este archivo). |
| **`pwa-192x192.png`** | `192x192 px` | Icono estándar de instalación en Android y Chrome. |
| **`pwa-512x512.png`** | `512x512 px` | Pantalla de carga (*splash screen*) y recorte adaptativo (`purpose: "any maskable"`). |

Si cualquiera de estos archivos falta en `public/`:
* El navegador registra errores `404 Not Found` en consola.
* Chrome y Android bloquean el aviso de **"Instalar aplicación"** al no encontrar los iconos declarados en `manifest.webmanifest`.

## 2. Iconos base de marcador de posición (*Placeholder*)
Generamos inicialmente los cuatro archivos con el color corporativo oficial (`#0f766e`, RGB `15, 118, 110`) y sus resoluciones exactas. Más adelante, cuando diseñemos el isotipo definitivo de **BestSpanish**, bastará con sobrescribir estos mismos cuatro archivos manteniendo sus nombres y medidas exactas sin tocar ni una sola línea de código.