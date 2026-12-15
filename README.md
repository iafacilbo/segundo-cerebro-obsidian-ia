🇺🇸 English | 🇪🇸 [Español](README.es.md)

# Second Brain with AI: Obsidian + the LLM Wiki Pattern

> An Obsidian vault template where Claude Code maintains a personal knowledge wiki (Karpathy's "LLM Wiki" pattern) adapted for active reading with the Iceberg model, spaced repetition and Socratic self-testing.

**An Obsidian vault in which the AI does the heavy lifting (summarizing, connecting, filing, maintaining) while the person keeps the effort that makes learning stick: explaining things in their own words.**

![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white) ![Dataview](https://img.shields.io/badge/Dataview-4B5563?style=flat-square) ![MIT License](https://img.shields.io/badge/MIT%20License-yellow?style=flat-square)

---

## Problem

Reading a lot is not the same as learning a lot. Traditional notes pile up without connections, and delegating the summary to AI removes precisely the cognitive effort that makes knowledge stay in memory.

## Solution

A vault with **3 layers** and **5 agent skills**, inspired by Andrej Karpathy's *LLM Wiki* pattern and adapted for active reading with the **Iceberg Model** (event → pattern → structure → mental model):

- **`Fuentes/`** (Sources) — raw, immutable layer (chapters, articles, transcripts). The AI reads, never writes.
- **`Wiki/`** — written by the AI: `Resúmenes/` (summaries), `Conceptos/` (concepts), `Temas/` (topics), `Conexiones/` (connections).
- **`CLAUDE.md`** — the schema: structure and workflows.

**Cognitive toll (blocking):** before analyzing a new source, the AI stops and asks for 3 lines in the user's own words about the central idea. The `## En mis palabras` ("In my own words") section of each concept belongs to the user alone: the AI never fills it in.

| Skill | Operation |
|---|---|
| `ingerir-fuente` | Processes a new source: Iceberg summary, concepts, index and log |
| `conectar-ideas` | Cross-links ideas from several sources on a topic |
| `repasar` | Spaced repetition of concepts according to their `revisar` date |
| `interrogacion-socratica` | Socratic quiz to detect gaps in understanding |
| `lint-wiki` | Health check: orphan pages, frontmatter, broken links |

## Architecture

```mermaid
flowchart LR
    U["User<br/>curates sources and asks"] -->|"3 lines of their own<br/>(cognitive toll)"| I["skill ingerir-fuente"]
    F["Fuentes/<br/>(immutable)"] --> I
    I --> R["Wiki/Resúmenes"]
    I --> C["Wiki/Conceptos"]
    C --> CX["skill conectar-ideas"] --> X["Wiki/Conexiones y Temas"]
    C --> RP["skill repasar"]
    C --> SO["skill interrogacion-socratica"]
    I --> IDX["index.md + log.md"]
    L["skill lint-wiki"] -.checks.-> C
    P["Panel.md (Dataview)"] -.queries.-> C
```

## Screenshots

The repository includes a demo vault with generic sample pages (`Wiki/`, `Fuentes/`, `index.md`, `log.md`) so you can see the frontmatter format, the `[[ ]]` links and the separation between verbatim quote and inference. Open it as a vault in Obsidian to see the graph.

## Results

- Sustained personal use since September 2026: more than 30 sources ingested and more than 130 connected concept pages (the personal vault is not published; only the system is here).
- The same "AI assists, the person decides" approach fed the postgraduate module on AI in education.

## My role

System design: adaptation of the LLM Wiki pattern, page rules, the cognitive toll and the 5 skills.

## How to run it

1. Clone the repository and open it as a vault in [Obsidian](https://obsidian.md) (install the **Dataview** community plugin for `Panel.md`).
2. Open [Claude Code](https://docs.anthropic.com/claude-code) in the folder.
3. Put a source in `Fuentes/` and ask: *"ingest this source"*.

> **Note:** the skills and wiki pages are written in Spanish.

## Author

**Ivan Fabricio Pedraza Araujo** — Applied AI for education and automation · [IA FACIL BOLIVIA](https://github.com/iafacilbo) · UCB postgraduate lecturer.

License: [MIT](LICENSE).
