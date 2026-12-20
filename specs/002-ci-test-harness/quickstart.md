# Quickstart: CI Test Harness

**Feature**: 002-ci-test-harness | **Date**: 2026-12-20 | **Spec**: [spec.md](./spec.md)

Stage-wise validation scenarios proving the harness works end-to-end. Commands run
in the drawio-lib-gen repository; gate definitions live in
[contracts/qa-gates.md](contracts/qa-gates.md).

## Prerequisites

- A clone of drawio-lib-gen with [hatch](https://hatch.pypa.io/) installed
- GitLab access to view pipelines and branch settings

## Scenario 1 — Stage 1: gates run non-enforcing (SC-002, FR-001..005)

1. Open any MR or push any branch: the `quality` job runs and reports per-step
   red/green in the pipeline view.
2. Inject each violation on a branch and confirm its gate goes red naming file,
   line, and rule:
   - a failing assertion in any test → `test` step red
   - an untyped `def foo(x):` in `src/` → `types` step red
   - an unused import → `lint` step red
   - a public function with its docstring removed → `lint` step red (pydocstyle
     D-rule)
3. **Expected**: every violation is caught, yet nothing blocks — the branch's MR
   can still merge in Stage 1 (blocking flips in Stage 2).

## Scenario 2 — Stage 2: enforcement flips (FR-011, SC-006)

**Precondition: feature-001's failing-first wave has merged and main's suite is
green.**

1. Attempt a direct push to `main` — **rejected** by branch protection.
2. Open an MR with a deliberate gate violation — **cannot merge** (pipeline must
   succeed).
3. Remove the violation, push — the pipeline goes green and the merge unblocks.

## Scenario 3 — Stage 3: remediation brings main green (FR-006 as rolled out)

1. Confirm the gate-scoped remediation MRs (docstrings → types → lint) each turn
   their gate green repo-wide and merge cleanly under enforcement.
2. After the last one: `hatch run qa` on a fresh clone of `main` exits 0 — all four
   gates green, matching CI (SC-004).

## Scenario 4 — Local parity (FR-007, SC-004)

```shell
cd drawio-lib-gen
hatch run qa
```

**Expected**: identical verdicts to the CI `quality` job, in the same order
(test → types → lint), with actionable file/line/rule output on failure.

## Scenario 5 — Full-run performance (FR-010, SC-003)

Check the pipeline duration of a full `quality` run: **under 5 minutes** end to end
on the project's runners.

## Scenario 6 — Fullsend coexistence (FR-009)

Confirm in `.gitlab-ci.yml` pipeline history that trigger-source pipelines
(fullsend dispatch) run only the dispatcher job — the `quality` job never appears on
them, while ordinary push/MR pipelines always include it.
