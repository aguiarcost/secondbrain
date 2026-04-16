# Second Brain

An LLM-maintained personal knowledge base. Sources go in, a wiki comes out.

Inspired by [Karpathy on LLM Knowledge Bases](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) and the AI Edge Claude Code + Obsidian guide.

## Layout

```
secondbrain/
├── CLAUDE.md     # operating manual for the LLM — read this first
├── raw/          # source documents (immutable — you write here)
│   └── assets/   # downloaded images (Obsidian Web Clipper target)
├── wiki/         # LLM-generated markdown (the LLM writes here)
│   ├── index.md  # catalog of every page
│   ├── log.md    # chronological log of ingests / queries / lints
│   ├── sources/  # one page per ingested source
│   ├── entities/ # people, orgs, products, datasets
│   └── concepts/ # ideas, topics, methods
└── outputs/      # generated artifacts: tables, slides, charts
```

## Usage

1. Open this folder as an Obsidian vault.
2. In Claude Code (or Claude desktop app), point the session at this folder.
3. Drop a source into `raw/` and say: *"Ingest this."*
4. Ask questions. The LLM reads `wiki/index.md`, follows wikilinks, and answers with citations.
5. Periodically ask for a lint pass.

See `CLAUDE.md` for the full protocol.

## Obsidian setup (recommended)

- **Web Clipper** browser extension — converts web articles to markdown. Save them into `raw/`.
- **Settings → Files and links → Attachment folder path** → `raw/assets/`.
- **Settings → Hotkeys** → bind *"Download attachments for current file"* (e.g. `Ctrl+Shift+D`) so images land on disk for the LLM to read.
- Optional plugins: **Marp** (slides from markdown), **Dataview** (queries over frontmatter).

## Principles

- The wiki is a compounding artifact, not a query-time index. Knowledge gets compiled once and kept current.
- The LLM owns `wiki/`. You own `raw/`. Don't cross the streams.
- Good query outputs get filed back into the wiki so explorations accumulate.
- Don't preempt tooling. Build `tools/` when friction justifies it.
