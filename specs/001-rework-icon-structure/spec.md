# Feature Specification: Rework Icon Structure Support

**Feature Branch**: `001-rework-icon-structure`

**Created**: 2026-12-18

**Status**: Draft

**Input**: User description: "../drawio-lib-gen (on gitlab.cee.redhat.com) is a generator of drawio artifacts to represent red hat icons. The red hat icon structure has been reorganized and I have replicated this structure directly into ../Icons. Re-engineer the drawio-lib-gen to cater to the newest structure and capture all of the Icons. Use fullsend to deliver the project attached to gitlab."

The drawio-lib-gen tool converts Red Hat's icon catalogue into drawio library files.
Red Hat has reorganized its icon catalogue; the new structure has been replicated into
the repository as an icon tree of 533 icon directories (~3,450 SVG and ~13,800 PNG
assets). The current tool was built for the old structure, is hard-coded to selected
directories and filename prefixes, and deliberately excludes peripheral icons. It must
be re-engineered so that every icon in the new structure is captured.

## Clarifications

### Session 2026-12-18

- Q: What should one library entry contain for each icon and colour variant? → A: SVG assets only, strictly — icons missing an SVG for a colour are skipped for that colour and reported.
- Q: Should the generated libraries keep the old "Red Hat Icons" vs "Red Hat Products" split, or ship as one unified catalogue per colour? → A: Keep two libraries per colour, classified by a product-name mapping list that ships with the tool.
- Q: How should the generator handle the unexpected colour tokens found in the tree (Whte, Dark, Light, Standard, Reverse, alongside the normal Black/Red/White)? → A: Each odd token gets its own library file (e.g. "Red Hat Icons - standard.xml") — no aliasing or remapping.
- Q: When two different icon directories normalize to the same display title, how should the collision be resolved? → A: Diff the assets — identical assets merge into a single entry; different assets are both kept with disambiguated titles.
- Q: How should the finished re-engineering be delivered to GitLab? → A: Push a feature branch and open a merge request — fullsend performs the whole flow autonomously; the MR is the asynchronous review gate.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Regenerate Complete Libraries from the New Structure (Priority: P1)

A diagram author regenerates the drawio library files from the replicated icon
structure and loads them into drawio. Every icon in the new structure — with no
peripheral exclusions — is available to place on a diagram.

**Why this priority**: This is the core value of the tool. Without complete capture
from the new structure, the generated libraries are wrong or incomplete and the tool
has no reason to exist.

**Independent Test**: Run the generator against the replicated icon tree; open every
generated library in drawio via File → Open Library; every icon directory that
contains at least one SVG asset is represented in at least one library.

**Acceptance Scenarios**:

1. **Given** the replicated icon tree (533 icon directories), **When** the generator
   runs, **Then** libraries are produced and every icon directory with at least one
   SVG asset appears as an entry in at least one library.
2. **Given** a generated library file, **When** it is opened in drawio, **Then** all
   entries render with their correct imagery and can be placed on a diagram.
3. **Given** the tree contains assets under multiple naming schemas and inconsistent
   colour tokens, **When** the generator runs, **Then** those assets are still captured
   or consciously reported — never silently dropped.

---

### User Story 2 - Repeatable Regeneration from a Clean Checkout (Priority: P2)

A maintainer who has never seen the project clones the repository and regenerates
all libraries by following the documented steps alone — one command against the icon
tree, no tribal knowledge, no manual data munging.

**Why this priority**: The constitution mandates repeatable workflows; regeneration
is the workflow that every future icon-structure change will reuse.

**Independent Test**: From a fresh clone, follow the documented regeneration steps
verbatim; libraries are produced without errors or manual intervention.

**Acceptance Scenarios**:

1. **Given** a clean checkout and the icon tree, **When** the maintainer follows the
   documented command, **Then** all libraries are generated successfully.
2. **Given** the same icon tree is processed twice, **When** the outputs are compared,
   **Then** the generated libraries are identical (deterministic regeneration).

---

### User Story 3 - Coverage Visibility (Priority: P3)

A maintainer reviews a run summary that states how many icons were found, captured,
and skipped, with reasons for every skip (unsupported file type, unreadable asset,
unmappable naming). Gaps are visible rather than silent.

**Why this priority**: "Capture all icons" is only verifiable if the tool reports
what it did. This makes completeness a checkable fact instead of a hope.

**Independent Test**: Introduce a known junk file (e.g. a video file) and a known
unmappable icon into a copy of the tree; the run summary lists both with reasons and
the run completes.

**Acceptance Scenarios**:

1. **Given** a completed run, **When** the maintainer reads the run summary, **Then**
   counts of icons found, captured, and skipped are shown, and every skipped asset
   has a stated reason.
2. **Given** the icon tree contains non-image files, **When** the generator runs,
   **Then** the run completes without aborting and the files are listed as skipped.

---

### Edge Cases

- What happens when an icon directory contains only unusable or non-image files
  (e.g. the stray video file present in the current tree)?
- What happens when an icon directory is missing some colour variants (e.g. only
  black assets exist)?
- What happens when colour tokens are inconsistent or misspelled (the tree contains
  `Whte`, `Dark`, `Light`, `Standard`, `Reverse` in addition to Black/Red/White)?
- What happens when two different icon directories normalize to the same display
  title?
- What happens when an icon directory is empty?
- What happens when an icon directory contains only PNG assets (no SVG)?
- What happens when the icon tree is nested under an extra directory level
  (the current tree is doubly nested `Icons/Icons/`)?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The generator MUST accept the replicated icon tree directory as its
  input and discover icon assets structurally (by directory), independent of any
  single filename convention.
