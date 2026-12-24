# Research: Rework Icon Structure Support

**Feature**: 001-rework-icon-structure | **Date**: 2026-12-18

Findings consolidate the Technical Context unknowns. All decisions were verified against
the actual replicated tree at `drawio-lib-gen/Icons/Icons/` and the existing source.

## R1: drawio library format

- **Decision**: Keep the existing `<mxlibrary>` format — a JSON array of entries
  `{title, aspect: "fixed", w, h, data: "data:image/svg+xml;base64,..."}` — as emitted
  today by `mxfile.py` + `svg.py`.
- **Rationale**: The shipped `Red Hat *.xml` libraries in the repo already load in drawio
  via File → Open Library, proving the format. No functional reason to change.
- **Alternatives considered**: mxGraphModel-style XML shapes (heavier, no added value);
  external URL references (breaks offline use and drawio portability).

## R2: Icon discovery for the new structure

- **Decision**: Discover icons structurally: every directory containing at least one SVG
  is an icon; its assets are that directory's files. Tolerate arbitrary nesting
  (including the `Icons/Icons/` double nesting). The directory is the icon's identity.
- **Rationale**: The new tree has no stable filename prefix (three schemas coexist:
  `Icon-Red_Hat-<Name>-A-<Colour>-RGB`, `icon-<name>-<colour>-RH`,
  `rh-icon-<name>-<color>`), but the one-icon-one-directory layout is consistent.
  Structural discovery makes "capture all" verifiable by counting directories.
- **Alternatives considered**: Filename-prefix matching (the old approach — fails the
  lowercase schemas); a hand-listed directory allowlist (the old `selected_directories` —
  pure tribal knowledge, forbidden by constitution II).

## R3: Colour token extraction

- **Decision**: Extract the colour token from the filename per schema (the token before
  `-RGB`, or the suffix in the lowercase schemas). Every distinct token found becomes its
  own library dimension — no aliasing, no remapping (clarification Q3). Expected tokens
  from the tree: Black, Red, White (canonical) and Whte, Dark, Light, Standard, Reverse
  (non-canonical, each producing e.g. `Red Hat Icons - whte.xml`).
- **Rationale**: The user explicitly chose own-file-per-token over alias tables; it is
  deterministic and reviewable via the run summary.
- **Alternatives considered**: Alias table (rejected by user); dropping unknown tokens
  (loses ~80 assets' variants, violates capture-all spirit).
- **Note**: The old code silently stripped `Standard` into the `colored` bucket — that
  behaviour is removed by this decision.

## R4: Product classification

- **Decision**: Ship a product-name mapping list (`src/drawio_lib_gen/data/products.txt`,
  one matchable name per line). An icon whose normalized title matches the list goes to
  `Red Hat Products`; everything else goes to `Red Hat Icons`; assignments are reported
  in the run summary (clarification Q2).
- **Rationale**: The new tree carries no category field (the old `Technology_icon`
  prefix does not occur; only ~1 product-like name, "Satellite", exists among 533
  directories). A shipped list is repeatable and diffable, unlike LLM guessing or
  drive-by heuristics.
- **Alternatives considered**: Single unified catalogue (rejected by user); prefix-based
  detection (no usable prefix exists in the new tree).

## R5: Title collisions

- **Decision**: When two icon directories normalize to the same display title, compare
  their SVG assets byte-for-byte: identical assets merge into one entry; different assets
  stay as separate entries with disambiguated titles (distinguisher from the directory
  path). All outcomes are listed in the run summary (clarification Q4).
- **Rationale**: Zero data loss; the diff makes "same icon duplicated" vs "two icons
  sharing a name" a checkable fact instead of a guess.
- **Alternatives considered**: Keep-first / skip-duplicate (data loss); blind merge
  (conflates distinct icons).

## R6: Determinism

- **Decision**: Deterministic ordering everywhere: entries sorted by title within each
  library; libraries emitted in fixed (category, colour) order; stable JSON key order
  (the existing literal key order is kept); run summary written to a fixed path.
  Two runs on identical input must produce byte-identical libraries (SC-003, golden-file
  test).
- **Rationale**: Constitution II (repeatable workflows) and SC-003 both demand it;
  unordered directory walks would make output non-reproducible across machines.
- **Alternatives considered**: Relying on filesystem order (platform-dependent — fails
  SC-003).

## R7: Test strategy

- **Decision**: pytest, added to the project as a test dependency, with a committed
  fixture tree (`fixtures/icon-tree/`) containing a handful of icons that cover: all
  three naming schemas, every odd colour token, a junk non-image file, a PNG-only
  directory, an empty directory, and a duplicate-title pair (identical + different
  assets). Full-suite runs must not require the 17k-file production tree.
- **Rationale**: Constitution III mandates test-first; the fixture tree makes tests fast
  and hermetic while still exercising every edge case in the spec.
- **Alternatives considered**: Testing against the production tree (slow, unhermetic,
  unusable in CI); no fixtures (tests would depend on machine-local data — tribal
  knowledge).

## R8: Run summary

- **Decision**: One JSON run summary per run (`run-summary.json` in the output
  directory) plus a human-readable console view via rich. Counts: icon directories
  found/captured/skipped, entries per library, skipped files aggregated by reason (PNG
  unused aggregated as a count; unparseable names itemized), collisions merged vs
  disambiguated, non-canonical colour tokens, product assignments.
- **Rationale**: FR-007/FR-012/FR-013 require reporting; JSON makes coverage
  machine-checkable (SC-001), rich keeps the console friendly. Aggregation avoids a
  13,798-line PNG list.
- **Alternatives considered**: Console-only (not machine-checkable); full itemized list
  of every unused PNG (noise, no decision value).

## R9: GitLab delivery mechanics

- **Decision**: Interact with gitlab.cee.redhat.com/chbutler/drawio-lib-gen via the
  `glab` CLI where available (issue create, mr create, mr view/comment); fall back to
  the GitLab REST API over `curl` with a token if `glab` is absent. The
  monitoring/feedback loop (see plan.md) polls open MRs and posts review comments that
  the fullsend build agent consumes.
- **Rationale**: The spec's delivery requirement (FR-011) is branch + MR, executed
  autonomously; GitLab issues are the work tracker per the user's direction. `glab` is
  the thinnest automatable path.
- **Alternatives considered**: Web UI (not automatable — violates fullsend);
  hand-written API client (more code than needed for a handful of calls).
- **Risk**: Network reachability/auth for gitlab.cee.redhat.com from the build
  environment must be verified at implementation start; if unreachable, work lands as
  local commits + issues/MRs are created when connectivity is available.
