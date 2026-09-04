# Architecture Decisions

Short records of non-obvious decisions, including what was rejected and why. Add one whenever a choice would otherwise be re-litigated later.

Record format: Context, Decision, Rationale, Rejected, Consequences, Status.

`ADR-001` through `ADR-014` were established during planning. `ADR-015` onward were added during implementation as specific milestones forced concrete choices.

## Index

| ADR | Title | Status |
| --- | --- | --- |
| ADR-001 | Desktop application, not web | Accepted |
| ADR-002 | Interpreted canvas, not compiled preview | Accepted |
| ADR-003 | No round-trip parsing in v1 | Accepted |
| ADR-004 | Phase order: Desktop, Android, iOS, Web | Accepted |
| ADR-005 | Ordered modifier list in the IR | Accepted |
| ADR-006 | Typed PropValue union, not strings | Accepted |
| ADR-007 | SPI defined immediately, one implementation only | Accepted |
| ADR-008 | Compose Multiplatform is one package with four targets | Accepted |
| ADR-009 | Editor instrumentation for hit-testing, not the semantics tree | Accepted |
| ADR-010 | KotlinPoet for code generation | Accepted |
| ADR-011 | No network access in v1 | Accepted |
| ADR-012 | Git Flow branching with a protected main | Accepted |
| ADR-013 | The renderer seam lives in editor/canvas, not core/spi | Accepted |
| ADR-014 | Composable naming exemption for ktlint | Accepted |
| ADR-015 | Component catalog is an editor-owned seam; tree-panel DnD is M4's drag surface | Accepted |
| ADR-016 | PropDefinition schema lives in core/model; the inspector is fully data-driven | Accepted |
| ADR-017 | Undo coalescing via Command.coalesceKey | Accepted |
| ADR-018 | Codegen v1: golden file as contract, in-process compile gate, renderer-married emission | Accepted |
| ADR-019 | Project export: bundled wrapper, lightweight formatter, split write path | Accepted |
| ADR-020 | Theming: theme-as-command, project-driven canvas scheme, AppTheme codegen | Accepted |
| ADR-021 | Image resources: ResourceRef + classpath strategy, Res.drawable migration deferred to Phase 2 | Accepted |
| ADR-022 | Packaging: vanilla jpackage over Conveyor; per-OS signing in a tagged release workflow | Accepted |
| ADR-023 | Editor preferences: a dedicated core/prefs store; Phase-1 panels are resizable, not dockable | Accepted |
| ADR-024 | Reusable components: reference-not-inline, resolved at render and codegen | Accepted |
| ADR-025 | Crash recovery: an atomic config-dir autosave sidecar, cleared only on a clean state | Accepted |
| ADR-026 | Device preview frames: a fixed profile registry, per-screen selection as a command | Accepted |
| ADR-027 | Root-agnostic node editing: one command family edits screens and components alike | Accepted |
| ADR-028 | Component parameters: a ParamRef prop value, and the schema 1→2 bump it forces | Accepted |
| ADR-029 | Safe regeneration: a manifest of owned output, header as a fallback signal | Accepted |
| ADR-030 | Responsive overrides live on the node as an additive per-breakpoint map (schema v7) | Accepted |
| ADR-031 | Editor chrome stays Material 3, not Jewel | Accepted |
| ADR-032 | Re-opening ViewForge-owned output: round-trip of own output, not parsing | Accepted |
| ADR-033 | Cross-project component library: a config-dir folder of per-component files, copied into the document on use | Accepted |
| ADR-034 | Read-only data binding: screen state, sample data, a repeat node, no evaluation | Accepted |
| ADR-035 | Interactive state and events: a closed structured action model, no evaluation, consent-acknowledged | Accepted |
| ADR-036 | KMP multi-target exporter: TargetDefinition routing, commonMain + per-target source sets | Accepted |
| ADR-037 | Responsive codegen: BoxWithConstraints width-branching, thresholds owned by AndroidTarget | Accepted |
| ADR-038 | Android compile gate: in-process compilation against Compose-Android, no Android SDK | Accepted |
| ADR-039 | Screen-to-screen navigation: Navigate action, injected onNavigate callback, App() when-host | Accepted |
| ADR-040 | Web target (Kotlin/Wasm): CanvasBasedWindow entry, version-pinned, two-tier CI gate | Accepted |

## Browse by topic

- Platform and application shell: ADR-001, ADR-013, ADR-014, ADR-022, ADR-031
- Rendering and canvas: ADR-002, ADR-009, ADR-026
- Scope, phasing, and offline stance: ADR-003, ADR-004, ADR-011
- Data model and IR: ADR-005, ADR-006, ADR-016, ADR-028, ADR-030
- Framework packages, SPI, and targets: ADR-007, ADR-008, ADR-015, ADR-036, ADR-037, ADR-040
- Code generation and export: ADR-010, ADR-018, ADR-019, ADR-021, ADR-029, ADR-032, ADR-038, ADR-039
- State, history, and undo: ADR-017
- Theming: ADR-020
- User components and reuse: ADR-024, ADR-027, ADR-033
- Data binding and interactivity: ADR-034, ADR-035
- Editor preferences, panels, and persistence: ADR-023, ADR-025
- Git workflow and releases: ADR-012

