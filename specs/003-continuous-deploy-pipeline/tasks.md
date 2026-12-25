# Tasks: Continuous Deploy Pipeline

**Input**: Design documents from `/specs/003-continuous-deploy-pipeline/` (plan.md, spec.md, research.md, data-model.md, contracts/release.md, quickstart.md)

**Repository**: All file paths refer to the implementation repo `drawio-lib-gen` (gitlab.cee.redhat.com/chbutler/drawio-lib-gen), not this specs repo.

**Tests**: Included — the project constitution mandates test-first, and the repo's established conventions are text-pinned config tests (per `tests/test_ci_config.py`) and red-verified mutation tests. Write each story's tests FIRST and verify red before implementation.

**Organization**: Tasks grouped by user story; US1/US2 are P1, US3 P2, US4 P3.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: parallelizable (different files, no dependencies)
- **[Story]**: maps to spec.md user stories

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Bring the release tooling into the project before any pipeline work.

- [x] T001 Add python-semantic-release (psr) to the dev dependencies and the baseline `[tool.semantic_release]` config in `pyproject.toml`: conventional-commit parser, `vX.Y.Z` tag format, `major_on_zero = false` (0.x semantics per research.md R7), and exclusion of psr's own `chore(release):` commits from subsequent derivation.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The shared rule and the pipeline skeleton all stories build on.

- [ ] T002 [P] Write red-first unit tests in `tests/unit/test_commit_lint.py` for the conventional-commit validator, then implement it in `src/drawio_lib_gen/commit_lint.py`: the single-source pattern `^(feat|fix|docs|style|refactor|perf|test|build|ci|chore)(\([a-z0-9-]+\))?!?: .+` per `contracts/release.md` and `data-model.md` `Commit.title`/`Commit.type`, exact-match exemption for GitLab's generated `Merge branch *` titles, and failure output naming the offending commit and expected pattern.
- [x] T003 [P] Extend `.gitlab-ci.yml` with the release-pipeline skeleton per research.md R6: `workflow` rules separating `merge_request_event` (gates) from push-to-main (release stages), a dedicated `release` stage that never runs on MRs, existing quality gates and the fullsend control-plane jobs untouched (FR-009).

**Checkpoint**: Foundation ready — US1 and US3 can start in parallel.

---

## Phase 3: User Story 1 — A merge becomes a versioned wheel release (Priority: P1) 🎯 MVP

**Goal**: Merges to main derive a semantic version from conventional commits and publish the wheel as a GitLab release asset for its tag; no manual version edits.

**Independent Test**: Merge a `feat:` change; observe a new minor-versioned wheel attached to the GitLab release with that version in its metadata, tagged `vX.Y.Z` — no hand-edited version (spec US1 acceptance scenarios 1–4; quickstart.md Scenario 2).

### Tests for User Story 1

- [ ] T004 [P] [US1] Write red-first config-pinning tests in `tests/unit/test_release_decision.py` for the derivation semantics per `data-model.md` `Release.version` and `Release.trigger_commits`: `feat` → minor, `fix` → patch, breaking (`!`/`BREAKING CHANGE:`) → major-bump semantics with 0.x behavior (`major_on_zero = false`), non-triggering types (`docs`, `test`, `chore`, …) → no release, psr release commits excluded, and the version file `src/drawio_lib_gen/__about__.py` treated as a pipeline output (FR-010).

### Implementation for User Story 1

