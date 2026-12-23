# Implementation Plan: CI Test Harness

**Branch**: `002-ci-test-harness` | **Date**: 2026-12-20 | **Spec**: [spec.md](./spec.md)

## Summary

Add a minimum quality-assurance harness to drawio-lib-gen (gitlab.cee.redhat.com/
chbutler/drawio-lib-gen): four merge-blocking gates — tests, type safety (mypy,
standard strict-ish), lint (ruff defaults + Google-convention docstring rules), and
machine-validated Google-style docstring coverage — runnable locally with one command
and in CI on every MR and feature-branch push.

**Rollout (user directive 2026-12-20)** — three stages, in order:

1. **Stage 1 — Check gates, non-enforcing.** The pipeline jobs, tool configuration,
   and local parity commands land and run on every MR/push, reporting red/green but
   blocking nothing. This stage also supersedes the spec's FR-006 wording ("green on
   main at introduction"): existing violations are expected and visible here.
2. **Stage 2 — Enforce.** Branch protection flips on: direct pushes to main are
   rejected and merges require a green pipeline. **Precondition:** feature-001's
   failing-first wave (T006–T009 branches are red-by-design) must have merged and
   main's suite returned to green — otherwise enforcement deadlocks test-first
   development (see research.md R6).
3. **Stage 3 — Remediate.** Gate-scoped remediation MRs (one per gate: docstrings,
   types, lint) bring each gate green repo-wide; each such MR is self-green and so
   mergeable under enforcement. No per-file suppressions; the legacy modules
   (`io.py`, `mxfile.py`, `svg.py`, `script.py`) are minimally remediated until
   feature-001's T013 deletes them.

## Implementation & Delivery Workflow

Same flow as feature 001: tasks raised as GitLab issues, solved by fullsend, reviewed
by GLM5.3 subagents in the outer loop, merged by the outer loop; diagrams-next tracks
the artifacts. Issue #30 is subsumed and closes when Stage 1 lands.

## Technical Context

**Language/Version**: Python >= 3.12 (owner decision 2026-12-23, #48)

**Primary Dependencies**: pytest (existing hatch `test` env), mypy (existing hatch
`types` env), ruff (new — lint + Google-convention docstring rules in one config),
GitLab CI (existing `.gitlab-ci.yml` / `.gitlab/ci/` scaffolding)

**Storage**: None — pipeline and tool configuration only; remediation edits existing
source files.

**Testing**: The gates are self-validating: quickstart scenarios inject deliberate
violations (failing test, type error, lint breach, missing docstring) and assert each
gate catches its own. No new app-code test suite beyond the gates themselves.

**Target Platform**: GitLab CI on the project's tagged runners (`itup-alm-x86`), plus
developer laptops for local parity.

**Project Type**: CI pipeline + tooling configuration (+ remediation of existing code).

**Performance Goals**: Full four-gate run < 5 minutes (FR-010); test suite already
runs in ~0.1s on the fixture tree.

**Constraints**: No modification of fullsend's control-plane pipelines (dispatcher /
agent / poll run only their own jobs on trigger-source pipelines — the QA jobs attach
to ordinary push/MR pipelines only, FR-009). Rollout order fixed by the user
directive. No blanket per-file suppressions.

**Scale/Scope**: ~2k LOC package + tests across 4 gate targets; 2 legacy modules plus
2 helper modules (`svg.py`, `mxfile.py`) in the remediation window.

## Constitution Check

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Agentic SDLC (Fullsend) | PASS | Gates land as MRs via the established issue → fullsend → review → merge flow |
| II. Repeatable Workflows | PASS | One documented command reproduces CI verdicts locally (FR-007) |
| III. Test-First, Always | PASS | Gates are validated by violation-injection scenarios (SC-002) before enforcement flips |
| IV. Componentized Capability | PASS | Four independent gate jobs + gate-scoped remediation MRs |
| V. Opinionated by Default | PASS | One pinned lint config, one mypy strictness level, no unasked-for options or suppressions |

Post-Phase-1 re-check: still PASS. The three-stage rollout is a sequencing decision,
not a scope expansion; FR-006's original wording is superseded by the user's rollout
directive (recorded in the Summary and research.md R6).

## Project Structure

### Documentation (this feature)

```text
specs/002-ci-test-harness/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── contracts/
│   └── qa-gates.md      # Gate/job/command contract
├── quickstart.md        # Phase 1 output — stage-wise validation scenarios
└── tasks.md             # Phase 2 output (/speckit.tasks - NOT created by /speckit.plan)
```

### Source Code (repository root = drawio-lib-gen)

```text
.gitlab/ci/qa.yml              # NEW: quality gate jobs (test, types, lint) attached
                               #   to push/MR pipelines only — never trigger-source
.gitlab-ci.yml                 # EXTENDED: include qa.yml with source allowlist rules
pyproject.toml                 # EXTENDED: ruff config (defaults + pydocstyle/google),
                               #   mypy config (no-implicit-optin essentials),
                               #   hatch lint env + aggregate qa script
src/drawio_lib_gen/*.py        # REMEDIATED (Stage 3): Google-style docstrings,
                               #   type annotations, lint fixes — no behaviour change
tests/**/*.py                  # REMEDIATED (Stage 3): same
```

**Structure Decision**: Reuse the existing `.gitlab/ci/` include pattern; the QA jobs
live in their own file with explicit pipeline-source allowlist rules (mirroring the
dispatcher's deny-before-admit pattern) so fullsend's trigger pipelines are untouched.
All tool configuration centralizes in `pyproject.toml` — one file, one source of truth
for both CI and local parity.

## Complexity Tracking

> None — no violations to justify.