## Records

### ADR-001 — Desktop application, not web

**Status:** Accepted

**Context.** The editor could be a Compose Desktop app, a browser app backed by a local process, or a hybrid shell embedding a webview.

**Decision.** Native Compose Multiplatform desktop application (JVM).

**Rationale.** Because Compose is the first and primary supported framework, a Compose Desktop editor renders the target framework natively at zero integration cost. A browser editor would need Compose-in-Wasm bridging, which is real work on a less mature foundation. Filesystem access for reading and writing Kotlin projects is trivial natively and requires a companion process in a browser.

**Rejected.** Browser-based: better zero-install reach and a more natural future path for JS frameworks, but it inverts the cost structure for the framework that actually matters now. Hybrid with embedded webview: Compose Desktop has no built-in web engine, so embedding one means JCEF/KCEF, roughly 100 MB or more plus real platform-specific integration pain. Unjustifiable for a feature, JS framework support, that is explicitly deferred to Phase 5.

**Consequences.** Accepts per-OS packaging and signing burden. Accepts that Phase 5 JS-framework support will require revisiting the shell, likely embedding a browser engine at that point. The core IR, codegen, and component model carry over regardless, which is where the real value is.

### ADR-002 — Interpreted canvas, not compiled preview

**Status:** Accepted

**Context.** The canvas could compile generated Kotlin and render the result, or interpret the IR directly with real composables.

**Decision.** Interpret the IR at runtime.

**Rationale.** Compiling on each edit is orders of magnitude too slow for a WYSIWYG loop. It would also require locating or bundling a JDK, Kotlin compiler, and Gradle, inflating app size and complicating the future package story.

**Consequences.** Canvas and generated output can drift. This is mitigated by co-locating renderer and emitter per component and by making screenshot-diff testing a Phase 1 exit criterion. The divergence risk is real and permanent; it must be actively defended against, not assumed away.

### ADR-003 — No round-trip parsing in v1

**Status:** Accepted

**Context.** Tools like Onlook edit existing codebases bidirectionally. Doing this for Compose would be the headline feature.

**Decision.** v1 is one-way. The `.vforge` file is the source of truth; `.kt` is output.

**Rationale.** Parsing arbitrary Kotlin into a constrained IR is a compiler-grade problem. Real codebases contain control flow, custom composables, and computed values with no IR representation. Onlook's approach works partly because the browser DOM provides a live, inspectable tree mapped to source locations; Compose has no cross-target equivalent. Notably, Compose for Web renders to a canvas, not a DOM.

**Consequences.** Cannot open an existing Compose project and edit it visually. This is a genuine limitation to state plainly rather than obscure. If demanded later, the tractable version is a narrow marked region, such as `// region ViewForge`, regenerated wholesale, not general parsing.

### ADR-004 — Phase order: Desktop, Android, iOS, Web

**Status:** Accepted

**Context.** Compose Multiplatform supports four targets at differing maturity, with differing hardware requirements.

**Decision.** Desktop first, then Android, then iOS, then Web.

**Rationale.** Desktop is the editor's own platform, giving free dogfooding, and needs no extra toolchain. Android is mature and buildable on any OS. iOS requires macOS and Xcode to build and verify, hardware the developer does not currently have, making it impossible to validate. Compose for Web (Kotlin/Wasm) is the least mature target, with APIs and tooling still moving.

**Consequences.** iOS support is blocked on hardware, not effort. iOS codegen may be written early but must not be advertised until verified on real hardware.

### ADR-005 — Ordered modifier list in the IR

**Status:** Accepted

**Context.** Modifiers could be modeled as a map (name to value) or an ordered list.

**Decision.** Ordered list, with stable per-entry IDs.

**Rationale.** Compose's `Modifier` chain is non-commutative. Order changes rendering. A map would make entire categories of layout unreachable and cause the canvas to misrepresent output.

**Consequences.** The inspector must expose ordering and support reordering. This is more UI complexity than a property grid, and it is non-negotiable. Golden tests must include order-permutation cases.

### ADR-006 — Typed PropValue union, not strings

**Status:** Accepted

**Decision.** `PropValue` is a sealed hierarchy: `Literal`, `ThemeRef`, `ResourceRef`, `RawExpression`, and reserved `StateBinding`.

**Rationale.** Strings would force re-parsing at every consumer (inspector, validator, renderer, emitter) with inconsistent results. Typed values let the inspector be fully data-driven and let theme token renames propagate automatically.

**Consequences.** Slightly more verbose JSON. Adding a new value kind is a schema change. Both are acceptable prices.

### ADR-007 — SPI defined immediately, one implementation only

**Status:** Accepted

**Context.** The long-term goal is multi-framework support. Designing the abstraction now risks guessing wrong; deferring it entirely risks Compose assumptions permeating the core.

**Decision.** Define the SPI in `core/spi` from day one and route everything through it, but write only one implementation (Compose) until Phase 5. Enforce the core-to-package boundary with a build-failing architecture test.

**Rationale.** The boundary's value is preventing framework-specific leakage into core. The abstraction's shape should be revised against a real second implementation, not guessed with one data point.

