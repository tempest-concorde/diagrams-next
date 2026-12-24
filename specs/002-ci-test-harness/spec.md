# Feature Specification: CI Test Harness

**Feature Branch**: `002-ci-test-harness`

**Created**: 2026-12-20

**Status**: Draft

**Input**: User description: "Create a CI test harness for the drawio-lib-gen on gitlab to provide a minimum level of quality assurance. 1. Tests should pass. 2. Type safety should pass (e.g a mypy test). 3. ruff Should be clean. 4. All public functions should have a google style docstring and be validated to do so."

drawio-lib-gen (gitlab.cee.redhat.com/chbutler/drawio-lib-gen) currently runs CI only
for the fullsend control plane; code quality is verified manually and by the outer
review loop. This feature adds a minimum quality-assurance harness: four automated
gates — tests, type safety, lint cleanliness, and Google-style docstring coverage —
that run on every change and block merges when red.

## Clarifications

### Session 2026-12-20

- Q: How strict should the type-safety gate be? → A: Standard strict-ish — check all package and test code with mypy defaults plus no-implicit-optin essentials (no untyped defs in our code); minimal remediation of the legacy modules.
- Q: How should the gates treat pushes directly to main — block them too, or only block merge requests? → A: Fully protected main — direct pushes rejected outright; merges require green gates.
- Q: How broad should the lint gate's rule set be? → A: Defaults plus docstring rules pinned to the Google convention — one tool and one config cover both the lint gate and the docstring gate.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Four Quality Gates Block Merges (Priority: P1)

A maintainer pushes to main or opens an MR. The pipeline automatically runs all four
gates — the test suite, static type checking, lint checking, and docstring
validation — and a red gate blocks the merge. Nothing reaches main that fails minimum
quality.

**Why this priority**: This is the entire point of the feature — without automatic,
merge-blocking gates there is no quality assurance, just manual spot checks.

**Independent Test**: Introduce a deliberate violation on a branch (a failing test, a
type error, a lint breach, a missing docstring); the pipeline fails and the MR cannot
merge. Revert it; the pipeline passes and the MR can merge.

**Acceptance Scenarios**:

1. **Given** an MR whose suite has a failing test, **When** the pipeline runs,
   **Then** the pipeline fails and the MR is blocked from merging.
2. **Given** an attempt to push directly to main, **When** the push is made,
   **Then** the push is rejected by branch protection and the change must go
   through a merge request.
3. **Given** a change with all four gates green, **When** the pipeline completes,
   **Then** the merge is unblocked and the run is recorded as passed.

---

### User Story 2 - Local Parity and Actionable Feedback (Priority: P2)

A contributor can run the identical four gates locally with one documented command
and get the same verdict CI will produce, with failures that name the file, line, and
rule so they can fix issues before opening an MR.

**Why this priority**: Fast, actionable, locally-reproducible feedback is what makes
gates adopted rather than bypassed; it follows directly from the merge-blocking gate.

**Independent Test**: Run the documented local command on a clean checkout (green)
and on a deliberately broken clone (red with file/line/rule in the output).

**Acceptance Scenarios**:

1. **Given** a clean checkout, **When** the contributor runs the documented command,
   **Then** all four gates pass with the same result CI reports.
2. **Given** a violation, **When** the gates run, **Then** the output identifies
   file, line, and rule for each violation.

---

### User Story 3 - Docstring Coverage Is Machine-Validated (Priority: P3)

A maintainer can verify at any time that 100% of public functions (and modules and
public classes, per the Google style convention) carry Google-style docstrings,
enforced by a machine check rather than review vigilance.

**Why this priority**: The user's fourth requirement made explicit; it completes the
gate set but depends on the pipeline existing (US1) and being runnable locally (US2).

**Independent Test**: Remove a docstring from any public function; the docstring
gate fails naming the exact location. Restore it; the gate passes.

**Acceptance Scenarios**:

1. **Given** the codebase, **When** the docstring gate runs, **Then** every public
   function without a conforming Google-style docstring is reported and the gate
   fails if any exist.
2. **Given** full coverage, **When** the gate runs, **Then** it reports 100% public
   API docstring coverage and passes.

---

### Edge Cases

- What happens when the gates are introduced and existing code fails them (the
  legacy modules `io.py`, `mxfile.py`, `svg.py`, `script.py` predate the gates)?
- How do the gates treat feature-001's failing-first test branches, which are red by
  design until their paired implementation lands?
- What happens if the harness accidentally alters fullsend's dispatch/agent/poll
  pipelines, which intentionally run only their own jobs?
- How long may a full run take given shared, tagged runners?
- Are the 17k-file icon tree and generated XML artifacts subject to lint/type gates?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The repository MUST run an automated quality pipeline on every merge
  request and every push to a feature branch.
- **FR-002**: The pipeline MUST run the full test suite (gate: tests); any test
  failure fails the pipeline.
