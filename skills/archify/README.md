# Archify

## ¿Qué hace el skill?

**Archify** (`v3.4`) convierte descripciones en lenguaje natural, sintaxis Mermaid o repositorios de código fuente reales en **diagramas técnicos interactivos y autocontenidos en HTML/SVG** (sin dependencias externas en la salida final). Soporta 10 tipos nativos de diagramas: `architecture`, `workflow`, `sequence`, `dataflow`, `lifecycle`, `erd`, `class`, `tree`, `timeline` y `waterfall`, además de análisis de acoplamiento local (`code-analysis`), `explainer` de una página y `story` animado/reproducible.

## ¿Cómo lo hace?

1. **Relevamiento / Evidencia (`draft` / `investigation/`):** Inspecciona el repositorio local (excluyendo `.env`, claves privadas y credenciales) para recopilar nodos, rutas, modelos y flujos reales con citas de archivo y línea.
2. **Especificación JSON-IR tipada (`schemas/*.schema.json`):** Estructura componentes, agrupaciones, roles semánticos, conexiones, tarjetas explicativas y metadatos según el esquema del tipo de diagrama elegido.
3. **Compilación local determinista (`renderers/` + `assets/template.html`):** Enruta aristas evitando colisiones, calcula geometrías/carriles y compila un archivo HTML único con SVG inline, temas claro/oscuro, zoom, paneo, foco de pasaporte semántico y exportación a SVG/PNG/WebM.
4. **Compuerta de calidad (`finalize`):** Ejecuta validación de esquema, entrega atómica y verificación en navegador real (`visual-check`) antes de dar por terminado el artefacto.

## Referencia a la fuente

- **Repositorio oficial:** [https://github.com/tt-a1i/archify](https://github.com/tt-a1i/archify)
- **Autor:** `tt-a1i`
- **Licencia:** Apache-2.0 (con fuentes y utilidades bajo sus respectivas licencias en `NOTICE` y `THIRD_PARTY_NOTICES.md`).

## Triggers

- Visualizar arquitectura de un repositorio o sistema (`architecture`, `code-analysis`).
- Generar diagramas de flujo (`workflow`), secuencia (`sequence`), datos (`dataflow`), estados (`lifecycle`), entidad-relación (`erd`), clases (`class`), árbol (`tree`), línea temporal (`timeline`) o cascada (`waterfall`).
- Convertir o mejorar diagramas Mermaid existentes hacia HTML/SVG interactivo offline.
- Crear páginas explicativas (`explainer`) o recorridos guiados (`story`).

## Archivos del skill

- `SKILL.md`: Instrucciones principales, router de tipos y flujo de compilación/entrega.
- `bin/`: CLI principal (`archify.mjs`), `finalize.mjs`, `export-svg.mjs`, `preview.mjs` y `visual-check*.mjs`.
- `renderers/`: Motores de layout y renderizado SVG por tipo de diagrama.
- `schemas/`: Esquemas JSON (`*.schema.json`) de validación estricta.
- `assets/template.html`: Plantilla HTML autocontenida del visor interactivo.
- `references/`, `examples/`, `explainer/`, `story/`, `modules/code-analysis/`: Guías, ejemplos y módulos complementarios.