**Consequences.** The SPI will almost certainly change when framework number two arrives. That is expected and fine. Some indirection cost in Phase 1 with no immediate payoff, accepted as the price of keeping the option open.

### ADR-008 — Compose Multiplatform is one package with four targets

**Status:** Accepted

**Decision.** Model Compose Multiplatform as a single framework package exposing multiple `TargetDefinition`s, not as four packages.

**Rationale.** Mirrors KMP's own source-set model (`commonMain`, `androidMain`, `iosMain`, `jvmMain`, `wasmJsMain`). The component model is shared across targets; only export routing and preview profiles differ.

**Consequences.** Establishes that package does not equal platform, which matters later. A React package would similarly need web and React Native targets.

### ADR-009 — Editor instrumentation for hit-testing, not the semantics tree

**Status:** Accepted

**Decision.** Capture node bounds via `Modifier.onGloballyPositioned` injected into each node's modifier chain; resolve clicks through a spatial index on a transparent overlay.

**Rationale.** The semantics tree is designed for accessibility and testing; it does not map one-to-one to IR nodes (some composables emit none, others merge), and it is a framework-specific concept other packages will not share.

**Consequences.** Zero-size nodes are unselectable by geometry, mitigated by the tree panel and an edit-mode minimum-size affordance. Coordinate transforms must be handled centrally to survive zoom and pan.

### ADR-010 — KotlinPoet for code generation

**Status:** Accepted

**Decision.** Generate via KotlinPoet 2.x's structural API rather than string templates.

**Rationale.** Structural emission manages imports automatically, escapes literals correctly, and makes malformed output much harder to produce. String concatenation would reintroduce a class of bugs that is a security concern (GC-1/GC-2 in Security), not just a quality one.

**Consequences.** KotlinPoet 2.x's changed wrapping behavior (no automatic space wrapping; the `♢` token marks safe wrap points) needs deliberate handling, backed by a formatter pass over output.

### ADR-011 — No network access in v1

**Status:** Accepted

**Decision.** The v1 application makes no network requests. No telemetry, no accounts, no sync, no update check, no AI features.

**Rationale.** Eliminates entire threat categories, simplifies the security posture to essentially local file handling, and removes privacy questions. None of it is needed for Phase 1.

**Consequences.** No auto-update (users download new versions manually) and no crash reporting. Any future network feature is a security-relevant change requiring a documented threat-model update.

### ADR-012 — Git Flow branching with a protected main

**Status:** Accepted

**Context.** Two models were considered: trunk-based development (short-lived branches merging directly to `main`) and Git Flow (`feature/*` to `develop` to `release/x.y.z` to `main`).

**Decision.** Git Flow. `main` contains only released, stable code; `develop` is the integration branch; `release/x.y.z` branches stabilize a version and are tagged on merge to `main`.

**Rationale.** The guarantee that `main` never contains in-progress or experimental work is worth the extra ceremony for this project specifically. ViewForge produces installers that users download and run, and a distributable desktop app benefits from an unambiguous "this is what shipped" branch. Release branches also provide a stabilization window where only release-blocking fixes land, and a clean base for cutting hotfixes against a released version.

**Rejected.** Trunk-based: lower overhead and fewer merge steps, which suits a solo developer. But it makes `main` a moving integration target, so "what is currently released" is only recoverable from tags rather than being a property of the branch itself.

**Consequences.** More merge steps per change, and two permanent branches to keep protected. The back-merge from `release/*` and `hotfix/*` into `develop` is a required step that is easy to forget. Skipping it silently reintroduces already-fixed bugs, so it is written into the release checklist rather than left to memory. Agents must be told to branch from `develop`; branching from `main` by default would violate the model.

### ADR-013 — The renderer seam lives in editor/canvas, not core/spi

**Status:** Accepted

**Context.** The architecture document sketches `ComponentRenderer` alongside the other SPI interfaces in `core/spi`. But a renderer that draws real Compose must be `@Composable`, and `@Composable` is a Compose type. Putting it in `core/spi` would violate the non-negotiable rule that `core` never depends on Compose (CLAUDE.md rule 1, ADR-007), which an architecture test is meant to enforce. The docs already flag the split ("only the renderer half needs the framework"); M2, the first UI code, forced the question of where that half lives.

**Decision.** Keep `core/spi` Compose-free (schema/data only, still just a marker through M2). The Compose-typed rendering seam is a tiny `fun interface CanvasRenderer { @Composable fun Render(root: Node) }` in `editor/canvas`. The actual walk and per-component renderers live in `packages/compose` (`ComposeRenderer` / `RenderNode`). `:app`, the one module allowed to name the Compose package, binds the two in `Main.kt`.

**Rationale.** The editor drives rendering through a type it owns, and never imports the Compose package. `packages/compose` need not depend on the editor, avoiding a wrong-direction or cyclic dependency, because `:app` does the wiring. One implementation before one abstraction (ADR-007): no component/renderer registry SPI is introduced until it is actually needed (M3 and later), so the seam stays a single function.

**Rejected.** A `@Composable` interface in `core/spi`, which is impossible without a Compose dependency in core. A registry interface in `editor/canvas` implemented by `packages/compose`, which makes the framework package depend on the editor and pre-commits an abstraction shape M3 would rework.

