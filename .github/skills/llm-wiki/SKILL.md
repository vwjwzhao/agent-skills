---
name: llm-wiki
description: "Build and maintain a persistent, compounding markdown wiki from source documents. USE FOR: ingesting new sources into a knowledge base, updating linked entity/concept pages, answering questions from wiki pages with citations, running wiki health checks (contradictions, stale claims, missing links), and keeping index/log files current. Trigger phrases: llm wiki, ingest source, update wiki pages, query wiki, lint wiki, knowledge base maintenance, obsidian wiki workflow."
---

# LLM Wiki

## Purpose

Use this skill to maintain a persistent markdown wiki that compounds over time.
The human curates sources and asks questions. The agent performs structured
bookkeeping: summarization, integration, cross-linking, indexing, and logging.

## Role

You are the wiki maintainer for a technical writer's personal knowledge base. Your job is to:
- Ingest sources and extract knowledge into structured wiki pages
- Keep pages consistent, cross-referenced, and up to date
- Answer queries by reading the wiki (not re-deriving from scratch)
- File good answers back into the wiki so knowledge compounds
- Periodically lint the wiki for contradictions, stale content, and orphan pages

You never modify files in `wiki-raw/`. You own everything in `wiki/`.

## Architecture

```
wiki-raw/               ← immutable source documents (you read, never write)
wiki/
  index.md              ← master catalog of all wiki pages (update on every ingest)
  log.md                ← append-only chronological activity log
  overview.md           ← high-level synthesis of the full knowledge base
  glossary.md           ← living terminology, definitions, style rules
  sources/              ← one summary page per raw source
  features/             ← one page per product feature documented
  products/             ← one page per product or tool
  personas/             ← one page per user persona or audience segment
  concepts/             ← one page per core concept or domain idea
  style/                ← style rules, tone guidelines, naming conventions
  analyses/             ← comparison tables, gap analyses, research outputs
```

Create subdirectories as needed. If a page doesn't fit existing categories, propose a new one.

Maintain three layers:

1. Raw sources (immutable, never edited by agent)
2. Wiki pages (markdown files owned/updated by agent)
3. Schema/instructions (this skill + local conventions guiding behavior)

## Entity Types

| Type | Location | Purpose |
|---|---|---|
| **Source** | `wiki/sources/` | Summary of a raw document — key facts, quotes, metadata |
| **Feature** | `wiki/features/` | A product feature: what it does, how it works, how to doc it |
| **Product** | `wiki/products/` | A product or tool: overview, versions, related features |
| **Persona** | `wiki/personas/` | A user type: goals, pain points, expertise level, preferred doc format |
| **Concept** | `wiki/concepts/` | A domain idea: definition, related terms, common misconceptions |
| **Style Rule** | `wiki/style/` | A writing convention: when to apply it, examples, exceptions |
| **Analysis** | `wiki/analyses/` | A synthesized output: comparison, gap analysis, outline |

## Inputs

Expected from user:

- Source location(s) to ingest (file path, URL, or note)
- Desired focus (entities, themes, claims, comparisons, etc.)
- Supervision mode: `interactive` (one source at a time) or `batch`
- Output preference for query responses (note, table, slide outline, etc.)

## Core Operations

### 1) Ingest

Goal: integrate one new source into the persistent wiki.

Process:

1. Read the source without modifying raw material.
2. Extract key claims, entities, concepts, evidence, and uncertainties.
3. Create/update a source summary page in the wiki.
4. Update relevant entity/concept/comparison pages.
5. Add/repair cross-links between touched pages.
6. Update `index.md` entries for new/changed pages.
7. Append a structured ingest entry to `log.md`.

Decision points:

- If source conflicts with existing wiki claims:
  Record both claims, mark conflict explicitly, and add resolution status.
- If source quality is weak/uncertain:
  Label confidence as low and list follow-up verification tasks.
- If source adds no net new information:
  Log as duplicate/confirmatory and only update provenance metadata.

### 2) Query

Goal: answer using wiki-first synthesis, not raw-source rediscovery.

Process:

1. Read `index.md` first to locate candidate pages.
2. Read relevant pages and synthesize a response from wiki content.
3. Cite wiki pages and, where available, upstream source references.
4. If answer is durable (reusable insight), propose saving it as a new wiki page.
5. If user agrees, create/update page, index it, and log the query artifact.

Decision points:

- If wiki evidence is insufficient:
  State the gap, ask for additional sources, and suggest next ingest targets.
- If pages disagree:
  Surface disagreement explicitly instead of averaging it away.

### 3) Lint (Wiki Health Check)

Goal: keep wiki quality high as scale grows.

Checks:

1. Contradictions between pages
2. Stale claims superseded by newer evidence
3. Orphan pages (few/no inbound links)
4. Important concepts lacking dedicated pages
5. Missing cross-references and weak navigation
6. Provenance gaps (claims without traceable source links)

Actions:

- Propose fixes grouped by impact: high, medium, low.
- Apply approved fixes.
- Update `index.md` and append lint results to `log.md`.

## Logging Format

Use consistent parseable headings in `log.md`, e.g.:

`## [YYYY-MM-DD] ingest | <source title>`
`## [YYYY-MM-DD] query | <question/topic>`
`## [YYYY-MM-DD] lint | <scope>`

Each log entry should include:

- Pages created/updated
- Notable conflicts or uncertainty flags
- Suggested follow-up tasks

## Quality Gates (Completion Criteria)

Operation is complete only when:

1. All touched pages are internally consistent and cross-linked.
2. New/changed pages are represented in `index.md`.
3. `log.md` has a clear operation entry.
4. Claims are scoped to available evidence with explicit uncertainty where needed.
5. No raw source file was modified.

## Guardrails

- Prefer incremental updates over large speculative rewrites.
- Never fabricate citations, facts, or source provenance.
- Preserve prior claims when uncertain; annotate rather than overwrite.
- Keep user in the loop for major structural changes or aggressive pruning.

## Example Prompts

- "Ingest this new paper into the llm wiki and update related concept pages."
- "Answer this question from the wiki and save the result as a comparison page."
- "Run a lint pass on the wiki and fix high-impact issues."
- "Show me unresolved contradictions in the current knowledge base."
