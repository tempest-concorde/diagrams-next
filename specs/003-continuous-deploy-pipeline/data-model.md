# Data Model: Continuous Deploy Pipeline (003)

Entities from the spec's Key Entities, with fields, relationships, validation, and state transitions. Storage: Git + the GitLab package registry (no database).

## Release

A semantically-versioned, atomic publication of the tool and its artifacts.

| Field | Type | Rules |
|-------|------|-------|
| `version` | semver string | Derived by the release tooling from conventional commits since the prior release tag; 0.x semantics per research.md R7 (`major_on_zero = false`); never hand-edited (FR-010) |
| `tag` | git ref `vX.Y.Z` | Immutable once published; created by the release commit; points at the release commit on main |
| `wheel` | release asset | Built from the release commit with `version` stamped in package metadata; attached to the GitLab release for the tag (generic-package storage as backend, CI job token auth); downloadable from the release page — not on any package index, not in git (FR-002, owner clarification 2026-12-24) |
| `library_snapshot` | committed artifacts | The 20 `Red Hat *.xml` libraries + `run-summary.json` regenerated on the release commit; byte-verified against a fresh run before commit (FR-003) |
| `notes` | markdown | Generated from the commits since the prior tag, grouped by conventional type; attached to the GitLab release; composed into `CHANGELOG.md` under the version heading |
| `trigger_commits` | commit set | The conventional commits on main since the prior release tag; the version-derivation input |

**Relationships**: a Release owns exactly one wheel, one library_snapshot, one tag, one notes document; derived from exactly one contiguous set of trigger_commits.

**Lifecycle**: `pending` (merge landed; decision running) → `released` (all artifacts published; tagged) or `skipped` (no release-triggering commits — recorded, no artifacts). A failed release leaves NO partial state visible to consumers (FR-008): failed runs produce no tag, no registry entry, no notes; resumable by re-running the pipeline on the same main commit.

**Identity/uniqueness**: one Release per derived version; re-derivation of an existing version fails closed with a conflict error, never overwrites (spec edge case).

## Commit (conventional)

The enforced input surface of the whole pipeline.

| Field | Type | Rules |
|-------|------|-------|
| `title` | `type(scope)?: description` | MUST match the conventional pattern (FR-005); the `type` drives version derivation |
| `type` | enum | `feat`, `fix` (both minor/patch triggers), `perf` (patch trigger, per the landed psr config), `BREAKING CHANGE` (footer — `BREAKING CHANGE:` or `BREAKING-CHANGE:`, blank-line separated — or `!`), plus non-triggering `chore`, `docs`, `test`, `refactor`, `build`, `ci`, `style` |
| `scope` | optional token | Parenthesized, no spaces; does not affect derivation |
| `body`/`footer` | optional text | `BREAKING CHANGE:` footer (or `!`) triggers major-bump semantics |

**Validation** (the enforcement rule, FR-004/FR-005): every commit on an MR (except GitLab's generated merge-commit title) MUST carry a conventional title; the MR is unmergeable while any commit fails validation. Release commits (`chore(release): vX.Y.Z`) and fullsend's generated commits (`chore: update fullsend per-repo installation [skip ci]`, poll-state commits) carry conventional titles and pass.

## Wheel Artifact

| Field | Type | Rules |
|-------|------|-------|
| `version` | semver string | MUST equal its Release's `version`; stamped at build time by the release tooling |
| `location` | release-asset link | Attached to the GitLab release object for its tag; retrievable as the release's download link; NOT committed to git (research.md R3) |
| `provenance` | build metadata | Reproducible from the release tag (deterministic build per the existing oracle pattern); NOT committed to git (research.md R3) |

## Library Snapshot

| Field | Type | Rules |
|-------|------|-------|
| `files` | the 20 `Red Hat *.xml` + `run-summary.json` | Regenerated at the release commit's tree; byte-identical to a fresh run (SC-003/FR-003); committed at the repo root (the oracle location, research.md R4) |
| `diff vs prior release` | commit | Empty when generation output unchanged (spec US2 scenario 3); otherwise part of the release record |

## Release Tag

| Field | Type | Rules |
|-------|------|-------|
| `ref` | `vX.Y.Z` | Points at the release commit (which contains the library snapshot and the version bump); created before registry publish in the same pipeline run; the reproducibility entry point: clean-checkout + regenerate must reproduce the committed libraries byte-for-byte |

## State transitions (pipeline stages)

```text
merge to main (passes the 5-gate MR pipeline: 4 quality gates + commit-lint)
  → release decision (parse commits since last tag; conventional types only)
      → no triggering commits → skipped (recorded, no artifacts)
      → triggering commits → derive version
          → build wheel (version stamped) → regenerate + byte-verify libraries
              → release commit on main (version bump + library snapshot + CHANGELOG)
                  → tag vX.Y.Z → attach wheel to the GitLab release → publish the release w/ notes
                      → released
  → any stage failure → no tag, no registry entry, no partial consumer-visible state
```

The enforcement stage runs on the MR pipeline (pre-merge, blocking); all release stages run post-merge on push-to-main only (research.md R6).