**Consequences.** When a second framework or dynamic package loading arrives (Phase 5), this seam grows into the richer `ComponentRenderer` registry the SPI sketch anticipates, revised against a real second implementation rather than guessed now. Until then, adding a component is a local change in `packages/compose`.

### ADR-014 — Composable naming exemption for ktlint

**Status:** Accepted

**Context.** M2 introduced the first Compose UI code. Composable functions are PascalCase by Compose convention (they emit UI rather than compute values), which the standard ktlint `function-naming` rule rejects, failing `spotlessCheck`.

**Decision.** Exempt `@Composable`-annotated functions from `function-naming` via `ktlint_function_naming_ignore_when_annotated_with = Composable`, set as an `editorConfigOverride` in the `viewforge.kotlin-library` convention plugin.

**Rationale.** Matches the near-universal Compose convention. The override is set in the convention plugin rather than `.editorconfig` because spotless 6.x did not reliably load the property from `.editorconfig` in testing; the convention plugin is the authoritative place for lint rules anyway (it already pins the ktlint version). Harmless for `core/*`, which has no composables.

**Consequences.** One override key to carry. If spotless/ktlint later load it cleanly from `.editorconfig`, this can move there for locality.

### ADR-015 — Component catalog is an editor-owned seam; tree-panel DnD is M4's drag surface

**Status:** Accepted

**Context.** M4 (mutation and history) needs two framework-dependent facts the editor must not hardcode: the list of components to offer in the palette, and, per type, whether it accepts children and which slots it has (for drop validation). The architecture document sketches this as `ComponentDefinition` in the SPI, but ADR-007 and ADR-013 caution against putting framework abstractions in `core` prematurely or letting `packages/compose` depend on the editor. M4 also has to pick a drag surface for reorder/reparent: the canvas (C7, geometric) or the tree/layers panel (T2).

**Decision.** Define a minimal, Compose-free `ComponentCatalog` interface (plus `PaletteEntry`) in `editor/state`: palette list, `newNode(type)`, `acceptsChildren`, `slotsOf`. `packages/compose` exposes its catalog as plain data (`ComposeComponents`) using its own types; `:app` adapts that to `ComponentCatalog`, exactly as it adapts `ComposeRenderer` to `CanvasRenderer` (ADR-013). The catalog lists only the currently renderable component set, so the palette can never add a node the canvas cannot draw. M4 ships tree-panel drag-and-drop (T2) as the drag surface. Add-via-palette is click-to-insert into the current selection.

**Rationale.** Keeps `core` free of framework knowledge and preserves the dependency direction (package never depends on the editor) without pre-committing the richer `PropDefinition` schema the inspector will need. That arrives at M5, revised against real use (ADR-007). Tree drag-and-drop gives unambiguous, well-defined drop targets (a flat row list with recorded bounds) and correct index semantics, where canvas geometric drag-and-drop would need drop-zone math that must also survive future zoom/pan, more risk for the same command/history core.

**Rejected.** `ComponentDefinition` in `core/spi` now (premature abstraction with one implementation, ADR-007). `packages/compose` implementing the editor interface directly (wrong-direction dependency, ADR-013). Canvas geometric drag as M4's surface (heavier and riskier; deferred as a focused follow-up alongside palette-drag P2a).

**Consequences.** The palette and drop validation are fully data-driven and grow automatically as the catalog grows (with the renderer, at M6). Canvas drag-to-reparent (C7) and drag-from-palette (P2a) remain open P0 items for a later milestone. When a second framework or the M5 inspector arrives, this seam grows into the fuller SPI schema, revised against real use, not guessed.

### ADR-016 — PropDefinition schema lives in core/model; the inspector is fully data-driven

**Status:** Accepted

**Context.** M5 makes the inspector edit props and modifiers with typed controls, generated from a schema (`PropDefinition` / `PropType`, `ModifierDefinition`) rather than per-component UI (I1). That schema is framework knowledge, but it is also pure data that both the framework package (which authors it) and the editor (which renders controls from it) need. ADR-015 put the smaller `ComponentCatalog` / `PaletteEntry` seam in `editor/state` and had `:app` adapt the compose package's own plain data, which duplicated the shape. The question is where the richer prop schema should live.

**Decision.** Put `PropType`, `PropDefinition`, `ModifierArg`, and `ModifierDefinition` in `core/model` as pure, non-serialized data. `packages/compose` builds real `PropDefinition`s (it already depends on `core/model`), the `ComponentCatalog` interface in `editor/state` returns them, and `:app`'s adapter passes them straight through with no mapping. The inspector iterates `catalog.propsFor(type)` and `catalog.modifierCatalog` and dispatches purely on `PropType`, with no per-component branching.

**Rationale.** These types reference `PropValue`, which is already in `core/model`, and the data model document sketches `PropDefinition` as core schema. Homing them there removes the ADR-015 duplication and keeps the dependency direction clean (package to core, editor to core; package never depends on the editor). They are not `@Serializable`: they describe the package's runtime capabilities, not the persisted document, so they never enter the `.vforge` format or need migration.

**Rejected.** Duplicating the schema in `packages/compose` and mapping in `:app` (needless boilerplate, drift risk). Putting it in `core/spi` (still a marker module; would pull richer types into the SPI before a second framework justifies the shape, ADR-007).