- [ ] T005 [US1] Configure psr version stamping in `pyproject.toml` (version source + `version_toml`/variable targets) so `src/drawio_lib_gen/__about__.py` is written by the release pipeline, never hand-edited (FR-010; `data-model.md` `Release.version`).
- [ ] T006 [US1] Wire the wheel build into the release flow (psr `build_command` invoking `hatch build`) so the derived version is stamped in package metadata, per `data-model.md` `Wheel Artifact.version`.
- [ ] T007 [US1] Attach the built wheel to the GitLab release object for its tag via `release-cli`/the releases API with the CI job token (generic-package storage as backend), per `data-model.md` `Wheel Artifact.location` and FR-002: not on any package index, not committed to git; the release page is the retrieval point.
- [ ] T008 [US1] Wire the release-decision job in `.gitlab-ci.yml` (push-to-main): derive from commits since the last tag; no triggering commits → decision recorded as skipped, job green, no tag and no artifacts (FR-001; `data-model.md` `Release` lifecycle `pending → released/skipped`).

**Checkpoint**: US1 fully functional — a merge produces a versioned, retrievable wheel release or a recorded skip.

---

## Phase 4: User Story 2 — The generated libraries are versioned with each release (Priority: P1)

**Goal**: Every release commits the regenerated 20 `Red Hat *.xml` libraries + `run-summary.json` so the tag contains the exact artifacts that wheel version produces.

**Independent Test**: Check out a release tag, run the documented regeneration, confirm the committed libraries match byte-for-byte (spec US2; quickstart.md Scenario 5).

### Tests for User Story 2

- [ ] T009 [P] [US2] Write red-first tests (extend `tests/unit/test_release_decision.py` or a sibling module) for the release-time byte-verification step in `scripts/release/`: regenerated libraries differing from a fresh run (generation drift) fail loudly and commit nothing (spec edge case 1); unchanged output commits byte-identical files with no spurious diff (US2 scenario 3).

### Implementation for User Story 2

- [ ] T010 [US2] Implement the release-commit mechanics in `scripts/release/`: regenerate the libraries at the release commit's tree, byte-verify against fresh output per `data-model.md` `Library Snapshot.files`, commit the snapshot at the repo root (the existing oracle location, research.md R4) in the release commit BEFORE tagging so the tag contains the artifacts (`data-model.md` `Release Tag.ref`), titled `chore(release): vX.Y.Z`.
- [ ] T011 [US2] Add the per-release reproducibility oracle as an integration test in `tests/integration/test_release_pipeline.py`: clean-checkout of a release tag + regeneration reproduces the committed libraries byte-for-byte (SC-003).

**Checkpoint**: US1 + US2 together: each release carries a versioned wheel AND its matching committed library snapshot.

---

## Phase 5: User Story 3 — Conventional commits are enforced on merges (Priority: P2)

**Goal**: A merge carrying any non-conventional commit title is rejected before it lands; the derivation always sees well-formed input.

**Independent Test**: Attempt a merge with a commit titled `updated stuff` → rejected naming the commit and expected format; a conventional one merges (spec US3; quickstart.md Scenario 1).

### Tests for User Story 3

