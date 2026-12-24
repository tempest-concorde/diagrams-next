# Tasks: Rework Icon Structure Support

**Input**: Design documents from `specs/001-rework-icon-structure/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/cli.md, quickstart.md

**Tests**: Test tasks ARE included — the constitution (principle III, non-negotiable)
mandates test-first development. Within each story, write tests first and confirm they
FAIL before implementation.

**Organization**: Tasks grouped by user story (spec.md P1–P3) plus setup, foundational,
and polish phases.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

Unless a path starts with `specs/`, all paths are relative to the **drawio-lib-gen
repository root** (gitlab.cee.redhat.com/chbutler/drawio-lib-gen) — the implementation
repo per plan.md. Governance/spec paths under `specs/` are relative to diagrams-next.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Branch, test tooling, and shared constants.

- [x] T001 Create feature branch `001-rework-icon-structure` from `main` in the
  drawio-lib-gen repository and open a GitLab issue tracking the re-engineering,
  per plan.md § Implementation & Delivery Workflow (issues-first)
- [x] T002 [P] Add a hatch test environment with pytest to `pyproject.toml`
  (`[tool.hatch.envs.test]` with a `test = "pytest"` script)
- [x] T003 [P] Replace the legacy `colors` / `prefixes` / `selected_directories`
  constants in `src/drawio_lib_gen/__init__.py` with new shared constants: canonical
  colour tokens, category display names, and file-format suffixes per data-model.md
  `Library.colour_key` / `Icon.category`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The fixture tree every test-first task depends on.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [x] T004 [P] Create the fixture-tree core in `fixtures/icon-tree/`: icon directories
  covering all three naming schemas (`Icon-Red_Hat-<Name>-A-<Colour>-RGB`,
  `icon-<name>-<colour>-RH`, `rh-icon-<name>-<colour>`) with SVG + PNG size variants,
  and icons carrying each odd colour token (`whte`, `dark`, `light`, `standard`,
  `reverse`) per research.md R3
- [x] T005 [P] Create the fixture-tree edge cases in `fixtures/icon-tree/`: a stray
  non-image file (`.mkv`), a PNG-only directory, an empty directory, and a
  duplicate-title pair (one identical-asset pair, one different-asset pair) per
  data-model.md `Icon.collision_group`

**Checkpoint**: Foundation ready — user story implementation can now begin in parallel.

---

## Phase 3: User Story 1 - Regenerate Complete Libraries from the New Structure (Priority: P1) 🎯 MVP

**Goal**: Running the generator against the replicated icon tree produces drawio
libraries capturing every icon directory that has an SVG.

**Independent Test**: Run the generator on the icon tree; every icon directory with at
least one SVG appears in at least one library; libraries load in drawio.

### Tests for User Story 1 (write first — must FAIL)

- [x] T006 [P] [US1] Write `tests/unit/test_discovery.py`: icon directories discovered
  structurally with identity = directory (data-model.md `Icon.directory`); captured
  requires ≥1 SVG (data-model.md `Icon.assets`); format classified svg/png/other with
  junk skipped (data-model.md `IconAsset.format`); arbitrary nesting, PNG-only
  directories, and empty directories handled per spec.md edge cases
- [x] T007 [P] [US1] Write `tests/unit/test_mapping.py`: all three naming schemas
  resolve to (icon, colour token) with the token kept as found — never remapped, and
  `standard` NOT folded into a coloured bucket (data-model.md
  `IconAsset.colour_key`; regression vs old `io.py`); product classification via the
  mapping list with default `red_hat_icons` and reported assignment (data-model.md
  `Icon.category`, `ProductMapping.names`); title normalization; collision resolution
  by byte-diff — identical merge, different disambiguate (data-model.md
  `Icon.collision_group`)
- [x] T008 [P] [US1] Write `tests/unit/test_render.py`: entries carry
  `{title, aspect:"fixed", w, h, data:image/svg+xml;base64}` with dimensions from the
  SVG viewBox (data-model.md `LibraryEntry`, `IconAsset.width`/`IconAsset.height`);
  library filename `<Category> - <token>.xml` and entries sorted by title
  (data-model.md `Library.filename`, `Library.entries`)
- [x] T009 [P] [US1] Write `tests/integration/test_e2e.py`: end-to-end over
  `fixtures/icon-tree/` — every SVG-bearing fixture directory yields ≥1 entry, run
  exits 0, edge-case directories surface per quickstart.md scenario 5

### Implementation for User Story 1

- [x] T010 [US1] Implement `src/drawio_lib_gen/discovery.py` until T006 is green
- [x] T011 [US1] Implement `src/drawio_lib_gen/mapping.py` and the product list
  `src/drawio_lib_gen/data/products.txt` until T007 is green
- [x] T012 [US1] Implement `src/drawio_lib_gen/render.py` (absorbing `mxfile.py` and
  `svg.py`; delete both) until T008 is green
- [x] T013 [US1] Rewire `src/drawio_lib_gen/cli/__init__.py` to orchestrate
  discovery → mapping → render per contracts/cli.md (arguments, defaults, exit
  codes); delete the obsolete `io.py` and `script.py` until T009 is green
- [x] T014 [US1] Regenerate the production libraries against `Icons/` and update the
  committed `Red Hat *.xml` files at the repo root (the deliverable users download);
  spot-check load in drawio (SC-002) and record the run summary counts

**Checkpoint**: User Story 1 fully functional and independently testable.

---

## Phase 4: User Story 2 - Repeatable Regeneration from a Clean Checkout (Priority: P2)

**Goal**: A maintainer regenerates all libraries from a fresh clone via one documented
command; identical inputs produce identical outputs.

**Independent Test**: From a fresh clone, follow the README verbatim — libraries are
generated without manual intervention; two runs produce identical files.

### Tests for User Story 2 (write first — must FAIL)

- [x] T015 [P] [US2] Write `tests/integration/test_determinism.py`: two consecutive
  runs over `fixtures/icon-tree/` produce byte-identical library files and summary
  (SC-003; data-model.md `Library.entries` ordering guarantee)

### Implementation for User Story 2

- [x] T016 [US2] Enforce deterministic ordering in `src/drawio_lib_gen/render.py`
  (sorted entries, fixed library emission order, stable summary path) until T015 is
  green
- [x] T017 [US2] Rewrite `README.md`: drop the Google Drive legacy instructions; add
  the single regeneration command, fixture-based test run, and usage per
  contracts/cli.md and quickstart.md (FR-010, SC-005)
- [x] T018 [US2] Verify the clean-checkout path end-to-end (`hatch run test`,
  `hatch run drawio-lib-gen ...`) and close any pyproject.toml gaps found

**Checkpoint**: User Stories 1 and 2 both work independently.

---

## Phase 5: User Story 3 - Coverage Visibility (Priority: P3)

**Goal**: Every run produces a JSON run summary plus console view; gaps are visible,
never silent.

**Independent Test**: Introduce a known junk file and an unmappable icon into a copy of
the tree; the run completes and the summary lists both with reasons.

### Tests for User Story 3 (write first — must FAIL)

- [x] T019 [P] [US3] Write `tests/unit/test_report.py`: summary counts satisfy
  `found = captured + skipped`; unused files aggregated by reason; unparseable names
  and non-image files itemized; non-canonical tokens, collisions, and product
  assignments listed (data-model.md `RunSummary` fields)
- [x] T020 [P] [US3] Write `tests/integration/test_coverage.py`: `icons_captured`
  equals the number of SVG-bearing directories in the fixture tree (SC-001;
  quickstart.md scenario 3)

### Implementation for User Story 3

- [x] T021 [US3] Implement `src/drawio_lib_gen/report.py` (JSON artifact + rich
  console view) until T019 is green
- [x] T022 [US3] Wire the report into `src/drawio_lib_gen/cli/__init__.py` with the
  `--summary` option per contracts/cli.md until T020 is green

**Checkpoint**: All user stories independently functional.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Delivery on GitLab per plan.md § Implementation & Delivery Workflow.

- [x] T023 Raise/refresh GitLab issues for each completed story slice (US1–US3) and
  cross-reference the commits that close them in the drawio-lib-gen repository
- [x] T024 Push the feature branch and open a merge request on
  gitlab.cee.redhat.com/chbutler/drawio-lib-gen referencing the issues and
  `specs/001-rework-icon-structure/spec.md` (FR-011, SC-006)
  *(superseded: the per-issue agent-branch model replaced the single
  feature-branch delivery — the work landed as per-issue MRs !2–!94,
  all merged to drawio-lib-gen main; FR-011/SC-006 satisfied by that flow)*
- [x] T025 Run the monitoring loop over the open MRs (`glab mr view` / GitLab API):
  review state, diffs, and pipeline results; post feedback to the MR/issues; consume
  the feedback in follow-up commits; iterate until mergeable
- [x] T026 [P] Bump the version in `src/drawio_lib_gen/__about__.py` and run the full
  quickstart.md validation pass (scenarios 1–5)
- [x] T027 Sync the governance record: commit any spec/plan/tasks updates in
    diagrams-next (`specs/001-rework-icon-structure/`)
    *(complete: the outer loop synced continuously — FR-002/SC-001 amendment,
    py312 floor, colour_key rename, symlink notes, and this ledger)*

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately.
- **Foundational (Phase 2)**: Depends on Phase 1 — **BLOCKS all user stories**.
- **User Stories (Phases 3–5)**: Depend on Phase 2. Can proceed in parallel if staffed,
  or sequentially P1 → P2 → P3.
- **Polish (Phase 6)**: Depends on the stories being complete; T023–T025 are the
  delivery loop and must precede merge.

### User Story Dependencies

- **US1 (P1)**: Starts after Phase 2. No dependencies on other stories.
- **US2 (P2)**: Starts after Phase 2. T016/T017 build on US1's render/CLI but are
  independently verifiable.
- **US3 (P3)**: Starts after Phase 2. T022 wires into the CLI built in US1.

### Within Each User Story

- Tests MUST be written and FAIL before implementation (constitution III).
- Test → implementation pairs: T010 depends on T006; T011 on T007; T012 on T008; T013
  on T009; T016 on T015; T021 on T019; T022 on T020.
- Story complete before moving to the next priority.

### Parallel Opportunities

- T002 and T003 (different files, Phase 1).
- T004 and T005 (different fixture directories).
- T006–T009 are all test-writing tasks in different files — fully parallel.
- T010–T012 can run in parallel once their paired tests exist (different modules).
- T015–T020 test-writing tasks run in parallel across stories.

---

## Parallel Example: User Story 1

```bash
# Launch all US1 test-writing tasks together:
Task: "test_discovery.py"      # T006
Task: "test_mapping.py"        # T007
Task: "test_render.py"         # T008
Task: "test_e2e.py"            # T009