**Consequences.** Adding a component or modifier is data-only: author its schema in the compose catalog and the inspector picks it up. The editor-owned `ComponentCatalog` interface stays the seam (ADR-013, ADR-015); only the data types moved to core. Enum value lists in the catalog must stay in lockstep with the renderer's parsers (`render/Values.kt`), enforced by the honesty rule, not the compiler.

### ADR-017 — Undo coalescing via Command.coalesceKey

**Status:** Accepted

**Context.** A slider/stepper drag or typing into a text field emits many `SetProp`/`SetModifierArg` commands per second. Recording each as its own history entry (D3) makes undo useless: one Ctrl+Z should reverse the whole gesture, not one keystroke. The M4 `History` recorded every command verbatim.

**Decision.** Add `val coalesceKey: Any? get() = null` to `Command`. When an executed command has a non-null key equal to the top undo entry's key and the redo stack is empty, `History.execute` merges them: it keeps the original entry's inverse (so undo reverts the entire run) and swaps in the latest command (so redo reaches the final state). `SetProp` keys on `(nodeId, "prop", key)`; `SetModifierArg` on `(nodeId, modifierId, key)`; structural commands leave the key null and never coalesce.

**Rationale.** A single captured inverse plus the latest command is exactly the endpoints of the run, which is all a linear history needs. Keying by target means switching to a different prop/node/modifier naturally starts a fresh entry, with no explicit begin/end transaction bracketing the gesture, which the inspector controls would otherwise have to signal on drag start/stop.

**Rejected.** Explicit transactions (begin/commit around a gesture): more plumbing through every control for the same result. Time-window coalescing: fragile and surprising across pauses.

**Consequences.** Continuous edits are one undo step and the canvas still updates live per keystroke. Coalescing is deliberately conservative (interrupted by any differently-keyed command or an undo), so it never silently swallows a distinct edit. `CompositeCommand` remains for genuinely atomic multi-part edits (such as cut); the two mechanisms are complementary.

### ADR-018 — Codegen v1: golden file as contract, in-process compile gate, renderer-married emission

**Status:** Accepted

**Context.** M6 turns the IR into Kotlin/Compose source. Three things had to be pinned: how output is proven correct, how the emitter stays faithful to the canvas, and a few formatting/ordering choices that are otherwise arbitrary and would drift.

**Decision.**

- Emission mirrors the renderer. Codegen reuses the interpreter's same pure value layer (`render/Values.kt`: the color parser, alignment/arrangement parsers, `paddingSpec`/`sizeSpec`), and each component/modifier emitter is written beside its renderer with the same argument order. The generated tree is the drawn tree (Technical Notes, section 2). A `CatalogConsistencyTest` fails the build if a catalog enum value has no matching emission, so the three cannot silently diverge.
- Golden file is the contract. Every `.vforge` fixture under `resources/golden/` asserts byte-for-byte against a committed `.kt`, covering every supported component and modifier plus a modifier-order permutation. Fixtures are exempt from spotless (they are output, not source).
- Compilation is the real gate. `CompilationTest` compiles the generated source in-process with kotlin-compile-testing (kctfork) and the Compose compiler plugin registered, asserting `OK` (G2/GC-6). This is what `codegen-verify.yml` runs; string equality alone can pass on uncompilable output (Technical Notes, section 14).
- Root modifier order is the caller's `modifier` first, then the node's own chain (`modifier.fillMaxSize()...`), resolving the open question in Data Model section 12.1 the Compose-conventional way.
- KotlinPoet's explicit `public` on generated functions is accepted as-is; KotlinPoet offers no toggle. Final visibility/format normalization is the G7 formatting pass, which lands with export (M7), not baked into M6 goldens.

**Rationale.** Reusing the render value layer makes canvas/codegen divergence a compile error rather than a discipline problem. The layered golden plus compile check catches the two distinct failure classes (formatting regression versus invalid code) the milestone requires. In-process kctfork keeps the whole gate inside `:packages:compose:test`, so no separate CI job or Gradle fixtures module is needed.

**Rejected.** A separate Gradle module that compiles emitted fixtures against real Compose Desktop: more faithful to a user build, but heavier and outside `:packages:compose:test`; revisit if kctfork's in-process classpath proves insufficient. Building code by string templates: a security anti-pattern (GC-1/GC-2). Emitting a broader component/modifier set now: deferred; depth over breadth until M9.

**Consequences.** Adding a component/modifier is a renderer plus emitter plus golden-fixture triple, and the compile gate guarantees it actually builds. kctfork, the Kotlin compiler-embeddable, and the Compose compiler plugin embeddable are new test-only pinned dependencies, forced to the catalog `kotlin` version so the plugin matches the compiler it registers into. Generated output currently carries an explicit `public` and KotlinPoet's import block until the G7 pass normalizes it at export.

### ADR-019 — Project export: bundled wrapper, lightweight formatter, split write path

**Status:** Accepted

**Context.** M7 exports a project two ways (FEATURES G4/G5): loose `.kt` files, and a full Compose Desktop scaffold that must run with `./gradlew run` unmodified. Three things needed pinning: how the scaffold supplies the binary Gradle wrapper, how the G7 formatting pass is done (ADR-018 deferred it here), and where the write orchestration lives without breaking the module boundaries.