- **FR-003**: The pipeline MUST run static type checking (gate: type safety); any
  type error fails the pipeline. Strictness level: standard strict-ish — all package
  and test code checked with mypy defaults plus no-implicit-optin essentials (no
  untyped definitions in the project's own code); legacy modules receive minimal
  remediation to pass.
- **FR-004**: The pipeline MUST run lint checking (gate: lint); any lint violation
  fails the pipeline. Rule scope: the linter's default rule set plus its docstring
  rules pinned to the Google convention, in one configuration.
- **FR-005**: The pipeline MUST validate Google-style docstring coverage (gate:
  docstrings): every public module, class, and function MUST carry a conforming
  docstring; any gap fails the pipeline. Enforced via the lint tool's
  Google-convention docstring rules (same configuration as FR-004).
- **FR-006** *(superseded in sequencing only — owner decision 2026-12-23, remediate-first)*:
  All four gates MUST be green on main at the moment the harness is introduced —
  existing violations MUST be remediated in the introducing change, not suppressed
  by blanket per-file exclusions. As originally sequenced (Stage-2 flip before
  Stage-3 remediation), main would have been intentionally red between the flip
  and remediation; the owner's Option-1 decision inverted this — remediation
  (#41–#43) landed FIRST while gates were non-blocking, and the enforcement flip
  (T007, 2026-12-23) executed on a fully green main (223 tests / mypy 0 / ruff 0,
  v0.3.0). The green-on-introduction requirement is therefore satisfied at flip
  time, not at harness-introduction time; no gate was ever blocking while red.
- **FR-007**: The same four gates MUST be runnable locally via a single documented
  command, producing the same verdicts as CI.
- **FR-008**: Every failure MUST be actionable: output identifies the file, line, and
  rule for each violation.
- **FR-009**: The harness MUST NOT modify the behaviour of the fullsend control-plane
  pipelines (dispatcher, agent, poll); it attaches to ordinary push/MR pipelines only.
- **FR-010**: A complete four-gate run SHOULD target completing within 5 minutes
  on the project's runners as a performance goal: the quality job measures and
  reports the four-gate elapsed time against that target, but MUST NOT fail on
  the wall clock. The job-level timeout is a safety timeout only, and the
  5-minute figure is not a Stage-1/Stage-2 gate.

  **Amendment (2026-12-20; MR !19 discussion, chbutler)**: the original text
  read "a complete four-gate run MUST complete within 5 minutes on the
  project's runners." Review of MR !19 flagged that a wall-clock budget can
  kill a cold-but-green run, and the maintainer rejected machine-enforced
  budget checks ("the budget is not necessary"). FR-010 is therefore
  observed, not enforced: the job reports elapsed time and no step may
  reintroduce wall-clock enforcement of the 5-minute figure without a linked
  maintainer decision.
- **FR-011**: The default branch MUST be protected: direct pushes are rejected
  outright, and a merge request cannot merge unless all four gates are green on its
  latest pipeline run.

### Key Entities *(include if feature involves data)*

- **QualityGate**: one of the four named checks (tests, type safety, lint,
  docstrings); has a pass/fail verdict and is merge-blocking.
- **PipelineRun**: one execution against a commit; records the trigger (push/MR),
  per-gate verdicts, and duration.
- **Violation**: a single finding (file, line, rule, message) reported by a gate.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of merges to main have a pipeline run in which all four gates
  passed (verifiable from pipeline history).
- **SC-002**: Deliberately introduced violations — a failing test, a type error, a
  lint breach, a missing public-function docstring — are each caught by their gate
  and block merge.
- **SC-003**: A full pipeline run completes within the 5-minute performance
  target (FR-010 as amended 2026-12-20, MR !19: measured and reported, never
  a merge-blocking wall-clock gate).
- **SC-004**: A contributor reproduces CI's verdict locally with one documented
  command.
- **SC-005**: 100% of public modules, classes, and functions carry Google-style
  docstrings, machine-verified on every run.
- **SC-006**: Branch protection rejects every direct push to main, and pipeline
  history shows no merge landed without green gates.

## Assumptions

- Implementation happens in the drawio-lib-gen repository via the established flow:
  tasks raised as GitLab issues, solved by fullsend, reviewed and merged by the outer
  loop; this repository (diagrams-next) tracks the spec and plan.
- GitLab issue #30 ("Add a real test job (pytest + mypy) to the repo pipeline") is
  subsumed by this feature and closes when the harness lands.
- Existing tooling is reused where present: the hatch test environment (pytest) and
  types environment (mypy) already in `pyproject.toml`. Lint and docstring
  enforcement use one tool (ruff) with its Google-convention docstring rules —
  decided in clarification, not at plan time.
- The legacy modules scheduled for deletion under feature 001 (`io.py`, `mxfile.py`,
  `svg.py`, `script.py`) are minimally remediated so the gates pass until their
  deletion; no permanent per-file suppressions.
- Gates target the Python package and its tests; the 17k-file icon tree and generated
  drawio XML artifacts are out of gate scope.
- Feature-001's failing-first branches are judged on their own branch state — a
  branch whose new tests are red-by-design fails its pipeline until the paired
  implementation lands, which is the correct signal for that workflow.
- Under branch protection, the established delivery flow is unaffected: fullsend and
  the outer loop deliver via merge requests (merging is allowed once gates are
  green); only direct pushes to main end (the pre-harness docs-direct-push practice
  included).
