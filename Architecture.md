# Architecture

This page describes the high-level architecture of ViewForge: the module boundaries, the rendering model, state management, the framework package system, and the code generation pipeline.

## Guiding principles

- The IR is the source of truth. The canvas renders it, codegen emits it, and the file stores it. Nothing else is authoritative.
- The editor core knows nothing about Compose. Framework knowledge lives in a package behind an SPI. This is enforced by build configuration, not good intentions.
- Render with the real framework. The canvas runs actual Compose composables. ViewForge never reimplements layout.
- All mutations go through commands. Undo/redo and future collaboration depend on it.
- Generated code is a product, not exhaust. It must be readable enough to hand to a colleague.
- One implementation before one abstraction. The SPI exists from day one so the boundary is visible; it will be revised against the second framework, not frozen now.

## High-level shape

```text
                          Editor Shell
                  window, menus, dialogs
                            |
        +-------------------+-------------------+
        |                   |                   |
     Palette           Tree Panel            Canvas
        |                   |                   |
        +-------------------+-------------------+
                            |
                        Inspector
                            |
                        Code Panel
                            |
                        EditorState
              document, selection, history
                            |
                            | commands
                            v
                         Document
                      the IR, core/model
                            |
                            v
                    Framework Package
                 core/spi implementation
        +------------------+------------------+
        |                                     |
     Renderer                              CodeGen
        |                                     |
        +------------------+------------------+
                           |
             Component and Modifier Definitions
                         schema
```

## Module responsibilities

### `core/model`

Pure Kotlin data classes for the IR.

- Zero dependencies beyond stdlib and `kotlinx.serialization`.
- No Compose.
- No UI.
- No I/O.
- Must be trivially testable.
- Should compile for any KMP target.

### `core/project`

Owns `.vforge` reading and writing.

- Serialization and deserialization.
- Schema versioning.
- Migration chain.
- Validation.
- Backward compatibility.

### `core/command`

Command pattern implementation.

- Every mutation is a `Command` with `apply` and `invert`.
- Owns the undo and redo stacks.
- Owns transaction grouping, such as a drag becoming one undoable command.
- Owns history limits.

### `core/spi`

The interfaces a framework package implements.

- Nothing in `core/spi` mentions Compose.
- This module must remain Compose-free.
- The boundary between `core` and framework packages is enforced by build configuration and architecture tests.

### `editor/*`

The Compose Desktop application UI.

- Depends on `core`.
- Loads packages through SPI types.
- Should not import from `packages/compose` directly.
- During Phase 1, a compile-time dependency for bootstrapping is acceptable only if isolated to a single clearly marked wiring module.

### `packages/compose`

Everything Compose-specific.

- Component definitions.
- Runtime renderers.
- Modifier handling.
- KotlinPoet emitters.
- Per-target exporters.

### `app`

Entry point, dependency wiring, and packaging configuration.

## The rendering model

### Interpreted, not compiled

The canvas interprets the IR at runtime and calls real composables. It does not compile generated Kotlin to preview it.

Compiling on every keystroke would be far too slow for a WYSIWYG loop. Gradle invocation can take seconds to minutes, while the editing loop needs sub-frame updates. Interpreted rendering also removes the need to bundle or locate a Kotlin compiler and Gradle, which keeps the application small and simplifies the framework package story.

The accepted cost is that the canvas is a faithful re-composition of the same widgets, not literally the generated code executing. Canvas and output can drift. This is why screenshot-diff testing between canvas and compiled output is a Phase 1 exit criterion.

### The renderer walk

Each component definition owns its own Compose render function. Adding a component means adding a definition, not touching the canvas.

```kotlin
@Composable
fun RenderNode(node: Node, ctx: RenderContext) {
    val definition = ctx.registry.componentFor(node.type)

    val modifier = ctx.buildModifier(node.modifiers)
        .then(ctx.editorInstrumentation(node.id))

    definition.Render(node, modifier, ctx) { childNodes ->
        childNodes.forEach { RenderNode(it, ctx) }
    }
}
```

### Modifier chain construction

Compose modifiers form an ordered, non-commutative chain. `padding().background()` and `background().padding()` produce different results.

Because of this, the IR stores modifiers as an ordered list, and the renderer folds them in order:

```kotlin
fun buildModifier(entries: List<ModifierEntry>): Modifier =
    entries.fold(Modifier as Modifier) { acc, e ->
        registry.modifierFor(e.type).apply(acc, e.args)
    }
```

The inspector must expose this ordering and support reordering. Hiding modifier order would make whole classes of layouts unreachable and would make the canvas lie about the output.

### Selection and hit-testing

ViewForge uses editor instrumentation injected into the modifier chain, not the Compose semantics tree.

Each rendered node gets `Modifier.onGloballyPositioned { }` appended. This writes its layout coordinates into a per-frame spatial index keyed by node ID. A transparent overlay above the canvas receives pointer input and resolves a click to the deepest node whose bounds contain the point.

The semantics tree is not used because it is designed for accessibility and testing, does not map one-to-one to IR nodes, and is a framework-specific concept that other framework packages would not share.

The overlay also draws selection outlines, hover highlights, drop indicators, and resize handles. This keeps editor chrome out of the rendered user UI so it can never affect layout.

Known hard case: zero-size nodes, such as an empty `Column` or a `Spacer` with no size, are unselectable by geometry. Mitigations:

- The tree panel is always a complete alternative selection surface.
- The canvas renders a minimum-size affordance for empty containers in edit mode only.