**Decision.**

- Bundle the verified wrapper. The scaffold ships this repo's own checksum-verified `gradle-wrapper.jar`, `gradlew`, and `gradlew.bat` as resources under `packages/compose` (`/scaffold/*`), copied verbatim on export. `gradlew` is written with the POSIX execute bit set so `./gradlew run` works on Unix without a manual `chmod`. Reusing our own wrapper satisfies "runs unmodified" while keeping to a known-good artifact (Security DS-5).
- A lightweight, deterministic G7 formatter, not an embedded ktlint engine. KotlinPoet already manages imports, 4-space indentation, and wrapping; the one non-idiomatic artifact it emits is an explicit `public` (no toggle, per ADR-018). `KotlinFormatter` strips exactly that. It stays golden-testable with no new runtime dependency (Security DS-6). The formatter is a seam: a richer implementation can replace `format()`'s body later.
- Split the pipeline across the modules that own each concern. The Compose desktop target exporter (`packages/compose/targets/DesktopExporter`) is pure: it assembles a bundle of `ExportFile`s (formatted screens built with KotlinPoet, scaffold text from `GradleScaffold`, and the wrapper binaries) and never touches disk. The writer (`core/project/ProjectExporter`) is framework-agnostic and drives every write through the existing `GuardedWriter`, so export inherits the same path-safety guarantees as project save (root confinement, traversal/symlink rejection, reserved-name checks, atomic replace, Security section 5). The shell triggers export through a Compose-free `ProjectExportService` seam in `editor/state` that `:app` binds to those two, exactly like the renderer/catalog wiring (ADR-013).
- Scaffold build scripts are flat templates. `build.gradle.kts`/`settings.gradle.kts` are Kotlin DSL but carry no user prop values; the only user-derived datum is the project name, reduced to a `[a-z0-9-]` slug. So KotlinPoet (CLAUDE.md rule 4, aimed at the generated UI Kotlin) is neither necessary nor practical for them, and GC-2's injection concern does not arise. The generated screens and `Main.kt`, which do derive identifiers from user input, are built structurally with KotlinPoet.
- Pinned scaffold versions are constants mirroring the catalog. The version catalog is a build-time artifact with no runtime accessor, so the emitted Kotlin/Compose/Gradle/JDK versions live as constants in `GradleScaffold`, commented to be kept in lockstep with `libs.versions.toml`.

**Rationale.** Reusing the guarded writer means export gets path safety for free rather than reimplementing it. Keeping the target exporter pure (bundle in, no I/O) matches the `CodeGenerator` SPI contract and keeps the framework package off the disk. A targeted formatter delivers the one normalization the emitter actually needs without dragging a CLI-oriented engine into the runtime.

**Rejected.** Embedding `ktlint-rule-engine` at runtime (a large dependency tree for one `public` removal; DS-6). Synthesizing the wrapper jar or omitting it and telling users to run `gradle wrapper` (fails "runs unmodified"). Putting the write orchestration in `packages/compose` (would make the framework package do disk I/O, against the SPI's purity) or generalizing the SPI with target/export types now (ADR-007, no second framework to shape them against). Full byte-for-byte goldens for `Main.kt` (asserted behaviorally instead; the screen files are pinned against the M6 golden minus `public`, and the compile gate proves both still build).

**Consequences.** Export is end-to-end and dogfoodable from the toolbar. Adding a component/modifier still costs only its renderer plus emitter plus golden (ADR-018); export picks it up for free. The bundled wrapper artifacts must be refreshed when the repo's own wrapper is upgraded (they are byte-copies). The minimal export UI runs synchronously on the UI thread, fine for the small file counts of Phase 1; moving codegen/IO to `Dispatchers.IO` (Architecture section 8) is a later refinement. An actual `./gradlew run` of an exported project is not verified in CI (it needs network to resolve Compose artifacts); the in-process compile gate against real Compose (G2/GC-6) is the offline stand-in, and a scaffold smoke build is a candidate for the M10 packaging matrix.

### ADR-020 — Theming: theme-as-command, project-driven canvas scheme, AppTheme codegen

**Status:** Accepted

**Context.** M8 makes the project theme editable (H1), previewable in light/dark (H2), referable from props (H3, already shipped at M5), rename-propagating (H5), and code-generatable (H4). Four things needed pinning: how theme edits enter the undo model, how the canvas reflects the theme (not just props that name a token), how a token rename reaches every reference, and how the generated `MaterialTheme` wrapper is produced and wired.

**Decision.**

- Theme edits are commands. The theme is a top-level `Project.theme`, so a whole-value `SetTheme` (with the ADR-017 `coalesceKey` keyed by token field, so a hex scrub or size stepper is one undo step) sits beside the M4/M5 node commands. Add/remove/rename never coalesce. `EditorState` exposes a small typed API (`setColor`/`addColor`/`renameColor`, and typography/shape/spacing twins); the modal `ThemeEditor` dialog is a pure data-driven view over it, so the canvas updates live because the document is Compose state.
- The canvas `MaterialTheme` is built from the project theme. `projectColorScheme`/`projectShapes` (pure, in the render layer) overlay the project's Material-named `colors.*`/`shapes.*` tokens onto the Material defaults. This is why editing `colors.primary` recolours even components that never named the token (a Button's container). The previous wrapper used stock `lightColorScheme()`, so theme edits were invisible unless a prop referenced a token. `canvasDark` (transient view state, toggled from the toolbar) picks which half of each pair to show.
- Rename propagation is one command. `RenameThemeToken` renames the theme map key and rewrites every `PropValue.ThemeRef` across all screens via the pure, identity-preserving `Node.mapThemeRefs`, in a single undoable step. It is a no-op (never merges/clobbers) when the source is absent or the target already exists.
- Theme codegen is a separate method, assembled by the target exporter. `ThemeEmitter` builds `Theme.kt` (a `@Composable AppTheme(darkTheme, content)` wrapper) with KotlinPoet's structural API, the code twin of `projectColorScheme`/`projectShapes` (ADR-018), so canvas and compiled output agree. It is exposed as `ComposeCodeGenerator.generateTheme(project)` (returns null for an empty theme), not folded into the `CodeGenerator.generate()` SPI, which stays screens-only so the M6 golden suite's `generate().single()` contract is untouched. `DesktopExporter` emits `Theme.kt` into the Gradle scaffold and wraps `Main` in `AppTheme` when the theme is non-empty, the same place `Main.kt` and the wrapper already live (ADR-019). Loose-file export (G4) omits it: a pasted screen uses the host project's own theme. Custom (non-Material-named) typography tokens, previously an M6 TODO, now emit an inline `TextStyle(...)` mirroring the renderer's `resolveTextStyle`; `spacing` (not a Material concept) generates as a simple `AppSpacing` object (Data Model section 8).

