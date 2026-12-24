# Data Model: Rework Icon Structure Support

**Feature**: 001-rework-icon-structure | **Date**: 2026-12-18 | **Spec**: [spec.md](./spec.md)

Derived from the spec's Key Entities and FR-001..FR-013. No persistent storage — this is
the in-pipeline model of a batch run.

## Icon

The named concept from the catalogue. **Identity is the directory path** in the icon
tree.

| Field | Type | Rules |
|-------|------|-------|
| `directory` | path | must exist; contains the icon's assets |
| `display_title` | string | normalized from the directory name (underscores/hyphens → spaces, title case) |
| `category` | `red_hat_icons` \| `red_hat_products` | from Product Mapping; default `red_hat_icons` (FR-008) |
| `assets` | list[IconAsset] | non-empty ⇒ icon is captured; empty of SVGs ⇒ icon skipped + reported (FR-002, FR-012) |
| `collision_group` | optional[list[Icon]] | icons sharing a normalized title |

**Collision resolution (FR-013)**: within a `collision_group`, assets are compared
byte-for-byte per colour token — identical ⇒ single merged entry; different ⇒ both kept
with disambiguated display titles (distinguisher from the directory path). Every merge or
disambiguation is recorded in the Run Summary.

**Validation**: an icon with zero SVG assets yields no entries and MUST appear in the
Run Summary as skipped with reason.

## IconAsset

A single file in an icon directory.

| Field | Type | Rules |
|-------|------|-------|
| `path` | path | file on disk |
| `format` | `svg` \| `png` \| `other` | by extension; `other` (e.g. the stray `.mkv`) is skipped + reported (FR-006) |
| `colour_key` | string | parsed from filename per schema; kept as found, never remapped (FR-005); unset for unparseable names |
| `size_variant` | `large` \| `medium` \| `small` \| `ui_only` \| `vector` \| unset | from filename suffix where present |
| `width`, `height` | int | parsed from SVG `viewBox`; required for embedded entries |

**Validation**: only `format=svg` assets become library entries (FR-012); PNG assets are
counted as unused; unparseable filenames are skipped + itemized in the Run Summary
(FR-004), never silently dropped.

## Library

One generated drawio library file per (category, colour_key) pair that has entries.

| Field | Type | Rules |
|-------|------|-------|
| `category` | `red_hat_icons` \| `red_hat_products` | from Icon.category |
| `colour_key` | string | lower-cased token as found, e.g. `black`, `standard`, `whte` |
| `filename` | string | `<Category display name> - <colour_key>.xml`, e.g. `Red Hat Icons - standard.xml` |
| `entries` | list[LibraryEntry] | sorted by title; deterministic order (SC-003) |

## LibraryEntry

One palette entry inside a Library's `<mxlibrary>` XML.

| Field | Type | Rules |
|-------|------|-------|
| `title` | string | icon display title (disambiguated where collided) |
| `aspect` | `"fixed"` | constant |
| `w`, `h` | int | from the SVG `viewBox` |
| `data` | data URI | `data:image/svg+xml;base64,<payload>` of the SVG |

**Validation**: `LibraryEntry.from_svg` raises `ValueError` (message naming the
`viewBox`) for an SVG with no usable viewBox — never silently zero or garbage
dimensions — so the pipeline can catch it per-file and record the skip (State
transitions: file-level problems are skips).

## ProductMapping

The shipped classification list (`data/products.txt`, one name per line).

| Field | Type | Rules |
|-------|------|-------|
| `names` | list[string] | matched against normalized icon titles; deterministic order |

Unmatched icons are `red_hat_icons` and their assignment is reported (FR-008).

## RunSummary

The per-run record written to `run-summary.json` in the output directory, plus a rich
console rendering.

| Field | Type | Rules |
|-------|------|-------|
| `icon_directories_found` / `icons_captured` / `icons_skipped` | int | counts; `found = captured + skipped` |
| `entries_per_library` | map[filename → int] | entry counts per library file |
| `unused_files` | map[reason → count] | aggregated (e.g. `png_not_embedded`) |
| `skipped_items` | list[{path, reason}] | itemized: unparseable names, non-image files, SVG-less icons, symlinked directories |
| `non_canonical_tokens` | list[string] | e.g. `whte`, `dark`, `standard` (FR-005) |
| `collisions` | list[{titles, colour_key, action: merged \| disambiguated}] | every collision outcome with its colour token (FR-013) |
| `product_assignments` | list[{icon, category}] | product-mapped icons (FR-008) |
| `excluded_subtrees` | list[{directory, directories, svg_files}] | amendment-excluded subtrees with their SVG-bearing directory and SVG file counts (FR-002 as amended, FR-007; T031/#28) |

**Validation (SC-001)**: `icons_captured` must equal the number of icon directories
holding at least one SVG — the quickstart check compares this against a raw directory
count.

## State transitions

None — a single-pass batch pipeline: discover → map → resolve collisions → render →
report. Failure of any stage is fatal (exit 1) only for unusable input (missing input
directory, zero SVG files found, unwritable output); file-level problems are skips.

A directory entry inside the tree that is a symlink is never descended into — its
target's bytes, possibly outside the declared tree, are never read — and is itemized
as `symlinked_directory` (issue #64). SVGs behind such a link never count as found in
the tree.
