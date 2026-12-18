# diagrams-next Constitution

diagrams-next builds repeatable workflows for diagrammatic content. This constitution governs
how that capability is built: by AI agents, test-first, in small composable parts.

## Core Principles

### I. Agentic SDLC (Fullsend)

Development is executed by AI agents at maximum autonomous velocity ("fullsend"). The Git
repository is the single source of truth and the audit trail.

- MUST: every unit of work lands in the repository as a commit whose message states intent.
- MUST NOT: leave completed work uncommitted, or let work exist only in an agent's context.
- Consequence, accepted: mistakes will be made fast. They are reverted forward in the repo,
  never hidden.

### II. Repeatable Workflows First

Unconstrained agent improvisation is a failure mode. Repeatable, generalizable automation
comes before feature work that depends on it.

- MUST: any capability performed more than once is captured as a repeatable workflow
  (script, template, or documented pipeline) before agents iterate further on it.
- MUST: every workflow runs from a clean environment with no tribal knowledge required.
- Rationale: unconstrained agents drift; automation does not.

### III. Test-First, Always (NON-NEGOTIABLE)

Test-driven development is fundamental to the approach: test first, test always, test after.

- MUST: tests are written before the code they justify (red-green-refactor).
- MUST: the full test suite passes before any commit.
- MUST: any reported defect gets a failing test before its fix.

### IV. Componentized Capability

Capability is delivered as small, usable components, not "going for gold" monoliths.

- MUST: each component is independently usable and independently testable.
- MUST: a change that delivers more than one capability is split into more than one change.
- SHOULD: compose components into larger capability only after each part works alone.

### V. Opinionated by Default

Opinionation is acceptable and preferred. Concrete capability beats flexible abstraction.

- MUST: when options are equal, pick one and hard-code the default.
- MUST NOT: add options, hooks, or configuration that nobody has asked for (YAGNI).
- Rationale: an opinionated tool that works today outranks a neutral tool that works never.

## Agentic Delivery Constraints

Operational rules for fullsend work that go beyond the individual principles.

- Agents proceed without per-step human approval; humans govern asynchronously through the
  repository (reviews, issues, this constitution).
- Commits are kept small so review and revert are cheap.
- An agent that breaks shared code repairs the root cause or reverts within the same unit of
  work; symptom-only patches are not acceptable.
- Anything not expressible as a repeatable workflow or a tested component is out of scope
  until it is.

## Quality Gates

Every change passes these gates before it is considered done.

- Test gate: production code ships with tests written first; the suite is green after the change.
- Repeatability gate: identical inputs to a workflow produce identical outputs on a clean run.
- Component gate: a component is done when it is usable alone, tested, and documented in-repo.

## Governance

- This constitution supersedes ad-hoc practice; conflicts resolve in its favor.
- Amendments: propose a change to this file. Versions follow semantic versioning — MAJOR for
  principle removal or redefinition, MINOR for a new principle or material expansion, PATCH
  for clarification. Dates are ISO-8601 (YYYY-MM-DD).
- Compliance: agents self-check every commit against this constitution; humans review
  asynchronously via the repository record.
- Feature intent lives in `specs/` (via `/speckit.specify`), not in this document.

**Version**: 1.0.0 | **Ratified**: 2026-12-18 | **Last Amended**: 2026-12-18
