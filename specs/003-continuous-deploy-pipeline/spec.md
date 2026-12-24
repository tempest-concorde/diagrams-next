# Feature Specification: Continuous Deploy Pipeline

**Feature Branch**: `003-continuous-deploy-pipeline`

**Created**: 2026-12-24

**Status**: Draft

**Input**: User description: "Create a continuous deploy pipeline that version controls the following artifacts: 1. the wheel itself 2. The libraries that are produced by the wheel. Make sure that python semantic release or similar are used to manage the release process and conventional commits are enforced for the PR (either via squash merge or for each commit on the merge)"

The drawio-lib-gen tool (gitlab.cee.redhat.com/chbutler/drawio-lib-gen) already builds a wheel and regenerates its 20 committed drawio libraries byte-for-byte on every change. Today those artifacts are version-controlled only implicitly — the version number in the package metadata is bumped by hand, the libraries ride along in whatever commits touch them, and there is no release gate: nothing enforces that a merge produces a coherent, versioned, published release of both the tool and its outputs. This feature makes releasing a first-class, automated, version-controlled pipeline: merges that pass the quality gates produce a semantically-versioned release of the wheel AND a matching, committed snapshot of the generated libraries, with release automation driven by conventional commits and conventional commits enforced on every merged change.

## Clarifications

### Session 2026-12-24

- Q: Should the built wheel binary itself be committed into the repository, or published to a package registry with the release tag as its version-control record? → A: The wheel is placed as a **GitLab release asset** — attached to the release object for its tag, not published to a package index, not committed to the repo.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - A merge becomes a versioned wheel release (Priority: P1)

A maintainer merges a change into the main branch. The release automation inspects the merged commits' conventional-commit types (feat, fix, BREAKING CHANGE, etc.) and derives the next semantic version for the wheel accordingly — a feature commit bumps the minor, a fix bumps the patch, a breaking change bumps the major. The wheel is built with that version stamped into its package metadata, and the release is published as a versioned, retrievable artifact tagged in the repository. The maintainer never edits a version number by hand.

**Why this priority**: The wheel is the tool's primary deliverable. Without automated, semantic versioning of the wheel, every downstream consumer depends on hand-bumped versions that drift and conflict with the committed libraries. This is the core of "version control the wheel itself."

**Independent Test**: Can be fully tested by merging a `feat:` change and observing a new minor-versioned wheel artifact published with that version in its metadata, without any manual version edit.

**Acceptance Scenarios**:

1. **Given** the current released version is 0.3.0, **When** a merge containing a `feat:` commit lands on main, **Then** the pipeline builds and publishes a wheel versioned 0.4.0, tagged as a release.
2. **Given** the current released version is 0.4.0, **When** a merge containing only `fix:` commits lands, **Then** the next wheel is 0.4.1.
3. **Given** a merge containing `BREAKING CHANGE`, **When** the release runs, **Then** the major version bumps and the changelog records the breaking change.
4. **Given** a merge containing only commits that do not change the tool's behavior (e.g., `docs:` or `test:`), **When** the release decision runs, **Then** no new wheel version is published.

---

### User Story 2 - The generated libraries are versioned with each release (Priority: P1)

The drawio libraries the tool produces (the 20 `Red Hat *.xml` files and the run summary) are regenerated and committed as part of each release, so that every wheel version has a matching, reproducible snapshot of its outputs in the repository. Anyone checking out a release tag finds the exact libraries that version produces — the artifacts, not just the code, are under version control.

**Why this priority**: The libraries are the tool's second deliverable and the thing end users actually load into drawio. Versioning them alongside the wheel is the other half of the user's explicit ask, and it is independently valuable: the committed libraries are the reproducibility oracle the existing test suite already pins.

**Independent Test**: Can be fully tested by checking out a release tag, running the tool's documented regeneration, and confirming the committed libraries match byte-for-byte.

**Acceptance Scenarios**:

