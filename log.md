---
tipo: log
---

# Bitácora

Registro cronológico append-only. Cada entrada empieza con un prefijo consistente para poder filtrar con herramientas unix: `grep "^## \[" log.md | tail -5`.

Formato:
- `## [YYYY-MM-DD] ingesta | Título de la fuente`
- `## [YYYY-MM-DD] conexiones | Tema`
- `## [YYYY-MM-DD] socratico | Foco de la sesión`
- `## [YYYY-MM-DD] lint | Resumen de hallazgos`

---

## [2026-12-14] setup | Bóveda de demostración con el patrón LLM Wiki + Modelo del Iceberg

## [2026-12-14] ingesta | Ejemplo — Patrones de diseño agéntico
- Página de resumen creada con Iceberg (4 niveles).
- 2 conceptos nuevos: [[Reflection — el modelo critica su propio borrador]], [[El proceso disciplinado vence al tamaño del modelo]].
- Pendiente del usuario: completar `## En mis palabras` en los 2 conceptos.
