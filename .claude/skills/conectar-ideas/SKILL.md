---
name: conectar-ideas
description: >-
  Ejecuta el prompt CONNECTIONS sobre las fuentes de un tema o libro para extraer las ideas
  base que lo sostienen y cómo se conectan, y archiva el resultado como página en
  Wiki/Conexiones/. Usar cuando el usuario diga "conectá las ideas de", "hacé el CONNECTIONS
  de", "cuáles son las ideas base de", "sintetizá este libro/tema" o similar.
---

# Conectar ideas (CONNECTIONS)

Se usa cuando ya hay varias fuentes ingeridas sobre un mismo libro o tema.

## Pasos

1. Preguntá al usuario qué conjunto de fuentes abarcar (un libro completo, un tema, un rango de
   capítulos). Leé esas páginas de `Wiki/Resúmenes/` y los `Wiki/Conceptos/` que enlazan.
2. Aplicá el prompt de `_prompts/connections.md`: identificá los **5 conceptos centrales** que
   sostienen todo el material y **cómo se conectan**. No resumir, no definir: conectar. Nombrá
   las ideas base.
3. Para cada una de las 5, enlazá con `[[ ]]` la página de concepto correspondiente. Si una
   idea base no tiene página de concepto todavía, creala (plantilla de la regla de wiki).
4. Marcá las tensiones entre fuentes que aparezcan al conectar.

## Archivar

`Wiki/Conexiones/<Tema o libro>.md` con frontmatter:

```yaml
---
tipo: conexion
tema: <libro o tema>
fuentes_abarcadas: <n>
actualizada: YYYY-MM-DD
tags: [conexion]
---
```

Cuerpo: las 5 ideas base, el mapa de cómo se conectan (texto o lista; si ayuda, un diagrama
mermaid simple), y las tensiones abiertas.

Actualizá `index.md` (sección Conexiones) y `log.md`
(`## [YYYY-MM-DD] conexiones | <tema>`). Asegurá que la página tenga enlaces entrantes desde
las páginas de resumen abarcadas.
