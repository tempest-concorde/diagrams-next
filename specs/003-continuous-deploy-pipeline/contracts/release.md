# Release Pipeline Contract

The continuous-deploy pipeline's externally observable behavior — what merges, commits, releases, tags, and artifacts MUST look like to consumers and to the repo's own governance. Implementation details live in tasks.md.

## Conventional-commit enforcement (MR pipeline, blocking)

- Every commit on an MR — except GitLab's generated merge-commit title — MUST match `^(feat|fix|docs|style|refactor|perf|test|build|ci|chore)(\([a-z0-9-]+\))?!?: .+`.
- `!` or a `BREAKING CHANGE:` footer marks a breaking change.
- An MR with any non-matching commit title is unmergeable (the job fails; pipelines-must-succeed blocks the merge). The failure output names the offending commit and the expected pattern.
- Known-generated titles exempt by exact match: `Merge branch .*` (GitLab merge commits). Fullsend's `chore: ...` titles pass naturally.

## Release decision (push to main, post-merge)

- Input: the conventional commits on main since the last `vX.Y.Z` tag.
- Derivation: `feat` → minor; `fix` and `perf` → patch; breaking (`!`/`BREAKING CHANGE:` or `BREAKING-CHANGE:` footer, blank-line separated) → major (0.x: minor until a 1.0 is declared, `major_on_zero = false`); all others (`chore`, `docs`, `test`, `ci`, `build`, `style`, `refactor`) → no release. *(Amended 2026-12-25: `perf` patches per the landed psr config — `patch_tags = ["fix", "perf"]`, pinned by T004's tests; footer semantics match the pinned parser 10.7.0.)*
- No triggering commits → the pipeline records a skipped decision and exits green. No tag, no artifacts.
- The release tooling's own commits (`chore(release): vX.Y.Z`) are excluded from subsequent derivation.

## Release artifacts (per release)

| Artifact | Where | Guaranteed |
|----------|-------|-----------|
| Wheel | Attached to the GitLab release for `vX.Y.Z` (release-asset download; not on any index, not in git) | Version in package metadata equals the tag |
| Library snapshot | Committed at the repo root on the release commit inside the tag | Byte-identical to a fresh regeneration from the tag (SC-003) |
| Version bump | `src/drawio_lib_gen/__about__.py` on the release commit | The single git-side version record; never hand-edited (FR-010) |
| Changelog | `CHANGELOG.md` section for the version + the GitLab release's generated notes | KaC format; composed with curated entries; no verification fingerprints (rule 1) |
| Tag | `vX.Y.Z` pointing at the release commit | Created once; never overwritten |

## Failure semantics (FR-008)

- Any release-stage failure leaves no consumer-visible partial state: no tag, no release object, no attached wheel.
- A failed run is resumable by re-running the pipeline on the same main commit; a derived version whose tag already exists fails closed with a conflict error.

## Boundaries (FR-009)

- The enforcement job joins the MR pipeline as a blocking gate stage; release stages run only on push-to-main and never on MRs.
- The four quality gates remain the merge gate, unchanged; the fullsend control-plane jobs (dispatch/poll/agent) are untouched.