**Rationale.** Routing theme edits through commands gives undo/redo and live update for free and keeps CLAUDE.md rule 3 intact. Building the canvas scheme from the theme is what makes H1's "edits apply live across the canvas" literally true rather than "true only for token-referenced props". Keeping `generate()` screens-only avoids disturbing every existing golden while still delivering H4 through the exporter, which is already the home of target-level assembly. Sharing the Material-slot set and color literal builder between render and codegen (one pure layer) keeps the two from drifting.

**Rejected.** A per-field theme command set (needless surface for a small structure). Folding the theme file into `generate()` (breaks the `.single()` golden contract and the SPI's screens-only shape for no gain). A docked theme panel or an inspector tab (competes for the already-tight horizontal space at 1280 px; a modal keeps the four working surfaces intact). Setting `MaterialTheme.typography` on the canvas wrapper (the per-`Text` `resolveTextStyle` path already themes token-referenced text identically to the generated output, so a second resolution path would only add drift risk). No schema change was needed: `Theme` already carries all four maps, so there is no migration.

**Consequences.** Theming is end-to-end and dogfoodable. Adding a themeable modifier/prop picks up the token picker and codegen for free. The `AppTheme` wrapper's property initializers carry KotlinPoet's native 2-level continuation indent; normalizing that is a future job for the `KotlinFormatter` seam (ADR-019), not baked into M8. Removing a token leaves any dangling references to fall back gracefully at render/codegen rather than being rewritten, a deliberate choice, since removal (unlike rename) has no obvious replacement target.

### ADR-021 through ADR-040 — Post-Phase-1 decisions

Full text for ADR-021 onward lives in `_docs/DECISIONS.md` in the repository. Summaries below.

**ADR-021 — Image resources: ResourceRef, classpath strategy.** Images are modeled as `ResourceRef`s resolved from the project's `assets/` sidecar. Desktop export copies assets to `src/main/resources/`. The Phase-2 migration to `Res.drawable` (KMP resources API) is in ADR-036/ADR-021 amendment.

**ADR-022 — Packaging: vanilla jpackage.** Compose Desktop's native distributions via jpackage over Conveyor. Per-OS signing in a tagged release workflow (`.github/workflows/release.yml`). No auto-update (contradicts ADR-011).

**ADR-023 — Editor preferences: `core/prefs`.** A dedicated preferences module with its own `prefsVersion`, independent of `.vforge` `schemaVersion`. Panels are resizable (not dockable) in Phase 1; layout persists via `PreferencesStore` using `GuardedWriter`.

**ADR-024 — Reusable user components: reference-not-inline.** A `vforge.userComponent` node holds only a component id; the definition is resolved at render and codegen time. Extract is a `CompositeCommand`. Parameters deferred. Amendment: component library as per-file config-dir store (ADR-033).

**ADR-025 — Crash recovery: autosave sidecar.** One `recovery.json` in the config dir, written while dirty and cleared only on a clean state. Loading is total (corrupt → no recovery). Separates recovery (user work) from preferences (chrome).

**ADR-026 — Device preview frames: profile registry.** `DeviceProfile` ids are self-describing (`desktop_1280x800`, `custom_WxH`, `android_*`). Profile selection is an undoable command on `Screen.previewProfile`. Amendment (#220): profiles moved onto `TargetDefinition` for Phase-2 Android density and insets.

**ADR-027 — Root-agnostic node editing.** All node commands point at `rootId` (a screen or component id) via `Project.updateRoot(id)`. Commands were previously `screenId`-only. Enables component-in-place editing.

**ADR-028 — Component parameters: `PropValue.ParamRef`.** A `{"kind":"param"}` value references a named parameter of the enclosing `ComponentDef`. Forward-incompatible → schema 2 / `M1to2`.

**ADR-029 — Safe regeneration: export manifest.** A `.viewforge/manifest.json` records owned paths. Re-export replaces owned files, deletes orphans, and refuses to touch unowned files. Header fallback for adopting an earlier plain export.

**ADR-030 — Responsive overrides on the node.** `Node.responsive: Map<String, Map<String, PropValue>>` — outer key is a breakpoint id, inner map is prop-name → override value. Base `props` is the compact default. Semantically forward-incompatible → schema 7 / `M6to7`. Breakpoint thresholds owned by the target (ADR-037).

**ADR-031 — Editor chrome: Material 3, not Jewel.** Jewel requires JetBrains Runtime, complicating packaging. Material 3 is already wired with an independent light/dark chrome toggle.

**ADR-032 — Re-opening own output.** Supported only via the IR sidecar (`.viewforge/project.vforge`) and manifest ownership gate — not by parsing Kotlin. Fails loud if the sidecar or manifest is absent/corrupt.

**ADR-033 — Cross-project component library.** `library/<id>.json` files in `ConfigDir`, one per `ComponentDef`. Dropped into a document by copy-on-use (not live reference), so `.vforge` stays self-contained. Amendment (#234): bundles the transitive closure; drag-from-library lands the drop first, then prompts for a name.

**ADR-034 — Read-only data binding.** `Screen.state` / `ComponentDef.state` hold typed, sample-backed `StateField`s. `PropValue.StateBinding(path)` is a structural path navigated by lookup, never evaluated (PF-4). `vforge.repeat` renders its template per sample row. Schema 3→6 (nested lists, component-local state, interactive events each claim a version).

**ADR-035 — Interactive state and events: closed action model.** `Action` is a sealed hierarchy (`SetState`, `Toggle`, `Adjust`, `AppendRow`, `RemoveRow`, `Navigate`). No evaluator — dispatch is a `when` over the closed type. Runs in C13 run-mode only; design canvas stays static. Light per-project acknowledgment (not a hard opt-in). Schema 6 / `M5to6`.

**ADR-036 — KMP multi-target exporter.** `MultiplatformExporter` routes files via `TargetDefinition.sourceSetFor()`. `commonMain` for shared screens/components; `jvmMain`, `androidMain`, `wasmJsMain` for target entries. One exporter, N targets.

**ADR-037 — Responsive codegen: `BoxWithConstraints` branching.** The base `props` value is emitted unconditionally; each override breakpoint wraps the overriding prop in a `BoxWithConstraints { if (maxWidth < threshold.dp) … else … }` block. Thresholds are owned by `AndroidTarget.breakpoints`. Fail-loud on base-absent overrides; custom-emission nodes emit `val`s so overridden props hoist cleanly.

**ADR-038 — Android compile gate: in-process, no SDK.** `CompilationTest` in `:packages:compose:test` compiles the generated `androidMain`/`commonMain` output against Compose-Android using kctfork. No Android SDK, no emulator. Covers navigation, state, responsive, dropdowns, and component-local state.

**ADR-039 — Screen-to-screen navigation.** `Navigate(screenId)` action generates an injected `onNavigate: (String) -> Unit` callback on navigating screens, and a generated `App()` `when`-host that switches the active screen. No navigation library, no `.vforge` schema change (`Action.Navigate` was already in schema v6). Live canvas preview switching in run-mode.

**ADR-040 — Web target (Kotlin/Wasm): `CanvasBasedWindow`, two-tier CI.** `WasmTarget` routes `Main.kt` to `wasmJsMain`. `CanvasBasedWindow` is `@ExperimentalComposeUiApi`; generated files emit `@file:OptIn(ExperimentalComposeUiApi::class)`. Browser entry loads `app.js` from `index.html`. CI: structural tests on Forgejo (no browser) + `wasmJsBrowserTest` via headless Chrome on GitHub Actions. No schema change.

## Adding a new decision

Use this template when a choice would otherwise be re-litigated later.

```text
## ADR-NNN — <title>

**Status:** Proposed | Accepted | Superseded by ADR-NNN

**Context.** What forces are at play?

**Decision.** What was chosen?

**Rationale.** Why this over the alternatives?

**Rejected.** What else was considered, and why not?

**Consequences.** What becomes easier? What becomes harder? What did we accept?
```

## Related pages

- [Architecture](Architecture) for the module boundaries and rendering model these decisions shape
- [Data Model](Data-Model) for the IR and `.vforge` format behind ADR-005, ADR-006, and ADR-016
- [Features](Features) for the capabilities behind the milestone ADRs (M4 through M8)
- [Technical Notes](Technical-Notes) for the hard problems behind ADR-002, ADR-018, and ADR-019
- [Security](Security) for the GC, DS, and FW requirements cited by ADR-010, ADR-018, and ADR-019
- [Scope and Roadmap](Scope-and-Roadmap) for the phase order behind ADR-003 and ADR-004
- [Getting Started](Getting-Started) for the Git Flow workflow behind ADR-012