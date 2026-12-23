# Research: CI Test Harness

**Feature**: 002-ci-test-harness | **Date**: 2026-12-20

All decisions below were made against the live drawio-lib-gen repository (existing
hatch envs, `.gitlab/ci/` scaffolding, fullsend control-plane design) and the
clarified spec (Session 2026-12-20: standard strict-ish mypy, fully protected main,
ruff defaults + Google convention).

## R1: Pipeline job shape — one job, four steps

- **Decision**: A single `quality` job in `.gitlab/ci/qa.yml` with four clearly named
  steps (install, test, types, lint). GitLab reports the failed step name, and a
  single job keeps runner pressure low.
- **Rationale**: Shared tagged runners (`itup-alm-x86`); four parallel jobs would
  queue behind fullsend's own dispatch jobs for no real gain — the whole suite runs
  in seconds.
- **Alternatives considered**: Four parallel jobs (better MR-widget granularity,
  rejected for runner pressure); one job per gate triggered separately (complexity).

## R2: Ruff configuration — defaults + Google docstring rules

- **Decision**: `ruff` with the default rule set plus the full pydocstyle `D` rules
  pinned via `pydocstyle.convention = "google"`; `target-version = "py312"`;
  docstring gates cover modules, classes, and functions (one config serves FR-004
  and FR-005, per clarification Q3).
- **Rationale**: One tool, one config, machine-checkable exactly as the user
  specified; Google is the convention named in the feature description.
- **Alternatives considered**: Defaults only + custom AST docstring validator (two
  systems to maintain); comprehensive rule sets like bugbear/simplify (heavier
  remediation than "minimum QA" warrants).
- **Note**: `ruff format --check` is deliberately NOT in the gate — the user asked
  for ruff-clean, not format-enforcement; formatting can be a later ratchet.

## R3: Mypy configuration — standard strict-ish

- **Decision**: Reuse the existing hatch `types` env; configure `disallow_untyped_defs`
  on `src/` and `tests/`, keep mypy defaults otherwise; legacy modules minimally
  annotated to pass (per clarification Q1).
- **Rationale**: "No untyped definitions in our code" is the essence of a real type
  gate without `--strict`'s full remediation burden on code slated for deletion
  under feature-001's T013.
- **Alternatives considered**: Full `--strict` (rejected: heavy remediation of
  doomed code); default-config mypy (rejected: permits untyped defs everywhere).

## R4: Local parity — one command via hatch

- **Decision**: `hatch run qa` aggregates the existing `test` and `types:check`
  scripts plus a new `lint` script (`ruff check`), in the same order as CI. Each
  gate also runs individually (`hatch run test`, `hatch run types:check`,
  `hatch run lint`).
- **Rationale**: The repo already ships hatch; FR-007 (one documented command,
  identical verdicts) falls out of sharing `pyproject.toml` config between local
  and CI.
- **Alternatives considered**: Make/justfile/shell script (extra machinery);
  tox (new tool for no benefit here).

## R5: Enforcement mechanics (Stage 2)

- **Decision**: GitLab protected-branch settings on `main`: push access level = none,
  merge access = maintainers, `only_allow_merge_if_pipeline_succeeds = true`. Applied
  via the GitLab API (the same credential the outer loop already uses), so the change
  itself is scripted and reviewable in the plan/tasks.
- **Rationale**: Implements clarification Q2 (fully protected main) with the
  platform's native mechanism; issue #24's resolve-threads setting is orthogonal and
  stays off unless requested.
- **Alternatives considered**: MR-approval rules (different concern); external
  branch-protection bots (unnecessary — native support exists).

## R6: Rollout sequencing and the feature-001 interaction (user directive)

- **Decision**: Three stages — (1) merge non-enforcing gates, (2) flip enforcement,
  (3) gate-scoped remediation MRs, each self-green so it merges under enforcement.
  **Stage 2 precondition: feature-001's failing-first wave (T006–T009) has merged
  and main's suite is green again.**
- **Rationale**: The user's directive is gates → enforce → remediate. The
  precondition prevents the known deadlock: under enforcement, an MR whose new
  tests fail by design (test-first) can never merge, and each remediation MR must
  make its gate green repo-wide to be mergeable at all. Note this supersedes the
  spec's FR-006 ("green on main at introduction") — under the rollout, main shows
  red gates between Stage 2 and the completion of Stage 3, which is intentional.
- **Alternatives considered**: Per-gate enforcement ratchet (flip each gate's
  blocking when that gate's remediation lands — safer but deviates from the
  user's enforce-then-remediate order); permanent `[skip qa]` escape hatch for
  test-first branches (rejected: an unasked-for bypass).

## R7: Remediation scope (Stage 3)

- **Decision**: Three gate-scoped MRs — docstrings, type annotations, lint fixes —
  covering `src/drawio_lib_gen/` and `tests/` including the legacy modules
  (`io.py`, `mxfile.py`, `svg.py`, `script.py`), with behaviour-preserving minimal
  edits only.
- **Rationale**: Each MR turns its gate green repo-wide and so is self-mergeable
  under enforcement; no suppression lists, honouring the constitution's
  opinionated-by-default principle and the spec's no-blanket-suppression stance.
- **Alternatives considered**: One mega-remediation MR (large review surface);
  per-file suppressions (explicitly rejected by the spec).
