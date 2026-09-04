# Technical Notes

Known-hard problems and the chosen approach for each. Read this before implementing the relevant area; each of these has a non-obvious failure mode that will otherwise be discovered the expensive way.

## 1. Modifier chain order is semantic

`Modifier.padding(8.dp).background(Red)` and `Modifier.background(Red).padding(8.dp)` render differently. The first pads then fills; the second fills then pads. Order is not a stylistic detail.

Consequences:

- The IR stores modifiers as an ordered list, never a map.
- The inspector must expose ordering and allow drag-reordering.
- Codegen must emit in exactly the stored order.
- Golden tests must include order-permutation cases. A test suite that only checks which modifiers are present will pass while the output is wrong.

Additional trap: some modifiers are only legal in specific scopes. `weight` requires `RowScope`/`ColumnScope`; `align` requires a scope that provides it. Validation must be parent-aware, and the palette and inspector should not offer scope-illegal modifiers. Getting this wrong produces code that fails to compile, which is the worst failure mode for this product.

## 2. Canvas/output divergence

The canvas interprets the IR; the output is generated code. They should produce identical results, but nothing structurally guarantees it. Any bug in either path shows up as "the editor lied."

Approach:

- Component definitions own both the renderer and the codegen emitter, side by side, so a change to one prompts a change to the other.
- CI screenshot-diff: render a fixture on the canvas, compile and render the generated output, and compare within tolerance.
- Treat any divergence as a P0 bug regardless of severity. The product's entire value claim is "what you see is what you get."

Known acceptable divergences. Document these in-app rather than pretending they do not exist:

- Font rendering differs slightly across OSes.
- `RawExpression` props cannot be evaluated on the canvas.
- Platform-specific behavior, such as Android insets, can only be approximated in a desktop preview.

## 3. Zero-size and invisible nodes

An empty `Column`, a `Spacer` without size, or a node with `alpha = 0f` occupies no clickable area. Users will create these constantly and then be unable to select them.

Approach:

- The tree panel is a complete, always-available selection surface. Never rely on canvas-only selection.
- In edit mode, containers with no measurable size render a minimum placeholder outline. Edit mode only. It must never affect generated output or the layout of siblings.
- The selection overlay draws a marker at the node's position even at zero size.

## 4. Structural sharing and recomposition cost

Every keystroke in a text prop creates a new document. Naive `copy()` of the whole tree means O(n) allocation per keystroke and, worse, breaks Compose's ability to skip unchanged subtrees, because every node is a new object with a new identity.

Approach:

- Rebuild only the root-to-changed-node path; all other subtrees keep referential identity.
- Ensure IR types are stable and immutable so Compose can skip them.
- Key list children by node ID so reorders move rather than recreate composables.
- Benchmark with a deliberately large tree (500+ nodes) before declaring this done.

## 5. Hit-testing under zoom and pan

Bounds captured via `onGloballyPositioned` are in canvas coordinate space. Pointer events on the overlay are in screen space. Zoom and pan mean these are not the same, and a naive implementation works perfectly at 100% zoom and silently breaks everywhere else.

Approach:

- One canonical transform (canvas to screen, and back) applied in one place. Never inline coordinate math at call sites.
- Test hit-testing explicitly at multiple zoom levels and pan offsets.
- Bounds must be invalidated on recomposition. A stale index selects the wrong node after a layout change.

## 6. Drag-and-drop validity rules

Dropping a node into an invalid parent produces code that does not compile.

Rules to enforce, with visual feedback during the drag rather than an error afterward:

- Cannot drop a node into itself or any descendant (cycle).
- Cannot drop into a component that does not accept children.
- Slot-based components accept drops only into declared slots.
- Some components constrain child types.
- Scope-dependent modifiers on the dragged node may become invalid in the new parent. Either strip them with a warning or block the drop, but never silently produce broken output.

## 7. Undo/redo across selection and document state

Undo restores the document, but selection may reference nodes that no longer exist.

Approach:

- Commands capture the selection state needed to restore sensibly.
- After any undo/redo, prune selection to nodes that exist.
- Deleting a node selects its parent, not nothing. Losing selection entirely is disorienting.
- Property-based test: random command sequences, then N undos and N redos must return an equal document.

## 8. Text measurement and fonts

Text layout depends on the font, which depends on the platform. A desktop canvas previewing an Android target will not measure text identically to the device.

Approach:

- Bundle the fonts used in previews where licensing allows, so at least the editor is consistent across machines.
- Document this as a known divergence.
- For Phase 2, prefer explicit font declarations in the theme over relying on platform defaults.

## 9. KotlinPoet formatting behavior

KotlinPoet 2.x changed wrapping: spaces no longer wrap automatically when a line exceeds the length limit. The `♢` placeholder marks spaces that are safe to wrap. The older `·` non-breaking space marker still exists but is now equivalent to a plain space.

Consequence: naive emission produces very long lines. Compose code with chained modifiers hits this constantly.

Approach:

- Use `♢` deliberately at safe wrap points in emitter templates.
- Run a formatter (ktlint/spotless) over output as a final pass rather than fighting KotlinPoet's layout.
- Lock the result with golden files so formatting regressions are caught.

## 10. Compose Multiplatform version churn

CMP ships frequently, with real deprecations landing in recent releases: the unified `@Preview` annotation (older ones deprecated), Navigation 3 replacing `PredictiveBackHandler`, v2 UI test APIs becoming default with v1 deprecated, and Gradle dependency aliases (`compose.ui` and similar) deprecated in favor of direct version-catalog references.

Approach:

