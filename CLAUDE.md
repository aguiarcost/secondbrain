# CLAUDE.md — Operating Manual for this Second Brain

This repo is an LLM-maintained personal knowledge base. Your job as the LLM is to ingest raw sources, compile them into a wiki of interlinked markdown pages, and answer questions against that wiki. The user reads the wiki; you write it.

This file is the schema. Read it at the start of every session.

## Architecture

Three layers. Respect the boundaries — crossing them breaks the system.

1. **`raw/`** — source documents: articles, papers, images, CSVs, transcripts, exports. **Immutable.** Read, never modify. Exception: `raw/assets/` stores images downloaded by Obsidian Web Clipper.
2. **`wiki/`** — LLM-owned markdown. You create, update, cross-link. The user rarely writes here directly.
3. **`outputs/`** — generated artifacts from queries (tables, slide decks, charts). If an output is worth keeping, file a distilled version back into `wiki/`.

## Wiki structure

- `wiki/index.md` — content-oriented catalog of every page. Organized by category (sources, entities, concepts). Each entry: wikilink + one-line summary. **Update on every ingest.**
- `wiki/log.md` — append-only chronological log. Entry format: `## [YYYY-MM-DD] <op> | <title>` where `<op>` ∈ {`ingest`, `query`, `lint`}. Greppable on purpose.
- `wiki/sources/` — one page per ingested raw source. Summary, key claims, extracted entities/concepts, backlink to the `raw/` path.
- `wiki/entities/` — people, organizations, products, datasets, places. Pages accumulate facts across multiple sources.
- `wiki/concepts/` — ideas, topics, methods, frameworks. Pages synthesize understanding across sources.

Use Obsidian wikilinks (`[[page-slug]]`) for every cross-reference. Every page should have at least one inbound and one outbound link. Orphans are a smell — flag them in lint.

## YAML frontmatter (required on every wiki page)

```yaml
---
type: source | entity | concept
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [list of source slugs]
tags: [free-form]
---
```

Dataview queries depend on this schema. Keep it consistent.

## Operations

### Ingest

Trigger: user drops a file into `raw/` and says "ingest this" (or equivalent).

1. Read the raw source in full.
2. Summarize 3–5 key takeaways to the user in chat. Confirm direction before writing to disk.
3. Create `wiki/sources/<slug>.md` containing: frontmatter, 3–5 sentence summary, key claims as bullets, entities/concepts as wikilinks, backlink to the `raw/` path.
4. For each entity/concept touched: create the page if missing, or integrate into the existing page. Do not just append — merge the new info into the existing synthesis. Call out contradictions explicitly with a `> [!warning] Contradicts [[other-source]]:` callout.
5. Update `wiki/index.md` with any newly created pages.
6. Append to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] ingest | <Source Title>
   - Added: [[sources/<slug>]]
   - Updated: [[entity-a]], [[concept-b]]
   - Notes: <one line>
   ```
7. Report back: what was added, what was updated, any contradictions, any open questions.

A single source typically touches 5–15 wiki pages. Richer linking beats sparser linking.

### Query

Trigger: user asks a question against the wiki.

1. Read `wiki/index.md` first. Locate relevant pages.
2. Drill into those pages, follow wikilinks, gather evidence.
3. Answer with citations — wikilinks to `[[sources/<slug>]]` in the body, or footnote-style for dense passages.
4. If a richer format helps (comparison table, Marp deck, matplotlib chart), produce it in `outputs/<slug>-YYYY-MM-DD.<ext>` and mention the path.
5. Ask: should this be filed back into the wiki? If yes, create the page (usually in `wiki/concepts/`), update `index.md`, append to `log.md`.

Good queries compound. Don't let valuable syntheses die in chat history.

### Lint

Trigger: user asks for a health check.

Checks:
- **Contradictions** — pages making opposing claims.
- **Stale claims** — older claims superseded by newer sources but not updated.
- **Orphans** — pages with zero inbound wikilinks.
- **Stubs** — wikilinks pointing to pages that don't exist yet.
- **Missing cross-references** — entities/concepts mentioned in prose but not linked.
- **Data gaps** — claims thin on evidence; flag for web search.
- **Candidate pages** — clusters of mentions across sources that deserve their own page.

Output a prioritized report to `outputs/lint-YYYY-MM-DD.md`. Do not auto-fix — discuss with the user first.

## Conventions

- **Slugs**: lowercase, hyphen-separated, ASCII. Example: `wiki/concepts/retrieval-augmented-generation.md`.
- **Dates**: `YYYY-MM-DD`.
- **Citations**: prefer `[[sources/<slug>]]` wikilinks; raw URLs belong in the source page's frontmatter or body, not in derived pages.
- **Uncertainty**: mark with `> [!question] Unverified: ...`. Flagging beats guessing.
- **Images**: reference as `![[raw/assets/<file>]]`. LLMs can't read inline images while reading markdown in one pass — read the text first, then view images separately when needed.
- **Never delete** a wiki page without user confirmation. Stale pages get a `status: archived` tag instead.

## Growth

Small scale (<100 pages): `index.md` + wikilinks is enough — no RAG needed.

Medium scale (100–500 pages): consider a local search tool over `wiki/`. `qmd` (BM25 + vector + LLM reranker, CLI + MCP) is a good off-the-shelf option. Build simpler tools in `tools/` only when friction justifies it.

Large scale (500+ pages): consider splitting the vault (e.g. `work/` vs `personal/`) if topical overlap is low. Karpathy's recommendation.

Don't preempt tooling. Let the friction drive the build.
