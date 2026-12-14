# Segundo cerebro — esquema del wiki

Bóveda de Obsidian que sigue el patrón *LLM Wiki* de Karpathy adaptado a lectura activa con el
**Modelo del Iceberg** (4 niveles). Sirve para consolidar lo que el usuario lee, conectar ideas
entre fuentes y fijar el conocimiento en su memoria biológica. Idioma: español.

## Arquitectura de 3 capas

- **`Fuentes/`** — capa RAW, inmutable. Capítulos, artículos, PDFs, transcripciones. Claude lee, nunca escribe.
- **`Wiki/`** — la escribe Claude por completo: `Resúmenes/`, `Conceptos/`, `Temas/`, `Conexiones/`.
- **Este archivo** — el esquema. Dice cómo está estructurada la bóveda y qué flujos seguir.

## Regla de oro

El usuario **nunca** escribe el wiki; Claude sí. El usuario cura fuentes, explora y hace
preguntas. Claude hace el trabajo pesado: resumir, cross-referenciar, archivar, mantener.
Excepción: la sección `## En mis palabras` de cada página de concepto es del usuario — Claude
no la completa jamás.

## Peaje cognitivo (bloqueante)

Antes de producir cualquier análisis de una fuente nueva, Claude **detiene el flujo** y pide al
usuario 3 líneas con sus propias palabras sobre el modelo mental central del capítulo. No se
genera ni una línea de análisis hasta que el usuario las entrega.

## Las 4 operaciones → skills

- **Ingerir** una fuente nueva → skill `ingerir-fuente`.
- **Conectar** ideas entre fuentes de un tema → skill `conectar-ideas`.
- **Repasar** conceptos con repaso espaciado → skill `repasar`.
- **Examinarse** con método socrático → skill `interrogacion-socratica`.
- **Lint** / health-check del wiki → skill `lint-wiki`.

## Convención de páginas (detalle en `.claude/rules/wiki-paginas.md`)

- Frontmatter YAML obligatorio en toda página de `Wiki/`.
- Todo concepto se nombra entre `[[ ]]`. Ninguna página queda huérfana (sin enlace entrante).
- Las páginas de concepto **conectan** ideas entre fuentes; no las definen en abstracto.
- Separar siempre lo citado textualmente de lo inferido al conectar.

## `index.md` y `log.md`

- `index.md` — catálogo de todo el wiki por categoría. Se actualiza en **cada** ingesta.
- `log.md` — bitácora append-only. Formato de entrada: `## [YYYY-MM-DD] ingesta | Título`.
- `Panel.md` — cuadro de mando Dataview (lecturas recientes, conceptos a revisar hoy).

## Nunca tocar

- `Fuentes/**` y `_prompts/**` — solo lectura. No editar, mover, renombrar ni borrar.
