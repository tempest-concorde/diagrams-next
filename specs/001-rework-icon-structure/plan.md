# Implementation Plan: Rework Icon Structure Support

**Branch**: `001-rework-icon-structure` | **Date**: 2026-12-18 | **Spec**: [spec.md](./spec.md)

## Summary

Re-engineer drawio-lib-gen (gitlab.cee.redhat.com/chbutler/drawio-lib-gen) to consume the
reorganized Red Hat icon structure replicated at `drawio-lib-gen/Icons/Icons/` (533 icon
directories, ~3,450 SVG + ~13,800 PNG assets, three naming schemas). Library entries are
built exclusively from SVG assets; libraries stay split by category (Red Hat
Icons / Red Hat Products, via a shipped product-name mapping list) and by colour token as
found (no remapping); title collisions are resolved by asset diff (identical → merge,
different → disambiguate); every run produces a coverage summary; output is deterministic.
Delivery is fullsend: work lands as commits on a feature branch, pushed to GitLab with an
open merge request, tracked via GitLab issues, and refined through an MR monitoring/feedback
loop (see Implementation & Delivery Workflow below).

## Implementation & Delivery Workflow

Per the user's direction, the build-out operates as a feedback loop on GitLab:

1. **Issues first**: as implementation proceeds, work items, defects, and open questions
   are raised as issues on the drawio-lib-gen GitLab project — GitLab issues are the work
   tracker; nothing is tracked only in agent context (constitution principle I).
2. **MRs per slice**: each capability slice (discovery, mapping, rendering, reporting)
   lands as commits on a feature branch and is pushed as an MR to GitLab, referencing the
   issues it addresses.
3. **Monitoring loop**: a monitoring pass runs over open MRs (state, diffs, pipeline
   results) and review comments.
4. **Feedback to fullsend**: findings from the monitoring pass are posted back to the
   MRs/issues; the fullsend build agent consumes that feedback when producing subsequent
   commits and MRs. The loop repeats until MRs are ready to merge.
5. **diagrams-next stays the governance record**: specs and plans live here; GitLab MRs
   reference the spec rather than duplicating it.

## Technical Context

**Language/Version**: Python >= 3.12 (owner decision 2026-12-23, #48; `pyproject.toml`)

**Primary Dependencies**: typer, rich (existing); pytest (added — the test suite is
currently empty and the constitution mandates test-first)

**Storage**: Filesystem only — icon tree input; drawio XML libraries and a run-summary
JSON output. No database.

**Testing**: pytest with red-green-refactor enforced for every change; tiny fixture icon
tree covering all naming schemas, odd colour tokens, junk files, PNG-only directories,
empty directories, and duplicate titles; golden-file determinism test.

**Target Platform**: Desktop CLI (Linux/macOS/Windows), run via `hatch`.

**Project Type**: CLI tool (hatch-packaged Python package, entry point `drawio-lib-gen`).

**Performance Goals**: Full tree (~533 icon directories, ~3,450 SVGs, ~17,000 files)
processed in under 10 minutes (SC-004).

**Constraints**: Deterministic output (SC-003); offline; runnable from a clean checkout
via a single documented command (FR-010).

**Scale/Scope**: 533 icon directories; three naming schemas
(`Icon-Red_Hat-<Name>-A-<Colour>-RGB`, `icon-<name>-<colour>-RH`, `rh-icon-<name>-<colour>`);
8 colour tokens (Black, Red, White, Whte, Dark, Light, Standard, Reverse); stray non-image
files; doubly nested `Icons/Icons/`.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Agentic SDLC (Fullsend) | PASS | Every slice lands as commits; GitLab issues/MRs are the async review record |
| II. Repeatable Workflows First | PASS | Regeneration is one documented command; fixture tree removes tribal knowledge |
| III. Test-First, Always | GATE | Tests are empty today — every change in this feature MUST be pytest-first; enforced in task breakdown |
| IV. Componentized Capability | PASS | Discovery / mapping / rendering / reporting are separate, independently testable components |
| V. Opinionated by Default | PASS | SVG-only, shipped mapping lists, minimal CLI options; no speculative configuration |

Post-Phase-1 re-check: still PASS — the component split adds no unasked-for flexibility,
and every component exists to serve a spec requirement.

## Project Structure

### Documentation (this feature)

```text
specs/001-rework-icon-structure/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
│   └── cli.md           # CLI command schema
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root = drawio-lib-gen)

```text
src/drawio_lib_gen/
├── __init__.py          # Shared constants: colour tokens, categories
├── __about__.py         # Version (existing)
├── __main__.py          # python -m entry (existing)
├── cli/
│   └── __init__.py      # Thin typer entrypoint: parse args, orchestrate, exit codes
├── discovery.py         # Structural walk of the icon tree: icon dirs, assets, junk
├── mapping.py           # Naming schemas → icon/colour; title normalization; product
│                        #   mapping list; collision diffing (merge/disambiguate)
├── render.py            # mxlibrary XML emission (absorbs existing mxfile.py/svg.py)
├── report.py            # Run summary: JSON artifact + rich console view
└── data/
    └── products.txt     # Product-name mapping list (one name per line)

tests/
├── unit/                # Per-module tests (discovery, mapping, render, report)
└── integration/         # End-to-end over the fixture tree

fixtures/
└── icon-tree/           # Mini tree: all 3 schemas, odd tokens, junk file, PNG-only
                         #   dir, empty dir, duplicate titles
```

**Structure Decision**: Keep the existing hatch `src/` layout and proven `mxlibrary`
emission; split the current monolithic `io.py:structurize_files` into discovery, mapping,
and report components (constitution IV — independently usable and testable). The fixture
tree is committed so any fresh clone can run the full test suite without the 17k-file
production tree.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

None — no violations to justify.
