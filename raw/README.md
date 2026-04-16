# raw/

Source documents. **Immutable.** The LLM reads from here but never writes.

## What goes here

- Web articles (ideally via Obsidian Web Clipper → saved as `.md`).
- Papers (`.pdf`).
- Notes, transcripts, exports from Notion / Apple Notes / etc. (`.md`, `.csv`, `.txt`).
- Datasets (`.csv`, `.json`).
- Images referenced by clipped articles → `raw/assets/`.

## Naming

Prefer descriptive kebab-case slugs. Optional date prefix for ordering:

```
raw/2026-04-02-karpathy-llm-knowledge-bases.md
raw/attention-is-all-you-need.pdf
raw/assets/transformer-diagram.png
```

## Ingesting

Once a file is here, tell the LLM in Claude Code: *"Ingest `raw/<file>`."* It will summarize, confirm, then write pages into `wiki/`.
