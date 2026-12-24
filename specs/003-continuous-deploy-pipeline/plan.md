# Implementation Plan: Continuous Deploy Pipeline

**Branch**: `003-continuous-deploy-pipeline` | **Date**: 2026-12-24 | **Spec**: [spec.md](./spec.md)

## Summary

drawio-lib-gen gains an automated release pipeline: every merge to main that passes the existing four-gate quality pipeline triggers a release decision derived from conventional commits (feat→minor, fix→patch, BREAKING→major; chore/docs/test→no release). A release builds the wheel with the derived version stamped in its metadata, publishes it to the GitLab package registry, regenerates and commits the 20 drawio libraries plus run summary as the release's artifact snapshot, tags the release, and publishes generated notes that compose with the curated changelog. Conventional-commit format is enforced on every commit reaching main (per-commit validation, matching the existing merge-commit flow), so the version derivation always has well-formed input. The package version file becomes a pipeline output, not a hand-edited input.

**Unclarified default resolved (2026-12-24)**: the wheel attaches to the GitLab release object as a release asset — not published to any package index, not committed to the repo (owner clarification). The enforcement strategy (per-commit vs squash) resolves in research.md; the recommendation is per-commit, matching the repo's existing merge-commit (non-squash) flow.

## Technical Context

**Language/Version**: Python 3.12 (the repo's floor, `requires-python >= 3.12`); the release tooling is CI-shell + Python tooling in the same version.

**Primary Dependencies**: `python-semantic-release` (or equivalent — resolved in research.md R1); `hatch` (existing build tooling); GitLab CI (`.gitlab-ci.yml`, the existing pipeline home); GitLab releases + the generic-package storage that backs release-asset uploads (`release-cli` / the releases API with the CI job token); the wheel attaches to the GitLab release, not to any package index.

**Storage**: Git (the repo: version file, tags, committed library artifacts) + GitLab release assets (wheel binaries, backed by the generic-package storage; retrieved from the release page). No database.

**Testing**: pytest (the existing 310-test suite + new tests for the release pipeline's decision logic and conventional-commit validation); text-pinned convention tests (the repo's established `test_ci_config.py`/`test_dispatch_guard.py` pattern) for CI-config and enforcement-rule invariants.

**Target Platform**: GitLab CI on `gitlab.cee.redhat.com` (the existing shared runners, `python:3.12-slim` image for gate/release jobs); consumers on any platform via `pip install` from the registry.

**Project Type**: CI/release pipeline for an existing Python CLI library (drawio-lib-gen).

**Performance Goals**: A release decision + build + publish + artifact commit completes inside the existing quality-job envelope (minutes, not hours); no merge waits on release work (release runs post-merge).

**Constraints**: FR-009 boundary — the existing four-gate quality pipeline remains the merge gate; release stages run post-merge on main and MUST NOT alter gate behavior or the fullsend control-plane dispatch jobs (the #70/#79 classes' docs record the boundary). The 15-minute job timeout applies to release jobs as to all others. Registry publishing uses the CI job token — no long-lived credentials.

**Scale/Scope**: One repository, one wheel, ~21 committed artifacts (20 libraries + run summary), releases at merge cadence (a few per day at fullsend velocity). No multi-repo orchestration.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Agentic SDLC (fullsend) | PASS | The feature IS repeatable pipeline work; every release lands as commits (version bump, artifacts, tag) with intent-stating messages. The loop can dispatch its implementation as issues. |
| II. Repeatable Workflows First | PASS | This is the canonical case: release work is currently manual/ad-hoc (hand-bumped versions) and becomes a workflow before anything depends on improvisation. Clean-environment repeatability is FR-007. |
| III. Test-First, Always | PASS | Enforcement rule, version-derivation logic, and artifact-commit verification all get tests written first (the repo's text-pin and mutation-test conventions carry it). |
| IV. Componentized Capability | PASS | Four independent components (version-decision, wheel-publish, artifact-commit, commit-enforcement) each usable/testable alone; US1–US4 map to independently deliverable slices. |
| V. Opinionated by Default | PASS | One enforcement strategy, one publication target, one versioning scheme — hard-coded defaults, no config surface nobody asked for. |

No violations. No complexity-tracking entries.

## Project Structure

### Documentation (this feature)

```text
specs/003-continuous-deploy-pipeline/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   └── release.md       # Phase 1 output: the release pipeline contract
└── tasks.md             # Phase 2 output (/speckit.tasks — NOT this command)
```

### Source Code (repository root, drawio-lib-gen)

```text
.gitlab-ci.yml                 # extended: post-merge release stages (release-decision,
                               #   build-publish, artifact-commit) + the enforcement job;
                               #   existing quality job and fullsend control-plane jobs untouched
.github/ or scripts/release/    # the release job's scripts (decision, verify, publish)
pyproject.toml                 # semantic-release config section; version source of truth
src/drawio_lib_gen/__about__.py  # version file — becomes a pipeline OUTPUT (FR-010)
tests/unit/test_release_decision.py   # version-derivation logic tests (written first)
tests/unit/test_commit_lint.py        # conventional-commit validator tests (written first)
tests/integration/test_release_pipeline.py  # end-to-end release scenario tests
```

**Structure Decision**: single-project layout (the repo's existing structure); release scripts live beside the CI wiring they serve; no new top-level packages — the pipeline is CI configuration plus small scripts plus tests, not product code.

## Complexity Tracking

> No constitution violations — nothing to justify.