1. **Given** a release is cut, **When** the pipeline finishes, **Then** the repository at the release tag contains the regenerated libraries matching that wheel version's output.
2. **Given** a change alters generation output (a new icon, a parsing fix), **When** the release commits the regenerated libraries, **Then** the library diff is part of the release record and reproducible from the tag.
3. **Given** a change that does not alter generation output, **When** the release runs, **Then** the committed libraries are byte-identical to the previous release's (no spurious diffs).

---

### User Story 3 - Conventional commits are enforced on merges (Priority: P2)

Every change reaching main arrives as a merge whose commits follow the conventional-commit format — either one conventional commit per merged change (squash) or every commit on the merge validated individually. A merge carrying a non-conventional commit message is rejected before it lands, so the release automation's version derivation always has well-formed input and the commit history stays machine-readable.

**Why this priority**: The semantic release process is only as reliable as the commit messages it parses. Enforcement turns the format from convention into guarantee; without it, releases mis-bump or stall on unparseable history.

**Independent Test**: Can be fully tested by attempting a merge with a non-conventional commit title and observing it rejected, and a conventional one accepted.

**Acceptance Scenarios**:

1. **Given** an MR whose commits all carry conventional titles (`feat:`, `fix:`, `docs:`, …), **When** it merges, **Then** the merge succeeds and the release automation reads every commit.
2. **Given** an MR containing a commit titled `updated stuff`, **When** the merge is attempted, **Then** the merge is rejected with a message naming the offending commit and the expected format.
3. **Given** squash merges are the configured strategy, **When** an MR merges, **Then** the single resulting commit carries a conventional message validated against the same rule.

---

### User Story 4 - Releases carry a generated changelog (Priority: P3)

Each release publishes human-readable release notes derived from the conventional commits since the last release, so maintainers and consumers can see what changed without diffing the repository. The generated notes compose with the repository's existing Keep-a-Changelog discipline rather than fighting it.

**Why this priority**: Valuable but derived — once commits are conventional and versions are automated, the changelog is a formatting step, and the repository already maintains a curated changelog that the automation must compose with (extend, not duplicate).

**Independent Test**: Can be fully tested by cutting a release and reading the published notes against the merged commits since the prior tag.

**Acceptance Scenarios**:

1. **Given** two releases, **When** the second is published, **Then** its notes list the feat/fix commits between the tags, grouped by type.
2. **Given** the repository's curated changelog, **When** the automation writes release notes, **Then** the curated changelog remains the canonical record and is updated or referenced, not overwritten or contradicted.

---

### Edge Cases

