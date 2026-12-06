# 14 - `README.md`: La Carta de Presentación del Repositorio

## 1. ¿Por qué corregir el `README.md` inicial?

Cuando creamos el proyecto dentro de la carpeta actual usando `npm create vue@latest .`, Vite tomó el punto (`.`) como título principal (`# .`) y rellenó el archivo con instrucciones genéricas de instalación de VS Code y extensiones de navegador.

En cualquier proyecto profesional en GitHub, `README.md` es la portada pública del repositorio: cualquier desarrollador (o tú mismo dentro de un año) debe entender en 30 segundos qué hace la aplicación, qué tecnologías utiliza, cómo está organizada y cómo se arranca.

## 2. Qué dejamos documentado en `bestspanish/README.md`

1. **Propósito del proyecto:** PWA educativa de español (ELE / DELE / SIELE) _mobile-first_.
2. **Stack y reglas de arquitectura:** Vue 3 con `<script setup>`, Vite y `vite-plugin-pwa`.
3. **Mapa de carpetas:** Estructura real y limpia tras eliminar los ejemplos de la plantilla.
4. **Comandos operativos:** `npm install`, `npm run dev`, `npm run build` y `npm run preview`.
5. **Enlace conceptual a la guía:** Referencia al repositorio hermano `bestspanish-guia` donde vive toda la documentación pedagógica.
