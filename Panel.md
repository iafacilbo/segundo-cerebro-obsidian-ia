---
tipo: panel
---

# Panel de mando

Requiere el plugin **Dataview** (Ajustes → Plugins de comunidad). Si las consultas aparecen
como bloques de texto, es que Dataview no está activado. Son consultas DQL simples, no hace
falta habilitar JavaScript.

## 🔁 Conceptos que toca revisar hoy

```dataview
TABLE subtipo AS "Tipo", nivel_iceberg AS "Nivel", fuentes AS "Fuentes", revisar AS "Revisar"
FROM "Wiki/Conceptos"
WHERE tipo = "concepto" AND revisar AND revisar <= date(today)
SORT revisar ASC
```

## 📚 Últimas lecturas

```dataview
TABLE autor AS "Autor", obra AS "Obra", fecha_lectura AS "Leído"
FROM "Wiki/Resúmenes"
WHERE tipo = "fuente"
SORT fecha_lectura DESC
LIMIT 10
```

## 🧩 Conceptos con más fuentes (más conectados)

```dataview
TABLE subtipo AS "Tipo", nivel_iceberg AS "Nivel", fuentes AS "Fuentes", actualizada AS "Última edición"
FROM "Wiki/Conceptos"
WHERE tipo = "concepto"
SORT fuentes DESC
LIMIT 15
```

## 🌱 Conceptos que aún no revisaste nunca

```dataview
LIST
FROM "Wiki/Conceptos"
WHERE tipo = "concepto" AND !revisar
```

## 🗣️ Sesiones socráticas recientes

```dataview
TABLE comprension AS "Nivel alcanzado", foco AS "Foco"
FROM "Socratico"
WHERE tipo = "socratico"
SORT file.ctime DESC
LIMIT 5
```
