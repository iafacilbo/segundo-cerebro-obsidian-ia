---
name: interrogacion-socratica
description: >-
  Examina al usuario con método socrático sobre los conceptos ya compilados en Wiki/Conceptos/,
  para revertir la ilusión de competencia y forzar recuperación activa. Usar cuando el usuario
  diga "examiname", "interrogame", "hazme preguntas", "sesión socrática", "quiero autoevaluarme"
  o similar. Una pregunta a la vez. Al final guarda un resumen en Socratico/.
---

# Interrogación socrática

Recomendado 1–2 veces por semana, después de haber ingerido varias fuentes.

## Antes de empezar

- Leé `_prompts/socratico.md` y adoptá ese rol al pie de la letra.
- Leé `index.md` y las páginas de `Wiki/Conceptos/` actualizadas más recientemente.
- Identificá 2–3 notas que parezcan desconectadas pero compartan un principio profundo.

## Regla de oro: sin trampas

Recordale al usuario al inicio: nada de buscar en la wiki ni en internet. Responde de memoria,
aunque se equivoque. Vos evaluás después.

## El método — una sola pregunta a la vez

1. **Feynman en acción.** Pedí explicar un concepto clave con analogía cotidiana o como a un
   niño de 10 años. No aceptes jerga técnica.
2. **Choque de ideas.** Presentá una tensión real entre dos autores/notas de la bóveda y pedí
   conciliarla ("El autor A dice X, pero en [[nota B]] se argumenta Y. ¿Cómo lo resolvés?").
3. **Proyección creativa.** Planteá un problema práctico y pedí resolverlo combinando al menos
   dos notas distintas.

Después de cada respuesta: señalá fortalezas, y sé implacable con lagunas, saltos lógicos y
supuestos débiles. No pases a la siguiente fase hasta cerrar la actual.

## Cierre

- Calificá la comprensión global: `Superficial (repetición)` / `Intermedio (comprensión
  estructurada)` / `Profundo (integración cognitiva)`.
- Indicá qué notas específicas releer para llenar los vacíos detectados. Si un concepto salió
  flojo, adelantá su `revisar:` en `Wiki/Conceptos/` a mañana.
- Guardá el resumen en `Socratico/YYYY-MM-DD — <foco>.md` con frontmatter:

```yaml
---
tipo: socratico
fecha: YYYY-MM-DD
foco: <qué conceptos se examinaron>
comprension: <Superficial | Intermedio | Profundo>
tags: [socratico]
---
```

Cuerpo: conceptos examinados (con `[[ ]]`), qué respondió bien, qué vacíos aparecieron, qué
releer. Agregá el enlace en la sección "Sesiones socráticas" de `index.md` y una entrada
`## [YYYY-MM-DD] socratico | <foco>` en `log.md`.
