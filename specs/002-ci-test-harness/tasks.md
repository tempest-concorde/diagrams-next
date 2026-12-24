# Tasks: CI Test Harness

**Input**: Design documents from `specs/002-ci-test-harness/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/qa-gates.md, quickstart.md

**Tests**: The four gates are self-validating (violation-injection scenarios per
quickstart.md); no separate pytest-first tasks are generated.

**Organization**: Tasks grouped by user story plus setup and polish phases; rollout
stages follow the user directive (gates first → enforce → remediate).

**Delivery**: Tasks are raised as concrete issues on
gitlab.cee.redhat.com/chbutler/drawio-lib-gen (label `002-ci-test-harness`), solved
by fullsend, reviewed by the outer loop; outer-loop-owned tasks are marked as such.
All paths relative to the drawio-lib-gen repository root unless they start with
`specs/` (diagrams-next).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: US1 (gates block merges), US2 (local parity), US3 (docstring coverage)
- Include exact file paths in descriptions

---

## Phase 1: Setup (Tool Configuration)

- [x] T001 [P] Add ruff configuration to `pyproject.toml`: default rule set plus
  `[tool.ruff.lint.pydocstyle] convention = "google"`, `target-version = "py312"`
  (research.md R2; serves FR-004 and FR-005 in one config; data-model.md
  `QualityGate.name = lint`)
- [x] T002 [P] Add mypy configuration to `pyproject.toml`: `disallow_untyped_defs`
  for `src/` and `tests/`, mypy defaults otherwise (research.md R3, spec FR-03
  standard strict-ish; data-model.md `RemediationScope.gates` = types)
- [x] T003 Add the hatch `lint` environment and aggregate `qa` script to
  `pyproject.toml`: `hatch run lint` = `ruff check`; `hatch run qa` = test →
  types:check → lint in CI order (contracts/qa-gates.md, FR-007; depends on T001,
  T002)

---

## Phase 2: User Story 1 - Four Quality Gates Block Merges (Priority: P1)

**Goal**: A single `quality` CI job runs all four gates on every MR and feature
branch push, then enforcement flips (protected main, merge requires green).

**Independent Test**: Inject each violation type on a branch — each gate goes red
naming file/line/rule; after enforcement, a red-gated MR cannot merge and direct
pushes to main are rejected (quickstart scenarios 1–2).

- [x] T004 [US1] Create `.gitlab/ci/qa.yml`: a single `quality` job with four steps
  (install, test, types, lint) using the hatch commands from contracts/qa-gates.md,
  runner tag `itup-alm-x86`, and pipeline-source rules allowing only `push` and
  `merge_request_event` (FR-001..005, FR-009, FR-010; data-model.md
  `PipelineRun.trigger` — never trigger-source; depends on T003). FR-010 is
  report-only per the 2026-12-20 amendment (MR !19, chbutler; spec.md FR-010):
  the job measures and reports elapsed time against the 5-minute target and
  MUST NOT fail on the wall clock.
- [x] T005 [US1] Extend `.gitlab-ci.yml` to include `qa.yml` on ordinary push/MR
  pipelines without altering fullsend's trigger-source control-plane pipelines
  (FR-009; depends on T004)
- [x] T006 [US1] Validate Stage 1 per quickstart scenario 1: on a branch, inject a
  failing test, an untyped def, an unused import, and a stripped public-function
  docstring; confirm each gate reports red with file/line/rule and nothing blocks
  (SC-002, FR-008; depends on T005)
- [x] T007 [US1] **Outer-loop-owned.** Flip enforcement (Stage 2) via the GitLab
  API: protect `main` (push access = none, merge access = maintainers,
  `only_allow_merge_if_pipeline_succeeds = true`) per data-model.md
  `EnforcementPolicy`. PRECONDITION: feature-001's failing-first wave merged and
  main's suite green (research.md R6). Blocking is one-way once flipped.

---

## Phase 3: User Story 2 - Local Parity and Actionable Feedback (Priority: P2)

**Goal**: One documented command reproduces CI's verdicts locally.

**Independent Test**: On a clean clone, `hatch run qa` matches the CI `quality`
job's verdicts; on a broken clone it fails with file/line/rule output (quickstart
scenario 4).

- [x] T008 [P] [US2] Document the QA workflow in `README.md`: `hatch run qa` as the
  one command, the per-gate commands, and local/CI parity (FR-007, SC-004;
  depends on T003)
- [x] T009 [US2] Verify local/CI verdict parity per quickstart scenario 4 on a
  clean clone — identical order and outcomes, actionable failure output (SC-004,
  FR-008; depends on T005, T008)

---

## Phase 4: User Story 3 - Docstring Coverage Is Machine-Validated (Priority: P3)

**Goal**: 100% Google-style docstring coverage enforced by the lint gate.

**Independent Test**: Remove any public function's docstring — the gate fails
naming the location; restore it — green (quickstart scenario 1, docstring case).

- [x] T010 [US3] Validate the docstring gate per quickstart scenario 1: strip a
  public function's docstring → ruff pydocstyle D-rule red with location; restore →
  green; confirm coverage spans modules, classes, and functions (FR-005, SC-005;
  depends on T006)

---

## Phase 5: Polish & Cross-Cutting (Stage 3 — Remediation)

**Purpose**: Gate-scoped remediation after enforcement flips; each MR is
self-green and merges under enforcement (research.md R7).

- [x] T011 Remediate docstrings repo-wide in one self-green MR — every public
  module, class, and function in `src/drawio_lib_gen/` and `tests/` (including the
  legacy `io.py`, `mxfile.py`, `svg.py`, `script.py`) gets a Google-style
  docstring; no suppressions (data-model.md `RemediationScope.suppressions` =
  none; depends on T007)
- [x] T012 Remediate type annotations repo-wide in one self-green MR — minimal
  annotations to satisfy the standard strict-ish gate, behaviour unchanged
  (depends on T011)
- [x] T013 Remediate remaining lint violations repo-wide in one self-green MR
  (depends on T012)
- [x] T014 Final validation per quickstart scenarios 3–5: `hatch run qa` green on
  main, full run under 5 minutes, protected main verified, pipeline history clean
  (SC-001..006); close GitLab issue #30 as subsumed (depends on T013)
- [x] T015 **Outer-loop-owned.** Record the FR-006 supersession (main is
  intentionally red between Stage 2 and Stage 3) in
  `specs/002-ci-test-harness/spec.md` in diagrams-next (depends on T007)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (T001–T003)**: T001 ∥ T002; T003 needs both.
- **US1 (T004–T007)**: sequential; T007 additionally gated on feature-001's
  failing-first wave merging (external precondition).
- **US2 (T008–T009)**: T008 parallel with US1; T009 after T005 + T008.
- **US3 (T010)**: after T006.
- **Polish (T011–T015)**: strictly after T007 (Stage 3 follows enforcement);
  T011 → T012 → T013 → T014; T015 after T007.

### Parallel Opportunities

- T001 + T002 (different config sections, same file — coordinate in one MR or
  sequence within a single issue if fullsend prefers)
- T008 alongside T004–T006

### Rollout stage mapping

- Stage 1 (non-enforcing): T001–T006, T008–T010
- Stage 2 (enforcement): T007
- Stage 3 (remediation): T011–T015

---

## Implementation Strategy

### MVP First (User Story 1, Stage 1 only)

1. Complete Setup (T001–T003).
2. Land the non-enforcing pipeline (T004–T006).
3. **STOP and VALIDATE**: gates report correctly, nothing blocks.

### Incremental Delivery

1. MVP → US2/US3 validation (T008–T010).
2. Enforcement flip (T007) once the feature-001 precondition holds.
3. Remediation MRs (T011–T013) → final validation (T014–T015).

---

## Notes

- [P] tasks = different files/config sections, no dependencies.
- Tasks T001–T006, T008–T014 are raised as GitLab issues for fullsend; T007 and
  T015 are outer-loop-owned (API rights / diagrams-next scope).
- Every unit of work lands as a merge request referencing its issue; direct pushes
  to main end when T007 flips.
- No per-file suppressions at any stage (constitution V; spec FR-006 as rolled out).