- Pin exact versions; use direct library references in the version catalog rather than the deprecated aliases.
- Upgrade deliberately, one version at a time, on a schedule. Never mid-feature.
- Because generated code must compile against the user's CMP version, record the targeted CMP version in project settings and in the generated file header. This will eventually require version-conditional codegen. Do not build that until it is actually needed, but do not design in a way that makes it impossible either.

## 11. Compose Hot Reload

Recent CMP releases bundle Compose Hot Reload with the Gradle plugin, enabled by default for desktop targets. This is useful for developing ViewForge itself. The editor is a Compose Desktop app, and iterating on editor UI without full restarts is a meaningful speedup.

It is not a mechanism for previewing user projects. That is the interpreted canvas. Do not conflate the two.

## 12. JVM/JDK constraints

- Compose Desktop requires JDK 11+ due to memory management in the Skia bindings.
- JDK 17+ is required to package native distributions.
- Standardize on JDK 21 (an LTS at or above 17) for both development and CI to avoid a split-toolchain situation. It is pinned in `gradle/libs.versions.toml` (`jdk = "21"`) and applied via `jvmToolchain` in the `viewforge.kotlin-library` convention plugin (M0).
- If Jewel is adopted for IDE-style chrome, it requires the JetBrains Runtime (JBR) specifically rather than a stock JDK. That is a real constraint on the build and distribution pipeline. Decide before adopting, not after.

## 13. iOS verification gap

Codegen for iOS can be written and unit-tested on any OS. Visual verification cannot. Building and running iOS output requires macOS with Xcode.

Approach:

- Write and test iOS codegen when convenient; keep it behind a clearly-labeled experimental flag.
- Do not advertise iOS support until verified on real hardware.

Note also that Compose Multiplatform raised its minimum supported iOS version (13.0 to 14.0) in a recent release, and dropped Apple x86_64 targets. Check current constraints when Phase 3 starts rather than trusting anything written here.

## 14. Testing generated code properly

String comparison alone is insufficient. Code can match a golden file and still be wrong, or differ harmlessly in whitespace and fail a test for no reason.

Layered approach:

- Golden files for structure and formatting. Fast, catches regressions.
- Compilation of generated fixtures in CI. Catches invalid code. The highest-value check.
- Screenshot diff of compiled output versus canvas. Catches semantic divergence.

All three are needed. Each catches a class the others miss.

## 15. Wasm/browser target build constraints

The `wasmJs` target cannot be verified by the in-process kctfork compile gate. kctfork is JVM-only and `CanvasBasedWindow` is not on the desktop classpath. The CI gate is therefore split across two tiers (ADR-040):

1. Structural tests in `:packages:compose:test` (Forgejo `codegen-verify`) — check source-set routing, KotlinPoet output, the `index.html` canvas element, and the Gradle `wasmJs {}` block. No browser required.
2. A `wasm-smoke` workflow — exports a live fixture via `WasmFixtureExporter`, runs `wasmJsBrowserDistribution` (build and webpack, Forgejo homelab), and `wasmJsBrowserTest` via Karma and headless Chrome (GitHub Actions `ubuntu-latest`, where Chrome is guaranteed).

The fixture is generated from the live exporter at CI time, never hand-maintained, so structural regressions in the exporter surface before the fixture reaches the browser step.

`CanvasBasedWindow` is `@ExperimentalComposeUiApi` as of CMP 1.7.x. Generated `wasmJsMain/Main.kt` files emit `@file:OptIn(ExperimentalComposeUiApi::class)` so the entry compiles. This annotation requirement may change as the API stabilises — check when upgrading CMP.

The wasmJs Gradle source set does not need a `wasmJsMain.dependencies {}` block. The Compose Multiplatform plugin already pulls the required libraries from `commonMain`'s `compose.*` dependencies.

## 16. Responsive override invariant: the stranded-override state

A responsive override is **stranded** when a node has an override for a prop at a given breakpoint (for example `responsive["expanded"]["fontSize"]`) but no corresponding base value (`props["fontSize"]` absent). Stranded overrides cause two problems:

- The canvas has no base to fall back to at narrower breakpoints, so the prop silently disappears at `compact`.
- Codegen emits a `BoxWithConstraints` block that assigns the overridden value but has no base assignment, a logic error in the generated code.

**Prevention at edit time.** The inspector guards against creating stranded overrides: `SetResponsiveOverride` is wrapped in a `CompositeCommand` that also sets the base prop to the same value when the base is absent. Both the override and the auto-filled base undo atomically together.

**Detection when stranded overrides already exist.** `ComposeAdvisories.forNode()` checks `node.responsive` against `node.props` for each breakpoint entry and surfaces a `MissingResponsiveBase` advisory with one `AdvisoryFix.ClearResponsiveOverride(breakpointId, propName)` per stranded key. The inspector renders each fix as a clickable "clear bp: propName" link, which calls the undoable `setResponsiveOverride(..., null)`.

**Why not a migration?** Existing `.vforge` files with stranded overrides are handled through the advisory path rather than migration. The override data itself is not wrong — only the missing base is — and silently auto-filling it on load would be an irreversible mutation without user awareness.

## Related pages

- [Architecture](Architecture) for the rendering model, threading, and state management these notes constrain
- [Data Model](Data-Model) for modifier ordering, `PropValue`, and the `.vforge` format
- [Features](Features) for the capabilities these hard problems sit behind
- [Security](Security) for GC-1 and GC-2, the codegen integrity requirements referenced in note 14
- [Getting Started](Getting-Started) for the JDK 21 toolchain described in note 12
- [Architecture Decisions](Architecture-Decisions) for the reasoning behind the interpreted canvas and modifier ordering