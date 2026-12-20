# Data Model: CI Test Harness

**Feature**: 002-ci-test-harness | **Date**: 2026-12-20 | **Spec**: [spec.md](./spec.md)

This feature is configuration-shaped: the entities below describe the pipeline and
its policy, not persistent storage.

## QualityGate

One of the four named checks. Blocking is a policy flag that flips in Stage 2.

| Field | Type | Rules |
|-------|------|-------|
| `name` | `tests` \| `types` \| `lint` | the docstring gate rides on `lint` via the Google-convention rules (FR-005) |
| `invocation` | command | identical locally and in CI (contracts/qa-gates.md) |
| `pass_criteria` | exit 0 | any violation (file, line, rule) fails the gate |
| `blocking` | bool | `false` in Stage 1; `true` from Stage 2 onward |

## PipelineRun

One execution of the quality job against a commit.

| Field | Type | Rules |
|-------|------|-------|
| `trigger` | `push` \| `merge_request` | never `trigger`-source (fullsend control-plane excluded, FR-009) |
| `ref` / `commit` | branch / sha | recorded in GitLab pipeline history |
| `verdict` | per-gate pass/fail | step names map 1:1 to gates |
| `duration` | seconds | full run < 300 (FR-010) |

## Violation

A single finding reported by a gate.

| Field | Type | Rules |
|-------|------|-------|
| `file` / `line` | path / int | must be identified in output (FR-008) |
| `rule` | string | e.g. mypy error code, ruff rule id |
| `message` | string | actionable text |

## EnforcementPolicy

Stage-2 configuration applied to the default branch.

| Field | Type | Rules |
|-------|------|-------|
| `protected_branch` | `main` | push access level = none (direct pushes rejected, FR-011) |
| `merge_access` | maintainers | merges via MR only |
| `merge_requires_green_pipeline` | `true` | all gates green on the MR's latest run |
| `precondition` | feature-001 wave merged | main's suite green before the flip (research.md R6) |

## RemediationScope

The Stage-3 violation inventory.

| Field | Type | Rules |
|-------|------|-------|
| `targets` | paths | `src/drawio_lib_gen/`, `tests/` — includes legacy modules until feature-001's T013 deletes them |
| `gates` | docstrings, types, lint | one self-green MR per gate |
| `suppressions` | none | no per-file exclusions (spec FR-006 as rolled out; constitution V) |

## State transitions

The rollout itself: Stage 1 (gates exist, `blocking=false`) → Stage 2
(`blocking=true`, protection on) → Stage 3 (remediation MRs) → steady state
(all gates green on main). No other transitions; the flip is one-way by design.
