---
name: lint-wiki
description: >-
  Health-check del wiki: busca contradicciones entre páginas, afirmaciones obsoletas, páginas
  huérfanas, conceptos mencionados sin página propia, enlaces faltantes y huecos de información.
  Usar cuando el usuario diga "lint", "revisá el wiki", "chequeá la salud de la bóveda",
  "auditá las notas" o similar. Periódico, cada varias ingestas.
---

# Lint del wiki

Recorré `index.md`, `Wiki/**` y `log.md`. Reportá (no corrijas sin aprobación) hallazgos en
estas categorías:

1. **Contradicciones** — dos páginas afirman cosas incompatibles sin que la tensión esté anotada.
2. **Afirmaciones obsoletas** — una fuente más nueva supera o matiza algo escrito antes y no se
   actualizó.
3. **Huérfanas** — páginas de `Wiki/` sin ningún enlace entrante.
4. **Conceptos sin página** — modelos mentales o estructuras nombrados en varias páginas de
   resumen que todavía no tienen nota propia en `Wiki/Conceptos/`.
5. **Enlaces faltantes** — páginas que deberían citarse entre sí y no lo hacen.
6. **Huecos** — preguntas abiertas recurrentes que se resolverían con una búsqueda web o una
   fuente nueva. Proponé qué buscar o qué leer.
7. **Frontmatter incompleto** — páginas que no cumplen `.claude/rules/wiki-paginas.md`.
8. **`index.md` desincronizado** — páginas que existen y no están catalogadas, o entradas del
   índice que apuntan a páginas inexistentes.

## Salida

Presentá los hallazgos agrupados por categoría, cada uno con el enlace a la página y una acción
concreta sugerida. Preguntá al usuario cuáles querés que aplique. Después de aplicar los
aprobados, entrada en `log.md`: `## [YYYY-MM-DD] lint | <resumen>`.
