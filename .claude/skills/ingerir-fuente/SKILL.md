---
name: ingerir-fuente
description: >-
  Procesa una fuente nueva (capítulo, artículo, PDF, transcripción) que está en Fuentes/ y la
  integra al wiki. Usar cuando el usuario diga "ingerí", "procesá este capítulo", "acabo de
  leer X", "agregá esta fuente" o similar. Ejecuta el peaje cognitivo, el análisis Iceberg +
  Bucles + Palanca, destila conceptos, crea la página de resumen y actualiza index y log.
---

# Ingerir una fuente

## 0. Confirmar la fuente

- Verificá qué archivo de `Fuentes/` se va a procesar. Si hay varios nuevos, ingerí **uno a la
  vez**. Si el usuario no lo dejó en `Fuentes/`, pedirle que lo ponga ahí primero.
- Leé la fuente completa. Si tiene imágenes referenciadas, leé el texto primero y luego mirá
  las imágenes por separado.

## 1. Peaje cognitivo — BLOQUEANTE

Antes de escribir **nada**, decile al usuario:

> Antes de que yo analice nada: escribime en 3 líneas, con tus propias palabras y de memoria,
> cuál te parece el modelo mental central de este capítulo.

Esperá su respuesta. No generes análisis, resúmenes ni páginas hasta tenerla. Si responde con
jerga vacía o copiando la fuente, pedile que lo reformule como si se lo explicara a alguien que
no leyó el libro.

Guardá sus 3 líneas: van literales en la página de resumen bajo `## Mi lectura inicial`.

## 2. Análisis Iceberg

Aplicá el prompt de `_prompts/iceberg.md` sobre la fuente. Los 4 niveles:

1. Hecho / afirmación visible.
2. Patrones que se repiten.
3. **Estructuras (N3)** — reglas, incentivos, sistemas.
4. **Modelos mentales (N4)** — supuestos que lo sostienen.

Indicá qué parte de la fuente respalda cada nivel. Separá cita textual de inferencia.

## 3. Bucles y Palanca

- Aplicá `_prompts/bucles.md`: bucles de refuerzo y de equilibrio, mecanismo paso a paso.
- Aplicá `_prompts/palanca.md`: 3 puntos de apalancamiento. Preguntá al usuario para qué
  contexto suyo quiere el análisis de palanca antes de ejecutarlo.

## 4. Destilar conceptos → `Wiki/Conceptos/`

Para cada estructura (N3) y modelo mental (N4) identificado:

- Si **no existe** nota: creala con la plantilla de `.claude/rules/wiki-paginas.md`. Dejá
  `## En mis palabras` vacía con el recordatorio. Poné `revisar:` a hoy + 1 día.
- Si **ya existe**: editala. Agregá cómo esta fuente trata el concepto en `## Síntesis entre
  fuentes`, subí el contador `fuentes:`, actualizá `actualizada:`. Si esta fuente contradice
  algo ya escrito, anotalo explícito en `## Tensiones y preguntas abiertas`.
- Enlazá cada concepto con `[[ ]]` y asegurá enlace entrante (mínimo desde la página de resumen).

## 5. Página de resumen → `Wiki/Resúmenes/`

Nombre: `<Obra> — <Capítulo>.md` (o título del artículo). Frontmatter `tipo: fuente`. Secciones:

```markdown
## Mi lectura inicial
_(las 3 líneas del usuario, literales)_

## Iceberg
### Hecho visible
### Patrones
### Estructuras (N3)
- [[concepto]] — ...
### Modelos mentales (N4)
- [[concepto]] — ...

## Bucles
## Palanca

## Autoevaluación
_(3–5 preguntas de recuperación activa que el usuario responde de memoria antes de
dar la lectura por cerrada. No incluir las respuestas en esta página.)_
```

## 6. Actualizar `index.md` y `log.md`

- `index.md`: agregá la fuente y todos los conceptos nuevos en su categoría, con una línea cada uno.
- `log.md`: append `## [YYYY-MM-DD] ingesta | <Obra> — <Capítulo>` + 2-3 líneas de qué se tocó.

## 7. Cierre

- Listá al usuario: página de resumen creada, conceptos nuevos, conceptos actualizados,
  contradicciones detectadas.
- Recordale: **responder la `## Autoevaluación` de memoria** y **completar `## En mis
  palabras`** en los conceptos nuevos. El wiki no reemplaza ese paso.
