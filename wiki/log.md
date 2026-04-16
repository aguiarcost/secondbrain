# Log

Append-only chronological log of wiki operations. Entry prefix is `## [YYYY-MM-DD] <op> | <title>` so the log stays greppable:

```
grep "^## \[" wiki/log.md | tail -20
```

Operations: `ingest`, `query`, `lint`.

---

## [2026-04-16] init | Second brain bootstrapped

- Created layout: `raw/`, `wiki/`, `outputs/`.
- Wrote `CLAUDE.md` schema.
- Index and log initialized.
- Notes: empty wiki. First ingest pending.
