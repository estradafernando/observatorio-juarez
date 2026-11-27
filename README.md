# Observatorio Juárez

Calendario mensual de guías de observación astronómica y astrofotografía para Ciudad Juárez, Chihuahua, México.

## Sitio

Una vez habilitado **Settings → Pages → Deploy from a branch → main → /(root)**, el sitio estará disponible en:

https://estradafernando.github.io/observatorio-juarez/

## Guías disponibles

- 2026-11-27 — Saturno, Luna y Júpiter.
- 2026-11-28 — Saturno, Pléyades y Luna.

## Agregar una guía

1. Crear `guias/AAAA/MM/DD.json` siguiendo el formato de las guías existentes.
2. Agregar su entrada resumida a `guias/index.json`.
3. Hacer commit en `main`. GitHub Pages actualiza la web automáticamente si está habilitado.

El calendario navega por cualquier mes y solo marca fechas presentes en `guias/index.json`.

## Actualizaciones semanales

La tarea de ChatGPT «Weekend Stargazing Guide» es independiente de GitHub Pages. **No hay integración automática de publicación configurada todavía.** Para automatizarla se necesitará un flujo adicional que escriba los JSON en el repositorio. No se deben publicar pronósticos inventados ni confundir previsiones con observaciones medidas.

## Tecnología

HTML, CSS, JavaScript sin dependencias y archivos JSON estáticos. No requiere servidor ni base de datos.