### Renderer seam location

The renderer seam is split deliberately:

- `core/spi` remains Compose-free and contains only schema and data-level abstractions.
- The Compose-typed rendering seam lives in `editor/canvas`.
- The actual renderer walk and per-component renderers live in `packages/compose`.
- The `app` module binds the two together.

This avoids putting Compose types in `core`, avoids making `packages/compose` depend on the editor, and keeps the seam minimal until a second framework or dynamic package loading forces a richer abstraction.

## State management

ViewForge uses a single-source-of-truth, unidirectional model:

```text
User gesture -> Command -> EditorState.execute(cmd) -> new Document -> recomposition
```

### Document

The `Document`, meaning the IR root, is immutable. Commands return new instances.

Structural sharing matters. Naive deep-copying of the whole tree per keystroke will become slow on large screens. Only the path from root to the changed node is copied. Siblings remain referentially identical, which also allows Compose to skip recomposing them.

### EditorState

`EditorState` holds:

- `document`
- `selection`
- `history`
- `viewport`
- transient UI state

It is exposed as Compose state so the canvas recomposes automatically.

### Undo and redo

Every mutation is a `Command` with:

- `apply(doc): Document`
- `invert(doc): Command`

Continuous gestures, such as drag or slider scrubbing, open a transaction that coalesces into one history entry on release.

History is capped and cleared on document close. The default cap is approximately 200 entries.

Property-based tests are expected: for any random command sequence, undo N times followed by redo N times must return the document to an equal state.

## Framework package system

### Design intent

A framework package teaches ViewForge about one UI framework. Compose is the first and, for a long while, the only one.

Defining the SPI now keeps the boundary visible. The abstraction will be revised once a second framework exists.

### SPI responsibilities

The framework package system provides:

- Package identity and versioning.
- Component definitions.
- Modifier definitions.
- Target definitions.
- Theme schema.
- Code generation.
- Framework-specific rendering.

The important split is between schema and rendering:

- `ComponentDefinition` is schema and pure data.
- `ComponentRenderer` is framework-specific rendering.

The schema half can live in a `core`-compatible module. Only the renderer half needs the framework. This split is what allows the inspector, palette, validation, and codegen to remain framework-agnostic.

### Package loading

Phase 1:

- The Compose package is statically linked.
- There is no dynamic loading.
- This is the simplest thing that works.
- It allows the SPI to change freely while it is still wrong.

Phase 5:

- Dynamic loading may arrive via JAR and `ServiceLoader`.
- Isolated class loaders would be used per package.
- Dynamic loading is a security decision, not just a technical one.
- A package is arbitrary executable code with rendering and file-writing capability.
- Dynamic third-party loading must not ship without satisfying the security requirements.

### Multi-target does not mean multi-package

Compose Multiplatform is modeled as one package with multiple target exporters.

This mirrors KMP's source-set model:

- `commonMain`
- `androidMain`
- `iosMain`
- `jvmMain`
- `wasmJsMain`

A package owns a shared component model plus multiple targets. A package is not the same thing as a platform.

## Code generation pipeline

```text
Document -> validate -> per-target lowering -> KotlinPoet build -> format -> write
```

### Validate

Reject or warn on:

- Unknown component types.
- Invalid prop values.
- Unresolved theme references.

Codegen should never be the first place an error surfaces.

### Lower

Apply target-specific adjustments, such as:

- Android-only modifiers.
- Web fallbacks.
- Source-set routing.

### Build

Emit code through KotlinPoet's structural API.

- Do not build Kotlin source by string concatenation.
- KotlinPoet manages imports.
- KotlinPoet escapes literals correctly.
- KotlinPoet makes malformed output much harder to produce.

KotlinPoet 2.x changed wrapping behavior. Spaces no longer wrap automatically, and explicit wrap-point placeholders mark wrappable spaces. Formatting therefore needs deliberate attention.

### Format

Run formatting rules over generated output. Generated code must be idiomatic, not merely valid.

### Write

Write through a guarded writer that validates destination paths.

## Output shape

- Each screen becomes a `@Composable` function in its own file.
- Reusable components become their own composables.
- The theme becomes a `MaterialTheme` wrapper with extracted color, typography, and shape values.
- Generated files carry a header marking them as generated.
- The header names the source `.vforge` file and schema version.

## Threading

- All IR mutation happens on the main/UI thread.
- The IR is immutable and small; locking it would add complexity for no measurable gain.
- Codegen and file I/O run off-thread against an immutable document snapshot.
- A long export must never block the canvas.
- Asset loading is asynchronous, with a cache keyed by path and modification time.

## Error handling philosophy

The editor must never lose user work.

Concretely:

- Renderer exceptions are caught per node.
- A failed node draws an error placeholder rather than crashing the canvas.
- Codegen failures are reported with the offending node ID and are recoverable.
- Autosave writes to a sidecar file on a timer and before risky operations, such as export or package load.
- Project load failures report what failed to parse rather than discarding the file.

## Related decisions

The following decisions directly shape this architecture:

- Interpreted canvas, not compiled preview.
- No round-trip parsing in v1.
- Ordered modifier list in the IR.
- Typed `PropValue` union, not strings.
- SPI defined immediately, one implementation only.
- Compose Multiplatform is one package with four targets.
- Editor instrumentation for hit-testing, not the semantics tree.
- KotlinPoet for code generation.
- The Compose renderer seam lives in `editor/canvas`, not `core/spi`.

Full records are on the [Architecture Decisions](Architecture-Decisions) page.