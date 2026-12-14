---
globs:
  - "Fuentes/**"
  - "_prompts/**"
---

# Capas de solo lectura

`Fuentes/` y `_prompts/` son inmutables.

- **No** editar, renombrar, mover ni borrar ningún archivo dentro de estas carpetas.
- Claude lee de `Fuentes/` para ingerir y consultar; nunca escribe ahí.
- Si una fuente tiene un error (OCR malo, texto cortado), no la corrijas: avisá al usuario para
  que él reemplace el archivo.
- Agregar fuentes nuevas a `Fuentes/` lo hace el usuario, no Claude.
- `_prompts/` guarda los prompts de referencia y los originales. Si un prompt necesita
  ajustarse, proponé el cambio al usuario y que lo apruebe explícitamente antes de tocarlo.
