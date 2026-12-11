---
author: Gutber Gomez
branch: harness-demo-gutberblanco
status: in-progress
---
# Tarea 4.1 — Critique de ProductPage.astro

## Intent
Aplicar 3 hallazgos de `impeccable critique` (16/32, 2026-12-11) a `src/components/ProductPage.astro`,
el componente de las 6 páginas de módulo, y documentar qué se aplicó y qué se descartó en `HARNESS-LOG.md`.

## Scope
- Dentro: contraste + foco visible; cabecera (logo y back link); legibilidad (text-wrap, ancho de párrafo).
- Fuera: cifras sin verificar (omnio 99.99 %, core 100 %) — requieren confirmación de negocio;
  bloque "Cómo encaja" — es rediseño; meta description y footer de `BaseLayout.astro`.

## Checklist
- [x] 1. Contraste: back link ≥ 4.5:1, números de concepto ≥ 4.5:1, `:focus-visible` en enlaces — prueba: `impeccable detect` en /core y /ion sin `low-contrast`.
- [x] 2. Cabecera: logo en su propia línea, encima del back link no; `alt=""` — prueba: captura de /core a 1440 y 390.
- [x] 3. Legibilidad: `text-wrap` en títulos y párrafos, párrafos ≤ ~75ch — prueba: detect sin `line-length` en /ion.
- [x] Build: `npm run build` pasa.
- [x] `rsc risk` y reviewer si tier ≥ 1.
- [x] `HARNESS-LOG.md` escrito.

## Evidence
- 1: detect /core y /ion (1440, 390) sin low-contrast en ProductPage; solo footer (BaseLayout, fuera de alcance). Acentos 7.2–11.6:1 sobre #16161f; --text-secondary 7.02:1.
- 2: capturas 1440/390 de /core: volver → logo → H1 en orden.
- 3: detect sin line-length/straggler/unbalanced-heading en ProductPage (72ch daba ~90 car.; 60ch limpio).
- Build: `npm run build` exit 0.
- rsc risk: tier 1 → 1 reviewer: APPROVE, 0 blockers. Aplicados: DESIGN.md:143 ya no lista el enlace volver como muted; focus de píldoras en --rel-color; regla duplicada eliminada. Build exit 0 tras los cambios.
- Tests / security scan: no executed (el proyecto no tiene).

## Next
Commit en harness-demo-gutberblanco, push a origin, PR 1 (código → altacrest main) y PR 2 (log → rsc/knowledge). Pendiente de confirmación del usuario.
