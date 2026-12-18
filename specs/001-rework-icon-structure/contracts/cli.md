# CLI Contract: drawio-lib-gen

**Feature**: 001-rework-icon-structure | **Date**: 2026-12-18 | **Spec**: [spec.md](../spec.md)

The project's only external interface is its CLI (project type: CLI tool; no HTTP API,
no library surface promised to other systems).

## Command

```text
drawio-lib-gen INPUT_DIR [--output-dir DIR] [--summary PATH]
```

| Argument / Option | Required | Default | Meaning |
|-------------------|----------|---------|---------|
| `INPUT_DIR` | yes | — | Root of the replicated icon tree. Any nesting depth is accepted (icon = any directory containing at least one SVG). |
| `--output-dir DIR` | no | `./` | Directory receiving the generated library XML files. Created if missing. |
| `--summary PATH` | no | `<output-dir>/run-summary.json` | Path for the JSON run summary. |

No further options. Configuration of categories and product names is data
(`data/products.txt`), not CLI flags — opinionated by default (constitution V).

## Outputs

1. One `<Category> - <colour_token>.xml` drawio library per (category, colour token)
   pair that has entries — e.g. `Red Hat Icons - black.xml`,
   `Red Hat Products - red.xml`, `Red Hat Icons - standard.xml`.
   Entries: `{title, aspect: "fixed", w, h, data: data:image/svg+xml;base64,...}` —
   see [data-model.md](../data-model.md#libraryentry).
2. One JSON run summary at `--summary` — see
   [data-model.md](../data-model.md#runsummary).
3. Progress and a human-readable summary on stdout (rich); warnings and errors on
   stderr.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Run completed. Skipped files (junk, PNGs, unparseable names) do not affect the exit code — they are reported, not fatal. |
| 1 | Fatal: input directory missing or not a directory; zero SVG files found in the tree; output directory not writable; unwritable summary path. |

## Guarantees

- **Deterministic**: identical input tree ⇒ byte-identical library files and summary on
  every run and every machine (sorted entries, fixed library order) — SC-003.
- **Complete capture**: every icon directory with ≥1 SVG yields ≥1 entry (SC-001,
  verifiable from the summary).
- **Repeatable**: runs from a clean checkout via the documented command in
  [quickstart.md](../quickstart.md) — no environment-specific knowledge required.
- **Offline**: no network access at generation time (GitLab interaction happens in the
  delivery workflow, not the generator).

## Backwards compatibility

The previous Google-Drive-structure input layout and its per-command directory
allow-lists are **not** supported (spec assumption). The command shape
(`drawio-lib-gen <input> [output]`) is preserved.
