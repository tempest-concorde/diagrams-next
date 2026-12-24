# Quickstart: Rework Icon Structure Support

**Feature**: 001-rework-icon-structure | **Date**: 2026-12-18 | **Spec**: [spec.md](./spec.md)

Runnable validation scenarios proving the feature end-to-end. Commands assume the
repository root is `drawio-lib-gen` (gitlab.cee.redhat.com/chbutler/drawio-lib-gen);
governance docs live in diagrams-next.

## Prerequisites

- Python >= 3.12 and [hatch](https://hatch.pypa.io/)
- A clone of drawio-lib-gen with the replicated icon tree at `Icons/Icons/`
  (the production tree) — the committed `fixtures/icon-tree/` works for everything
  except scenario 3's full-scale run
- drawio desktop for scenario 4 (visual load check)
- `glab` CLI (or GitLab API token) for scenario 6

## Scenario 1 — Test suite (test-first gate)

```shell
cd drawio-lib-gen
hatch run test:test
```

**Expected**: full pytest suite green, covering discovery, mapping, rendering, and
reporting against the fixture tree. No test requires the production icon tree.

## Scenario 2 — Deterministic regeneration (repeatable workflow)

```shell
hatch run drawio-lib-gen fixtures/icon-tree -o /tmp/out-a
hatch run drawio-lib-gen fixtures/icon-tree -o /tmp/out-b
diff -r /tmp/out-a /tmp/out-b
```

**Expected**: `diff` reports no differences — byte-identical libraries and run summary
(SC-003).

## Scenario 3 — Full-tree generation and coverage (complete capture)

```shell
hatch run drawio-lib-gen Icons -o output
python - <<'EOF'
import json, pathlib
s = json.load(open("output/run-summary.json"))
excluded = sum(sub["directories"] for sub in s["excluded_subtrees"])
svg_dirs = sum(1 for d in pathlib.Path("Icons").rglob("*") if d.is_dir() and any(f.suffix == ".svg" for f in d.iterdir()))
assert s["icons_captured"] == svg_dirs - excluded, (s["icons_captured"], svg_dirs, excluded)
print("coverage OK:", svg_dirs - excluded, "icon dirs captured")
EOF
```

The census subtracts the SVG-bearing directories of the amendment-excluded
subtrees (the run summary's `excluded_subtrees`, FR-002 as amended): those
directories are reported as excluded, never captured — the same SC-001 oracle
`tests/integration/test_coverage.py` pins against the fixture tree.

**Expected**: run completes in under 10 minutes (SC-004); the assertion passes,
proving 100% capture of SVG-bearing directories outside the amendment-excluded
subtrees (SC-001); the summary lists non-canonical colour tokens, product
assignments, and any collisions.

## Scenario 4 — Load in drawio (the deliverable)

Open each generated `Red Hat *.xml` in drawio via **File → Open Library**.

**Expected**: every library loads without errors; entries render with correct imagery
and are placeable on a diagram (SC-002).

## Scenario 5 — Edge behaviour (no silent drops)

```shell
hatch run drawio-lib-gen fixtures/icon-tree -o /tmp/out-edge
cat /tmp/out-edge/run-summary.json
```

**Expected**: the fixture tree's junk file, PNG-only directory, empty directory, odd
colour tokens (`whte`, `standard`, …), and duplicate titles are all represented in the
summary with reasons/counts; the run exits 0.

## Scenario 6 — Delivery and feedback loop on GitLab (fullsend)

1. Work lands as commits on a feature branch, pushed to
   `gitlab.cee.redhat.com/chbutler/drawio-lib-gen`.
2. An MR is open for the branch, referencing the issues it addresses; implementation
   work items were raised as GitLab issues as they emerged.
3. The monitoring loop reviews open MRs (state, diffs, pipeline results) and posts
   feedback to the MRs/issues; the fullsend build agent consumes the feedback in
   subsequent commits.

```shell
glab issue list
glab mr list
glab mr view <id> --comments
```

**Expected**: SC-006 — the completed work is on the GitLab remote as a pushed feature
branch with an open MR and full commit history, and the feedback loop is visible in the
MR discussion.
