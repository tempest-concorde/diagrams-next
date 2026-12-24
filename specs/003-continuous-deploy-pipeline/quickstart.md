# Quickstart: Continuous Deploy Pipeline (003)

Runnable validation scenarios proving the pipeline works end-to-end. Prerequisites: the drawio-lib-gen repo, CI access, `hatch`, `git`.

## Scenario 1 — Conventional-commit enforcement blocks a bad merge

1. Open an MR whose latest commit title is `updated stuff`.
2. Wait for the MR pipeline; the commit-lint job fails, naming the commit and the expected pattern.
3. The MR cannot merge (pipelines-must-succeed). Retitle the commit `fix: ...` and re-push — the job passes and the merge unblocks.

**Expected**: non-conventional titles are unmergeable; conventional ones pass. See [contracts/release.md](contracts/release.md#conventional-commit-enforcement-mr-pipeline-blocking).

## Scenario 2 — A `feat:` merge produces a full release

1. On main's current head, note the latest tag (`git describe --tags`).
2. Merge an MR containing a `feat:` commit (quality gates green, commit-lint green).
3. Watch the push-to-main pipeline: release decision derives minor+1; the wheel builds; the libraries regenerate and byte-verify; the release commit lands (version bump + library snapshot + CHANGELOG); the tag is created; the GitLab release publishes with the wheel attached and notes generated.
4. Verify: the release page for the new tag shows the wheel asset; `git checkout vX.Y.Z` then regenerate (`hatch run drawio-lib-gen Icons -o out`) — the committed libraries match `out` byte-for-byte; the version in `__about__.py` equals the tag.

**Expected**: end-to-end, zero manual version edits. See [data-model.md](data-model.md#state-transitions-pipeline-stages).

## Scenario 3 — A `docs:` merge produces no release

1. Merge an MR containing only `docs:` commits.
2. The release decision records skipped and exits green: no new tag, no release object, no version bump.

**Expected**: no-op merges stay no-ops. See [contracts/release.md](contracts/release.md#release-decision-push-to-main-post-merge).

## Scenario 4 — Release failure leaves no partial state

1. Simulate a registry/asset-upload failure (e.g., revoke the job token's scope in a scratch project).
2. The pipeline fails at the asset stage; verify no tag exists for the would-be version, no release object, and `pip`-style retrieval is impossible.
3. Re-run on the same commit after restoring the token — the release completes with the same derived version.

**Expected**: atomicity per FR-008. See [contracts/release.md](contracts/release.md#failure-semantics-fr-008).

## Scenario 5 — Reproducibility oracle per release

1. `git checkout` any release tag.
2. `hatch run test` (the full suite green) and regenerate the libraries.
3. `git status` — clean; the committed snapshot equals the fresh output.

**Expected**: SC-003 guaranteed per release, the same oracle the suite pins.
