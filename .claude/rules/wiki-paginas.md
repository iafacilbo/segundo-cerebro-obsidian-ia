---
globs:
  - "Wiki/**/*.md"
---

# Convención de páginas del wiki

Aplica a todo archivo dentro de `Wiki/`.

## Frontmatter obligatorio

**Página de resumen de fuente** (`Wiki/Resúmenes/`):

```yaml
---
tipo: fuente
autor: <apellido, nombre>
obra: <título del libro / artículo>
capitulo: <nº o título del capítulo, si aplica>
fecha_lectura: YYYY-MM-DD
tags: [fuente]
---
```

**Página de concepto** (`Wiki/Conceptos/`):

```yaml
---
tipo: concepto
subtipo: modelo-mental        # o: estructura
nivel_iceberg: 4              # 4 = modelo mental · 3 = estructura/regla
fuentes: 1                    # cuántas fuentes distintas alimentan esta nota
creada: YYYY-MM-DD
actualizada: YYYY-MM-DD
revisar: YYYY-MM-DD           # próxima fecha de repaso espaciado
tags: [concepto]
---
```

**Página de tema** (`Wiki/Temas/`) y **de conexión** (`Wiki/Conexiones/`): al menos
`tipo: tema` / `tipo: conexion`, `actualizada: YYYY-MM-DD`, `tags`.

## Reglas de contenido

- Todo concepto mencionado se escribe entre `[[ ]]`, aunque la página destino aún no exista.
- **Ninguna página queda huérfana**: si creás una, agregá al menos un enlace entrante desde
  `index.md`, desde la página de resumen de la fuente, o desde una página de concepto relacionada.
- Las páginas de concepto **conectan** ideas entre fuentes y capítulos. No son definiciones de
  diccionario: cada una dice qué fuentes la tocan y cómo se relacionan o tensionan entre sí.
- Separar siempre lo **citado textualmente** de la fuente de lo que es **inferencia** al
  conectar fuentes. Usar encabezados o etiquetas explícitas (`> cita` vs. `Inferencia:`).
- La sección `## En mis palabras` de una página de concepto es del usuario. **Nunca** la
  completa Claude, ni siquiera con un borrador. Se deja el encabezado y un recordatorio.

## Estructura de una página de concepto

```markdown
## En mis palabras
_(tú — sin trampas. Escribe de memoria antes de leer lo de abajo.)_

## Síntesis entre fuentes
<Claude: cómo tratan este concepto las distintas fuentes, qué añade cada capítulo>

## Tensiones y preguntas abiertas
<contradicciones entre autores, huecos, qué falta investigar>

## Fuentes
- [[Wiki/Resúmenes/...]] — qué aporta
```
