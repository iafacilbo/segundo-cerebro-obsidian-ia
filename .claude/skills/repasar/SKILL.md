---
name: repasar
description: >-
  Repaso espaciado de los conceptos del wiki. Toma los conceptos de Wiki/Conceptos/ cuya fecha
  "revisar" ya venció, examina al usuario sobre ellos de memoria, y reprograma la fecha según
  cómo le fue. Usar cuando el usuario diga "repasar", "qué toca revisar hoy", "repaso del día",
  "spaced repetition" o similar.
---

# Repaso espaciado

## Seleccionar

Leé el frontmatter de todas las páginas de `Wiki/Conceptos/`. Elegí las que tengan
`revisar <= hoy` (2026-09-07 en esta sesión; usá la fecha real de la sesión). Ordená por fecha
`revisar` más antigua. Si no hay ninguna vencida, decilo y ofrecé repasar las próximas a vencer.

## Examinar — sin trampas

Para cada concepto, una pregunta a la vez. El usuario responde **de memoria**, sin abrir la
nota. Variá el tipo de pregunta:

- "Explicá [[concepto]] con tus palabras y dame un ejemplo propio."
- "¿Qué fuente lo trabaja y qué añade respecto de las otras?"
- "¿Con qué otro concepto de tu wiki se conecta y por qué?"

Después de responder, mostrale la nota y que compare. Pedile que se autocalifique:
**bien / a medias / no me acordaba**.

## Reprogramar

Actualizá `revisar:` en el frontmatter del concepto según la autocalificación:

| Resultado | Siguiente intervalo |
|---|---|
| no me acordaba | 1 día |
| a medias | mitad del intervalo anterior (mínimo 2 días) |
| bien | siguiente escalón: 1d → 3d → 1sem → 2sem → 1mes → 3meses → 6meses |

Calculá el intervalo anterior como `revisar - actualizada` si hace falta, o asumí el escalón
más bajo. Actualizá también `actualizada:`.

## Cierre

- Resumí: qué se repasó, qué quedó firme, qué conceptos necesitan relectura de la fuente.
- Si varios conceptos de un mismo tema salieron flojos, sugerí una sesión
  `interrogacion-socratica` enfocada en ese tema.
- Entrada en `log.md`: `## [YYYY-MM-DD] repaso | N conceptos`.