- **FR-002**: The generator MUST capture all icons in the tree — every icon directory
  containing at least one SVG asset MUST yield at least one library entry;
  the previous tool's peripheral-icon exclusions MUST NOT be carried forward.
  *(Owner amendment 2026-12-20: two subtrees are explicitly excluded from capture —
  `Icons/UI icons` and `Icons/Social media icons` — by deliberate scope decision,
  not as peripheral-icon exclusions; see SC-001 for the denominator.)*
- **FR-003**: The generator MUST produce drawio library files that load and render
  correctly in drawio via File → Open Library.
- **FR-004**: The generator MUST recognize the multiple naming schemas present in the
  tree (prefix-based, suffix-based, and lower-case variants) and map assets to icon,
  colour, and size variants accordingly; assets it cannot map MUST be reported, not
  silently dropped.
- **FR-005**: The generator MUST treat every distinct colour token found in the tree as
  its own library dimension: canonical tokens (Black, Red, White) and non-canonical
  tokens (e.g. Whte, Dark, Light, Standard, Reverse) each produce their own library
  files per category, with no aliasing or remapping. All non-canonical tokens MUST
  be listed in the run summary.
- **FR-006**: The generator MUST skip non-image and unreadable files without aborting
  the run, recording each skip with a reason.
- **FR-007**: The generator MUST produce a run summary stating icons found, captured,
  and skipped, with a reason per skipped asset.
- **FR-008**: The generator MUST keep the existing opinionated output organization of
  multiple libraries split by category and colour, with two categories — Red Hat
  Icons and Red Hat Products. Product classification MUST use a product-name mapping
  list maintained alongside the tool; icons not named in the list MUST be assigned
  to the Red Hat Icons library, and the assignment MUST be reported in the run
  summary.
- **FR-009**: The generator MUST be deterministic: identical inputs MUST produce
  identical library outputs.
- **FR-010**: The generator MUST be runnable from a clean checkout via a single
  documented command against a specified input directory.
- **FR-011**: The re-engineered project MUST be delivered to its GitLab repository
  (gitlab.cee.redhat.com/chbutler/drawio-lib-gen) by pushing a feature branch and
  opening a merge request; the delivery flow MUST be executed autonomously
  (fullsend), with the merge request as the asynchronous review gate. Every unit
  of work lands as a commit.
- **FR-012**: Library entries MUST be built exclusively from SVG assets. Non-SVG
  assets (PNG variants and other files) MUST NOT be embedded and MUST be recorded
  in the run summary as unused.
- **FR-013**: When multiple icon directories normalize to the same display title, the
  generator MUST compare their assets: identical assets MUST be merged into a single
  entry, while different assets MUST be kept as separate entries with disambiguated
  display titles (a distinguisher from the directory path). Every title collision,
  merge, or disambiguation MUST be listed in the run summary.

### Key Entities *(include if feature involves data)*

- **Icon**: a named concept from the catalogue (one directory in the tree); has a
  display title and one or more assets. Identity is the directory; display-title
  collisions are resolved by asset comparison — identical assets merge, different
  assets get disambiguated titles.
- **Icon Asset**: a single image file; characterized by icon, colour variant
  (black, red, white, other), and format/size (vector, large, medium, small, UI).
- **Library**: a generated drawio library file grouping entries by category and
  colour.
- **Run Summary**: the per-run record of icons found, captured, and skipped, with
  reasons for each skip.
- **Product Mapping**: the list of product names, maintained alongside the tool, that
  classifies an icon into the Red Hat Products library; everything else is a
  Red Hat Icons entry.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of icon directories in the replicated tree that contain at least
  one SVG asset are represented in at least one generated library (verifiable by
  comparing the run summary against the tree). *(Owner amendment 2026-12-20: the
  denominator excludes `Icons/UI icons` and `Icons/Social media icons` — 874 of
  the 894 SVG-bearing directories; the run summary's `excluded_subtrees` records
  the two exclusions.)*
- **SC-002**: Every generated library loads in drawio without errors.
- **SC-003**: Two runs against the same input produce identical library files.
- **SC-004**: A full run against the replicated tree (~533 icon directories,
  ~17,000 files) completes in under 10 minutes on a standard laptop.
- **SC-005**: A maintainer unfamiliar with the project regenerates all libraries
  from the documentation alone on their first attempt.
- **SC-006**: The completed work is on the GitLab remote as a pushed feature branch
  with an open merge request and full commit history.

## Assumptions

- Implementation happens in the drawio-lib-gen repository
  (gitlab.cee.redhat.com/chbutler/drawio-lib-gen); this repository (diagrams-next)
  tracks the specification and governance. The icon tree replicated into
  `drawio-lib-gen/Icons/` (doubly nested `Icons/Icons/`) is the authoritative input
  referenced as `../Icons`.
- Support for the previous Google Drive download structure is dropped: the
  re-engineered tool targets the new replicated structure only.
- The existing opinionated output organization (multiple libraries split by category
  and colour) is retained. Flattening monochrome icons for drawio-native colour
  control (an existing project TODO) is out of scope unless separately requested.
- Library entries are built exclusively from SVG assets; PNG assets are never
  embedded and are recorded as unused in the run summary.
- The "Red Hat Icons" vs "Red Hat Products" category split is preserved: product
  icons are identified by a product-name mapping list maintained alongside the
  tool; all other icons land in "Red Hat Icons" and the assignment is reported.
- Delivery to GitLab means a pushed feature branch plus an open merge request on the
  existing remote, executed autonomously; no new GitLab project or CI configuration
  is created by this feature (the project's CICD TODO remains out of scope).
