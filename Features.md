# Features

This page catalogs ViewForge's user-visible capabilities with acceptance criteria, so each one can be turned into an issue directly.

## Status (v0.4.0-alpha-1)

All P0, P1, and P2 features listed below have shipped. Features that were scoped to later phases and have since shipped are noted inline.

- **Phase 1 (v0.1.0-alpha-1):** all P0/P1/P2 desktop features.
- **Phase 2 (v0.3.0-alpha-1):** `I9` responsive overrides, `G9` per-target source-set routing, `G11` referential-completeness export gate, `NavigationBar` (Phase 2), Android accessibility advisories.
- **Phase 4 (v0.4.0-alpha-1):** Kotlin/Wasm browser export; web frame profiles; QA fixes for multi-select, responsive fan-out, and stranded-override prevention.
- **Phase 5:** `F4`–`F6` dynamic framework-package loading, manager UI, and SDK (future).
- **Deferred (P3):** `H6` import theme from existing Kotlin (needs parsing).

**Image import (#141):** the inspector's `Image` source picker offers **Import image…**, which copies a file off disk into the project's sidecar `assets/` directory and points the node at it in one undoable step. It requires a saved project (assets are copied beside the `.vforge` file), and is hardened per Security §7 — a size/dimension cap rejects oversized files and decompression bombs before decode, the format is sniffed from content rather than the extension, and the image is re-encoded on import to strip EXIF/other metadata. The Gradle export copies referenced assets so an exported project runs unmodified (ADR-021).

## Priority key

| Priority | Meaning |
| --- | --- |
| P0 | Required for Phase 1 exit |
| P1 | Strongly wanted |
| P2 | Later |
| P3 | Someday or maybe |

## Phase 1 component set

The Phase 1 component set is deliberately small. Resist expanding this list before M9. Breadth is easy and shallow; the exit criteria demand depth.

**Layout**

`Column`, `Row`, `Box`, `Spacer`, `Surface`, `Card`, `Scaffold` (slots), `LazyColumn` (static children only), `LazyRow` (static children only)

**Content**

`Text`, `Image`, `Icon`, `Divider` / `HorizontalDivider`

**Input**

`Button`, `OutlinedButton`, `TextButton`, `IconButton`, `TextField`, `OutlinedTextField`, `Checkbox`, `Switch`, `RadioButton`, `Slider`

**Navigation (structural only)**

`TopAppBar`, `BottomAppBar`, `NavigationBar` (Phase 2)

## Canvas and rendering

| ID | Feature | Priority | Acceptance |
| --- | --- | --- | --- |
| C1 | Live IR rendering with real Compose | P0 | Any valid IR tree renders; no visual difference versus compiled output. |
| C2 | Click-to-select deepest node | P0 | Clicking selects the innermost node containing the point; the overlay outlines it. |
| C3 | Hover highlight | P0 | Hovering shows a distinct, non-layout-affecting outline. |
| C4 | Selection overlay with bounds | P0 | Outline tracks node bounds through scroll, resize, and recomposition. |
| C5 | Pan and zoom | P0 | Scroll or pinch to zoom, space-drag to pan; hit-testing correct at all zoom levels. |
| C6 | Device preview frames | P0 | Selectable viewport profiles (desktop sizes in Phase 1); canvas clips to the frame. |
| C7 | Drag to reparent or reorder | P0 | Dragging a node shows a drop indicator; illegal drops (into a non-container, into own descendant) are rejected visually. |
| C8 | Per-node error isolation | P0 | A node that throws during render shows an error placeholder; the rest of the canvas keeps working. |
| C9 | Empty-container affordance | P0 | Zero-size containers render a minimum editor-only target so they remain selectable. |
| C10 | Multi-select | P1 | Shift or Ctrl-click; shared property edits apply to all selected. |
| C11 | Alignment guides and snapping | P2 | Guides appear when edges align during drag. |
| C12 | Measure and spacing overlay | P2 | Hold a modifier key to show spacing between selection and neighbors. |
| C13 | Interactive preview mode | P2 | Toggle to interact with the real UI (buttons clickable) rather than edit it. |

## Component palette

| ID | Feature | Priority | Acceptance |
| --- | --- | --- | --- |
| P1a | Categorized palette from registry | P0 | Palette is generated from the package's component definitions; adding a component requires no palette code. |
| P2a | Drag from palette to canvas | P0 | Drop position determines parent and index. |
| P3a | Search and filter | P0 | Type-ahead filtering by name and category. |
| P4a | Insert into tree panel | P1 | Can add via the tree as well as the canvas, needed when targets are tiny. |
| P5a | Favorites and recent | P2 | With the search blank, ★ Favorites (user-pinned, persisted) and Recent (auto-tracked, session-only) sections sit above the categories; a star on each row pins/unpins. |
| P6a | Custom user components in palette | P1 | User-defined components appear alongside built-ins. |

## Tree and layers panel

| ID | Feature | Priority | Acceptance |
| --- | --- | --- | --- |
| T1 | Hierarchical tree of the document | P0 | Reflects IR exactly; expands and collapses; syncs bidirectionally with canvas selection. |
| T2 | Drag to reparent or reorder | P0 | Same validation rules as the canvas. |
| T3 | Rename nodes | P0 | Sets `Node.name`; shown in tree; does not affect codegen structure. |
| T4 | Lock and hide toggles | P1 | `locked` prevents selection; `hidden` removes from render and codegen. |
| T5 | Keyboard navigation | P1 | Arrow keys traverse, Enter renames, Delete removes. |
| T6 | Search within tree | P2 | Type-ahead filter by name/type; matches keep their ancestor path and force-expand; a no-match message shows for an empty result. |

## Property inspector

| ID | Feature | Priority | Acceptance |
| --- | --- | --- | --- |
| I1 | Data-driven prop editors | P0 | Controls generated from `PropDefinition`; no per-component inspector code. |
| I2 | Typed controls | P0 | Color picker, Dp stepper, enum dropdown, bool switch, text field, per `PropType`. |
| I3 | Ordered modifier list editor | P0 | Add, remove, drag-reorder, toggle-enable. Order visibly matters. |
| I4 | Theme token picker | P0 | Any themeable prop can bind to a token instead of a literal. |
| I5 | Live update | P0 | Canvas reflects edits within one frame; no apply button. |
| I6 | Raw expression escape hatch | P1 | Advanced-only; node flagged unverified; canvas shows a placeholder. |
| I7 | Reset to default | P1 | Per-prop revert. |
| I8 | Validation feedback | P1 | Invalid values are shown inline before codegen ever runs. A non-blocking **Advisories** section in the inspector flags missing `contentDescription` on images/icons, tappable controls below the 48dp touch target, and stranded responsive overrides (an override with no base value). Each advisory may carry inline fix actions. |
| I9 | Responsive overrides | P2 | Per-breakpoint prop values. **Shipped in Phase 2** — a toolbar breakpoint selector pins the canvas to one breakpoint; the inspector edits that breakpoint's overrides; codegen emits `BoxWithConstraints` branching. Multi-select responsive edits fan out to all selected nodes. Setting an override auto-fills the base when absent. |

## Document and history

| ID | Feature | Priority | Acceptance |
| --- | --- | --- | --- |
| D1 | New, open, save, save-as | P0 | `.vforge` round-trips losslessly. |
| D2 | Undo and redo | P0 | Correct across at least 50 mixed operations; verified by property-based test. |
| D3 | Gesture coalescing | P0 | A drag or slider scrub is one history entry, not hundreds. |
| D4 | Autosave and crash recovery | P0 | Timer-based sidecar; on next launch, offer to restore. |
| D5 | Copy, paste, duplicate | P0 | Fresh IDs generated; paste targets current selection. |
| D6 | Multiple screens per project | P0 | Screen switcher; each exports its own composable. |
| D7 | Reusable user components | P1 | Extract selection to component; instance references update on edit. Cycle detection enforced. |
| D8 | Recent projects list | P1 | File → Open Recent submenu of recently opened/saved projects, most-recent-first; a stale path reports and drops itself. |
| D9 | Schema migration on load | P0 | Older files migrate with a backup written first. |

## Theming

| ID | Feature | Priority | Acceptance |
| --- | --- | --- | --- |
| H1 | Theme editor (colors, typography, shapes, spacing) | P0 | Edits apply live across the canvas. |
| H2 | Light and dark pairs | P0 | Toggle canvas between modes; both values stored. |
| H3 | Token references from props | P0 | See I4. |
| H4 | Theme codegen | P0 | Emits a usable `MaterialTheme` wrapper. |
| H5 | Token rename propagation | P1 | Renaming a token updates all references. |
| H6 | Import theme from existing Kotlin | P3 | Requires parsing; deliberately deferred. |

## Code generation and export

| ID | Feature | Priority | Acceptance |
| --- | --- | --- | --- |
| G1 | Generate Kotlin for all supported nodes | P0 | Golden test per component and modifier. |
| G2 | Generated output compiles | P0 | CI compiles the generated fixtures. Not just string comparison. |
| G3 | Live code preview panel | P0 | Side-by-side view updating with selection; read-only in v1. |
| G4 | Export loose `.kt` files | P0 | To a user-chosen directory, with overwrite confirmation. |
| G5 | Export runnable Gradle project | P0 | Scaffolds a Compose Desktop project that runs with `./gradlew run` unmodified. |
| G6 | Generated-file header | P0 | Names source file, schema version, and warns about hand-edits. |
| G7 | Formatting pass on output | P0 | ktlint/spotless applied; output is idiomatic, not merely valid. |
| G8 | Copy composable to clipboard | P1 | For pasting into an existing project. |
| G9 | Per-target source-set routing | P1 | **Shipped in Phase 2/4** — files land in `commonMain`, `androidMain`, or `wasmJsMain` correctly via `TargetDefinition.sourceSetFor()`. |
| G10 | Regeneration into an owned directory | P1 | Wholesale regeneration is safe and does not clobber user files. |
| G11 | Referential-completeness export gate | P1 | **Shipped in Phase 2** — exporting a project that references a component it does not contain is refused up-front with a located report of every dangling reference, rather than producing a partial or non-compiling export. |

## Editor shell

| ID | Feature | Priority | Acceptance |
| --- | --- | --- | --- |
| S1 | Dockable and resizable panels | P0 | Layout persists across sessions. |
| S2 | Keyboard shortcuts | P0 | Standard set; discoverable in menus. |
| S3 | Editor light and dark theme | P1 | Independent of the project's theme; do not conflate them. |
| S4 | Command palette | P2 | Ctrl+Shift+P opens a fuzzy launcher over the editor's actions (File/Edit/View, go-to-screen, add-component); disabled commands are greyed. |
| S5 | Preferences | P1 | Autosave interval, history depth, default export path. |
| S6 | Crash reporter (local only) | P1 | Writes a local log; no network transmission. |

## Framework package system

| ID | Feature | Priority | Acceptance |
| --- | --- | --- | --- |
| F1 | SPI defined in `core/spi` | P0 | Compose package implements it; `core` has no Compose dependency. |
| F2 | Static package registration | P0 | Phase 1: compile-time wiring only. |
| F3 | Architecture test enforcing the boundary | P0 | Build fails if `core` imports Compose. |
| F4 | Dynamic JAR loading | P3 | Phase 5 only, and only after the security requirements for dynamic package loading are satisfied. |
| F5 | Package manager UI | P3 | Phase 5. |
| F6 | Package SDK and docs | P3 | Phase 5. |

## Explicit non-features for v1

Recorded so they are decisions, not oversights:

- Round-trip parsing of hand-written Compose
- Visual state management or data binding
- Navigation graph editing
- Backend, API, or database integration
- Real-time collaboration
- AI-assisted generation
- Cloud sync, accounts, telemetry
- Animation timeline editing
- Plugin marketplace

## Related pages

- [Scope and Roadmap](Scope-and-Roadmap) for phase exit criteria and non-goals
- [Architecture](Architecture) for the rendering model and framework package system
- [Data Model](Data-Model) for the IR these features operate on
- [Technical Notes](Technical-Notes) for the hard problems behind several of these features
- [Architecture Decisions](Architecture-Decisions) for the reasoning behind scope choices