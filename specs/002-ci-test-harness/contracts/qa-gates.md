# QA Gates Contract: drawio-lib-gen

**Feature**: 002-ci-test-harness | **Date**: 2026-12-20 | **Spec**: [spec.md](../spec.md)

The project's interfaces for this feature are the CI job, the local commands, and
the enforcement policy. One source of truth (`pyproject.toml`) serves both CI and
local parity (FR-007).

## CI job

```text
.gitlab-ci.yml → job "quality" (single job, four steps)
```

| Step | Gate | Command (identical locally) |
|------|------|------------------------------|
| test | tests | `hatch run test` (pytest) |
| types | type safety | `hatch run types:check` (mypy, standard strict-ish per spec FR-003) |
| lint | lint + docstrings | `hatch run lint` (ruff check: defaults + pydocstyle `google` convention) |

Pipeline-source rules: the job runs in `merge_request_event` pipelines and
non-protected-branch `push` pipelines only; protected-ref pushes create no
pipeline under `workflow:rules`, and the job never runs on protected refs
(T005, !34 review). It MUST NOT run for `trigger`-source pipelines (fullsend
control-plane, FR-009). Runner tag: `itup-alm-x86`.

## Local commands

| Command | Meaning |
|---------|---------|
| `hatch run qa` | all gates in CI order — the one documented command (FR-007) |
| `hatch run test` | tests gate alone |
| `hatch run types:check` | type gate alone |
| `hatch run lint` | lint + docstring gate alone |

Exit semantics: 0 = gate green; non-zero = violations, each identified by file,
line, and rule (FR-008). A gate failure anywhere fails the whole command.

## Configuration locations

- ruff: `pyproject.toml` `[tool.ruff]` — default rules + `[tool.ruff.lint.pydocstyle] convention = "google"`, `target-version = "py312"`
- mypy: `pyproject.toml` `[tool.mypy]` — `disallow_untyped_defs` for `src/` and `tests/`, `python_version = "3.12"` (owner decision 2026-12-23, #48: floor = 3.12; pinning makes gate semantics identical on the 3.12 CI image and newer local interpreters), defaults otherwise
- pytest: existing `[tool.hatch.envs.test]`
- Exclusions: none by policy — the icon tree (`Icons/`) and generated drawio XML are
  not Python and are naturally out of scope; no per-file suppressions exist

## Enforcement policy (Stage 2, applied via GitLab API)

| Setting | Value |
|---------|-------|
| Protected branch | `main`: push access = none, merge access = maintainers |
| Merge check | `only_allow_merge_if_pipeline_succeeds = true` |
| Precondition | feature-001's failing-first wave merged; main's suite green |

**Guarantees**: merges to main require all four gates green (SC-001); direct pushes
are rejected (FR-011, SC-006); full-gate runs report their elapsed time against the
5-minute target without failing on it (FR-010 as amended 2026-12-20, MR !19 —
observed, not enforced).