- What happens when a release runs but the regenerated libraries differ from what the suite pinned (generation drift)? The release must fail loudly rather than commit unverified artifacts — the existing reproducibility gates are the oracle.
- What happens when the release automation cannot determine the last released version (fresh repository, deleted tag)? It must fail closed with a clear error, not silently restart at 0.0.1.
- What happens when two merges land close together and both trigger release runs? Releases must serialize or supersede safely — a release's version must never be derived from a partially-updated main.
- What happens when a merge is conventional but its body is empty or malformed (no description, bad scope)? Title conformance is the enforceable surface; the version derivation treats missing descriptions as ordinary commits of their stated type.
- What happens when a release tag already exists for a derived version (re-run after failure)? The run is idempotent or fails with a clear conflict error, never silently overwriting a published tag.
- What happens when the wheel build fails mid-release? No library commit, no tag, no published notes — the release is atomic or cleanly resumable.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The pipeline MUST derive the next semantic version of the wheel from the conventional-commit types of the merged changes since the last release (feat → minor, fix → patch, BREAKING CHANGE → major; no release-triggering commits → no release).
- **FR-002**: The pipeline MUST build the wheel with the derived version stamped in its package metadata and attach it as an asset of the GitLab release for its tag — the release object is the consumer's retrieval point; the wheel is not published to any package index and not committed to the repository.
- **FR-003**: Each release MUST commit the regenerated drawio libraries (the library files and the run summary) so the release tag contains the exact artifacts that wheel version produces; artifact regeneration must be verified byte-for-byte against the tool's output before commit.
- **FR-004**: The repository MUST enforce conventional-commit message format on all commits reaching main — via squash-merge validation of the squashed title or per-commit validation of every commit on the merge — rejecting non-conforming merges before they land.
- **FR-005**: The enforcement rule MUST accept the conventional-commit types the release automation parses and MUST reject merges whose commits do not match `type(scope)?: description` form.
- **FR-006**: Each release MUST publish human-readable release notes derived from the commits since the previous release, grouped by commit type, composing with (not duplicating or contradicting) the repository's curated changelog.
- **FR-007**: The release pipeline MUST be repeatable from a clean environment: identical main states produce identical release outcomes (version, wheel metadata, committed libraries, notes), with no manual steps.
- **FR-008**: A failed release MUST leave no partial state visible to consumers (no orphan tag, no unversioned wheel, no unverified library commit); failures are loud and resumable.
- **FR-009**: The release automation MUST NOT alter the repository's existing quality gates (the four-gate pipeline remains the merge gate; release work runs after merge on main, or as a post-merge stage, per the existing pipeline structure).
- **FR-010**: Release-triggering MUST be driven by commit content (conventional types), not by manual version edits; the package version file becomes an output of the pipeline, not an input.

### Key Entities *(include if feature involves data)*

- **Release**: a semantic version, its published wheel artifact, its committed library snapshot, its tag, and its generated notes; derived from the set of conventional commits since the prior release.
- **Wheel Artifact**: the distributable package of the tool; its version is the release version stamped at build time; attached to its release as a downloadable asset.
- **Library Snapshot**: the committed set of generated drawio library files and run summary that the release's wheel version produces; byte-reproducible from the release tag.
- **Commit (conventional)**: `type(scope)?: description` with optional body/footer; the type drives version derivation; the enforced input surface of the whole pipeline.
- **Release Tag**: the repository marker binding a version to its commit, wheel, and libraries; the reproducibility entry point for consumers.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Every merge to main produces a coherent release decision within the pipeline's normal run: either a published, semantically-correct release (wheel + libraries + notes + tag) or a documented no-release outcome — with zero manual version edits by maintainers.
- **SC-002**: 100% of commits on main carry conventional-commit format; a non-conventional merge attempt is rejected before landing (verifiable by inspecting main's history and by the rejection scenario).
- **SC-003**: For any release tag, a clean-checkout regeneration of the libraries reproduces the committed artifacts byte-for-byte (the existing reproducibility oracle, now guaranteed per release).
- **SC-004**: A maintainer can determine what any release changed by reading its generated notes, without diffing the repository — notes cover 100% of release-triggering commits since the prior tag.
- **SC-005**: Release outcomes are repeatable: the same main state always yields the same version, metadata, and notes (identical inputs → identical outputs, per the constitution's repeatability gate).

## Assumptions

- The four-gate quality pipeline and its pipelines-must-succeed enforcement remain the merge gate; the release pipeline runs post-merge (on main), not as an additional merge requirement (FR-009's boundary).
- The repository's GitLab CI is the execution environment for the release stages; the specific release tooling (python-semantic-release or an equivalent with the same semantics) is a plan-level choice — the spec requires the behavior, not the brand.
- The curated Keep-a-Changelog file remains canonical for human-readable history; generated release notes compose with it (extend or reference), per US4.
- The 20 committed libraries and run summary continue to live at the repository root as the reproducibility oracle; the release snapshot commits there, not to a new location.
- Conventional-commit enforcement targets merges to main only; other branches may carry any message shape.
- The built wheel attaches to the GitLab release object as a release asset (owner clarification 2026-12-24); it is not published to a package index. GitLab's generic-package storage backs the asset upload, and the release page is the retrieval entry point.