- [ ] T012 [P] [US3] Text-pin the CI-config invariants in `tests/test_ci_config.py` (the repo's established pattern): the commit-lint job runs on `merge_request_event` as a blocking gate, validates every commit title in `git log origin/main..HEAD` via `src/drawio_lib_gen/commit_lint.py` (FR-004/FR-005), release stages never run on MRs, and the fullsend control-plane jobs are untouched (FR-009).

### Implementation for User Story 3

- [ ] T013 [US3] Add the commit-lint gate job to `.gitlab-ci.yml` (blocking via the existing pipelines-must-succeed flip), exempting only GitLab's generated merge-commit titles per `data-model.md` `Commit.title`; verify live on a throwaway MR that a bad title blocks and a good title passes (SC-002).

**Checkpoint**: 100% of commits reaching main carry conventional format (SC-002).

---

## Phase 6: User Story 4 — Releases carry a generated changelog (Priority: P3)

**Goal**: Each release publishes notes derived from the commits since the prior tag, grouped by type, composing with the curated Keep-a-Changelog record.

**Independent Test**: Cut a release; read its notes against the merged commits since the prior tag — grouped by type, 100% coverage of release-triggering commits (spec US4; quickstart.md Scenario 2).

### Implementation for User Story 4

- [ ] T014 [US4] Configure psr changelog generation in `pyproject.toml` + `scripts/release/`: notes attached to the GitLab release grouped by commit type; `CHANGELOG.md` updated under the version heading composing with curated entries (FR-006, research.md R5) — the existing evidence gate (`tests/test_changelog_evidence.py`) and heading gate (`tests/test_changelog_sections.py`) must stay green.
- [ ] T015 [US4] Verify notes coverage per SC-004: the published notes list 100% of release-triggering commits between the tags, and the curated changelog remains canonical (never overwritten or contradicted).

**Checkpoint**: All four stories independently functional.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Atomicity, failure semantics, and the edge cases spanning all stories.

- [ ] T016 [P] Implement release atomicity in `scripts/release/` + `.gitlab-ci.yml` per FR-008 and `data-model.md` `Release.lifecycle`: any stage failure leaves no tag, no release object, no attached wheel, no unverified library commit; a derived version whose tag already exists fails closed with a conflict error (spec edge cases 5–6); failed runs resumable by re-running on the same main commit.
- [ ] T017 [P] Handle the remaining edge cases in `scripts/release/`: undetectable last released version (fresh repo, deleted tag) → fail closed with a clear error, never silently restart at 0.0.1 (edge case 2); near-simultaneous merges triggering concurrent release runs → serialize or supersede safely, never derive from partially-updated main (edge case 3); conventional title with empty/malformed body → treated as an ordinary commit of its stated type (edge case 4).
- [ ] T018 [P] Documentation per repo governance: record the release pipeline, the commit-lint gate, and the wheel-as-release-asset retrieval in `AGENTS.md`/`README.md`, with a `CHANGELOG.md` entry following the repo's Keep-a-Changelog conventions (issue-authorized, newest-first, fingerprint-free).
- [ ] T019 Run all five `quickstart.md` scenarios end-to-end against a real merge → release cycle on a scratch branch, including FR-007 repeatability (identical main states → identical version, metadata, libraries, notes) — record the verification per the repo's rule-1 discipline (evidence in the MR description).

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies — start immediately.
- **Foundational (Phase 2)**: depends on Phase 1 — BLOCKS all user stories.
- **US1 (Phase 3)**: after Phase 2. No story dependencies.
- **US2 (Phase 4)**: after **US1** (the library snapshot commits inside the release flow US1 creates).
- **US3 (Phase 5)**: after Phase 2 only — fully independent of US1/US2 (different pipeline lane).
- **US4 (Phase 6)**: after **US1** (notes derive from the release decision).
- **Polish (Phase 7)**: after all user stories.

### Within Each User Story

- Tests first, red-verified, then implementation.
- Config before scripts before CI wiring.
- Story checkpoint verified before moving on.

### Parallel Opportunities

- T002 ∥ T003 (foundational, different files).
- T004 (US1 tests) ∥ T009 (US2 tests) ∥ T012 (US3 pinning) once foundational completes — different test files.
- T016 ∥ T017 ∥ T018 (polish, different concerns/files).
- US3 (Phase 5) can run entirely parallel to US1/US2.

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 + Phase 2 → foundation ready.
2. Phase 3 (US1) → a merge produces a versioned wheel release.
3. **STOP and VALIDATE**: US1 independent test + quickstart Scenarios 2–3.

### Incremental Delivery

Each story adds value without breaking the previous: US1 (wheel) → US2 (libraries) → US3 (enforcement) → US4 (notes) → polish (atomicity/edge cases). All FR-009 boundaries hold throughout: the four quality gates remain the merge gate; release runs post-merge only.

---

## Notes

- All work lands in `drawio-lib-gen` as conventional-titled commits on `agent/N-*` branches → MRs → the four-gate pipeline (which US3 extends with commit-lint).
- The existing 318-test suite must stay green at every checkpoint.
- Never push to main directly; merges via the established review flow.
