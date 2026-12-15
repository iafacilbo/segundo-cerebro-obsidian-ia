🇺🇸 [English](README.md) | 🇪🇸 Español

# Segundo cerebro con IA: Obsidian + patrón LLM Wiki

> *EN: An Obsidian vault template where Claude Code maintains a personal knowledge wiki (Karpathy's "LLM Wiki" pattern) adapted for active reading with the Iceberg model, spaced repetition and Socratic self-testing.*

**Una bóveda de Obsidian en la que la IA hace el trabajo pesado (resumir, conectar, archivar, mantener) mientras la persona conserva el esfuerzo que fija el aprendizaje: explicar con sus propias palabras.**

![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white) ![Dataview](https://img.shields.io/badge/Dataview-4B5563?style=flat-square) ![Licencia MIT](https://img.shields.io/badge/Licencia%20MIT-yellow?style=flat-square)

---

## Problema

Leer mucho no es aprender mucho. Las notas tradicionales se acumulan sin conexiones, y delegar el resumen a la IA elimina justamente el esfuerzo cognitivo que hace que el conocimiento quede en la memoria.

## Solución

Una bóveda con **3 capas** y **5 skills de agente**, inspirada en el patrón *LLM Wiki* de Andrej Karpathy y adaptada a la lectura activa con el **Modelo del Iceberg** (evento → patrón → estructura → modelo mental):

- **`Fuentes/`** — capa cruda e inmutable (capítulos, artículos, transcripciones). La IA lee, nunca escribe.
- **`Wiki/`** — la escribe la IA: `Resúmenes/`, `Conceptos/`, `Temas/`, `Conexiones/`.
- **`CLAUDE.md`** — el esquema: estructura y flujos.

**Peaje cognitivo (bloqueante):** antes de analizar una fuente nueva, la IA se detiene y pide 3 líneas con las palabras del usuario sobre la idea central. La sección `## En mis palabras` de cada concepto es solo del usuario: la IA nunca la completa.

| Skill | Operación |
|---|---|
| `ingerir-fuente` | Procesa una fuente nueva: resumen con Iceberg, conceptos, índice y bitácora |
| `conectar-ideas` | Cruza ideas de varias fuentes sobre un tema |
| `repasar` | Repaso espaciado de conceptos según su fecha `revisar` |
| `interrogacion-socratica` | Examen socrático para detectar huecos de comprensión |
| `lint-wiki` | Chequeo de salud: páginas huérfanas, frontmatter, enlaces rotos |

## Arquitectura

```mermaid
flowchart LR
    U["Usuario<br/>cura fuentes y pregunta"] -->|"3 líneas propias<br/>(peaje cognitivo)"| I["skill ingerir-fuente"]
    F["Fuentes/<br/>(inmutable)"] --> I
    I --> R["Wiki/Resúmenes"]
    I --> C["Wiki/Conceptos"]
    C --> CX["skill conectar-ideas"] --> X["Wiki/Conexiones y Temas"]
    C --> RP["skill repasar"]
    C --> SO["skill interrogacion-socratica"]
    I --> IDX["index.md + log.md"]
    L["skill lint-wiki"] -.revisa.-> C
    P["Panel.md (Dataview)"] -.consulta.-> C
```

## Capturas

El repositorio incluye una bóveda de demostración con páginas de ejemplo genéricas (`Wiki/`, `Fuentes/`, `index.md`, `log.md`) para ver el formato del frontmatter, los enlaces `[[ ]]` y la separación entre cita textual e inferencia. Ábrelo como bóveda en Obsidian para ver el grafo.

## Resultados

- Uso personal sostenido desde septiembre de 2026: más de 30 fuentes ingeridas y más de 130 páginas de concepto conectadas (la bóveda personal no se publica; aquí está solo el sistema).
- El mismo enfoque de "la IA asiste, la persona decide" alimentó el módulo de posgrado sobre IA en educación.

## Mi rol

Diseño del sistema: adaptación del patrón LLM Wiki, reglas de páginas, peaje cognitivo y las 5 skills.

## Cómo ejecutarlo

1. Clona el repositorio y ábrelo como bóveda en [Obsidian](https://obsidian.md) (instala el plugin comunitario **Dataview** para `Panel.md`).
2. Abre [Claude Code](https://docs.anthropic.com/claude-code) en la carpeta.
3. Coloca una fuente en `Fuentes/` y pide: *"ingiere esta fuente"*.

## Autor

**Ivan Fabricio Pedraza Araujo** — IA aplicada a educación y automatización · [IA FACIL BOLIVIA](https://github.com/iafacilbo) · Docente de posgrado UCB.

Licencia: [MIT](LICENSE).
