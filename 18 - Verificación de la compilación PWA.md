---
titulo: "18 - Verificación de la compilación PWA"
fecha: 2026-11-13
tags: [bestspanish, pwa, vite, build]
---

# 18 · Verificación de la compilación PWA

## Objetivo

Auditar que el esqueleto limpio de BestSpanish compila a producción y que
`vite-plugin-pwa` genera correctamente el manifiesto y el Service Worker,
antes de escribir cualquier código de aplicación.

## Por qué antes de programar

- `npm run dev` no sirve para auditar PWA: el Service Worker y el manifest
  solo se generan y comportan en el build de producción.
- Descubrir un error de configuración con un esqueleto vacío es trivial;
  con veinte componentes escritos, costoso.
- Fija una **línea base** documentada: si algo se rompe mañana, sabemos que
  el cambio responsable es posterior a este commit.

## El comando

```bash
cd ~/trabajo/dev/bestspanish/bestspanish && npm run build