# Then implement in parallel (different modules):
Task: "discovery.py"           # T010
Task: "mapping.py"             # T011
Task: "render.py"              # T012
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 (Setup) and Phase 2 (Foundational).
2. Complete Phase 3 (US1).
3. **STOP and VALIDATE**: regenerate libraries, load them in drawio, verify every
   SVG-bearing directory is captured.
4. The regenerated `Red Hat *.xml` files are the shippable deliverable.

### Incremental Delivery

1. Setup + Foundational → foundation ready.
2. US1 → complete capture, the core value (MVP).
3. US2 → repeatable/deterministic regeneration, clean-checkout docs.
4. US3 → coverage visibility via the run summary.
5. Polish → GitLab issues/MR/monitoring loop → merge.

---

## Notes

- [P] tasks = different files, no dependencies.
- [Story] labels map tasks to spec.md user stories for traceability.
- Verify tests fail before implementing; commit after each task (constitution I).
- Every unit of work lands as a commit referencing its GitLab issue where one exists.
- Old code (`io.py`, `script.py`, `mxfile.py`, `svg.py`, legacy constants) is deleted,
  not left alongside the replacement (constitution IV/V).

## Phase 7: Convergence

- [x] T028 Extend `fixtures/icon-tree/` with the two production layouts it does not yet
  cover — a grouping folder with nested icon dirs (e.g.
  `Icons/Icons/Buildings and industries/Barn (agriculture)/`) and a UI-icons-style flat
  dir (loose `rh-ui-icon-*.svg` with no colour tokens, plus hyphenated PNG size suffixes
  like `.Extra-small-icon.png`) — and update `tests/unit/test_fixtures.py` to pin them
  per FR-001/FR-002 (partial)
  *(delivered via T032 (#29/MR !12): the fixture tree carries the nested
  grouping layout and the UI-icons flat dir; 13 fixture tests pin both)*
- [x] T029 Define and test-pin the `Icons/UI icons` handling rule — captured per FR-002
  (SVG-bearing dir ⇒ ≥1 entry), colour tokens unparsed ⇒ reported per FR-004, target
  library rule made explicit in mapping — before T011 is implemented (missing)
  *(superseded by the owner amendment of 2026-12-20 and delivered via T031
  (#28/MR !56): `Icons/UI icons` and `Icons/Social media icons` are explicitly
  EXCLUDED from capture (data-driven name-based pruning), itemized under
  `symlinked_directory`-style reasons in the run summary, and test-pinned
  (`test_excluded_subtree_list_loads_exactly_the_amended_names` et al.) — the
  handling rule is defined and pinned as exclusion, per the amended FR-002/SC-001)*
- [x] T030 Review the `__getattr__` deprecation shims re-exposing
  `colors`/`prefixes`/`selected_directories` in `src/drawio_lib_gen/__init__.py`: remove
  them or document why the extra compatibility surface is justified, per Constitution V
  and the plan's delete-not-alongside decision (unrequested)

## Phase 8: Convergence

- [x] T031 Implement explicit subtree exclusion per the user amendment of 2026-12-20:
  `Icons/UI icons` and `Icons/Social media icons` MUST be excluded from capture —
  shipped exclusion data alongside the tool, discovery skips them, and the run summary
  reports them as excluded (with dir/file counts). SC-001 denominator becomes 874
  SVG-bearing dirs (was 894) per FR-002 (as amended), FR-007 (missing)
- [x] T032 Adjust the fixture plan to the exclusion requirement (supersedes T028/#25):
  keep the grouping-folder fixture case (production
  `Icons/Icons/Buildings and industries/<Icon>/` nesting) and add small
  `Icons/UI icons/` + `Icons/Social media icons/` fixture subtrees that tests assert
  are EXCLUDED and reported — do not add UI-icons capture cases per FR-001 and the user
  amendment (partial)
- [x] T033 Mark T029 superseded: close GitLab issue #26 and record in tasks.md that
  the UI-icons capture rule is moot under the exclusion requirement (contradicts)
- [x] T034 Amend spec.md FR-002 and SC-001 to record the user amendment of 2026-12-20:
  the two named subtrees are explicitly excluded; the capture-all "no peripheral
  exclusions" wording is narrowed accordingly (contradicts)
