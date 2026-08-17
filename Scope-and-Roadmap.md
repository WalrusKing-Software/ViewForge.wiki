# Scope and Roadmap

This page describes what ViewForge is intended to do, what it deliberately excludes in v1, and the planned order of targets, phases, and milestones.

## Product definition

ViewForge is a local-first desktop WYSIWYG editor that produces idiomatic Compose Multiplatform source code. It is architected so that support for additional languages and frameworks can be added later as packages.

In concrete terms, ViewForge is:

- A Compose Desktop application written in Kotlin/JVM that runs on Windows, macOS, and Linux.
- An editor where a UI tree is built on a canvas rendered by the real Compose runtime, giving genuine WYSIWYG fidelity rather than an approximation.
- A code generator that turns the edited UI tree into readable, hand-editable Kotlin/Compose source files.
- A project format, `.vforge`, that is the editor's source of truth and is versioned and diffable.

## Primary user

The initial primary user is the author, building real Compose Multiplatform projects.

ViewForge is designed for a developer who can read Kotlin and will hand-edit generated output. It is not designed for a non-technical no-code user. This assumption justifies prioritizing the quality of generated code over hand-holding in the editor UI.

## What ViewForge is not in v1

Explicit non-goals are recorded so they do not quietly enter scope later.

ViewForge v1 is not:

- A full IDE. It has no Kotlin editing, no debugger, and no refactoring tools.
- A code round-trip tool. v1 does not parse arbitrary hand-written Compose source back into the editor.
- A build system. ViewForge generates source; the user compiles and runs it in their own IDE and Gradle setup. ViewForge does not bundle a JDK, Gradle, Android SDK, or Xcode toolchain.
- A backend or app-logic builder. There are no visual state machines, database bindings, or API designers in v1. ViewForge covers UI structure and styling only.
- Cloud-connected. There are no accounts, sync, or telemetry in v1.

Additional explicit non-features for v1 include:

- Round-trip parsing of hand-written Compose
- Visual state management or data binding
- Navigation graph editing
- Backend, API, or database integration
- Real-time collaboration
- AI-assisted generation
- Cloud sync, accounts, and telemetry
- Animation timeline editing
- Plugin marketplace

## Roadmap at a glance

| Phase | Target | Status |
| --- | --- | --- |
| 1 | Compose Desktop (JVM) | **Feature-complete — released as v0.1.0-alpha-1** |
| 2 | Android target | Planned (next) |
| 3 | iOS target | Blocked on macOS hardware |
| 4 | Web target, Kotlin/Wasm | Planned, experimental |
| 5 | Framework package SDK for non-Compose frameworks | Future |

Each phase must be end-to-end complete and used for real work before the next phase begins. A later phase must not be started as a way to avoid a hard problem in the current phase.

## Phase 1: Compose Desktop

Status: **Feature-complete — released as v0.1.0-alpha-1 (first public alpha).** All exit criteria below
are met, and the editor has been used to build real screens. Milestones M0–M10 are done; the alpha
shipped an **unsigned** Windows installer (signing is a later release-engineering step).

Goal: build a non-trivial desktop screen in the editor, export it, compile and run it outside the editor, and have it look the same.

### Phase 1 scope

- Editor shell: canvas, component palette, layer/tree panel, and property inspector.
- Core IR and `.vforge` file format with schema versioning.
- Live interpreted rendering of the IR using real Compose composables.
- Selection, drag-to-reparent, reorder, delete, and undo/redo.
- A constrained component set and modifier set.
- Kotlin/Compose code generation via KotlinPoet, emitting `commonMain`-compatible composables.
- Export as either loose `.kt` files or a full runnable Gradle project scaffold.

### Phase 1 exit criteria

All of the following must pass:

- A screen with nested `Column`, `Row`, and `Box` components, text, buttons, images, and a scrollable list can be built entirely in the editor.
- Exported code compiles with zero manual fixes.
- The rendered canvas and compiled output are visually identical, verified by screenshot diff.
- Save, close, and reopen restores the project losslessly.
- Undo/redo is correct across at least 50 mixed operations.
- Golden-file codegen tests cover every supported component and modifier.

## Phase 2: Android target

Status: Planned.

### Phase 2 scope

- Android target exporter with source-set-aware output, such as `commonMain` versus `androidMain`.
- Device preview frames, including viewport sizing, density scaling, and safe-area or system-bar insets.
- Android-specific validation warnings, such as touch target minimum sizes.

### Phase 2 exit criteria

- The same project exports to a runnable Android app.
- Canvas preview in an Android device mode matches the app on a real device or emulator within tolerance.

## Phase 3: iOS target

Status: blocked on macOS hardware.

### Phase 3 scope

- iOS target exporter.
- iOS device preview frames, including safe areas and notch or Dynamic Island insets.

The verification pipeline requires a Mac with Xcode. Codegen can be written and unit-tested without one, but visual verification cannot be completed without macOS hardware.

iOS support must not be claimed until it has been verified on real hardware. Untested codegen is a liability, not a feature.

## Phase 4: Web target, Kotlin/Wasm

Status: planned, experimental.

Compose Multiplatform for web is the least mature of the four targets. Its APIs and tooling are still moving. This phase is explicitly experimental and version-pinned, and should be expected to be revisited.

## Phase 5: Framework package SDK

Status: future.

Phase 5 begins only after Compose support is genuinely good.

The goal is to extract the framework-specific parts of the editor behind a stable SPI so that non-Compose packages become possible.

## Milestones

| Milestone | Definition of done |
| --- | --- |
| M0: Repository scaffolding | Modules, version catalog, CI, lint, and the documentation set are merged. |
| M1: IR and persistence | IR data classes exist, `.vforge` round-trips losslessly, the migration harness exists, and tests pass. |
| M2: Static canvas | A hardcoded IR tree renders as real Compose in the editor window. |
| M3: Selection and inspection | Click-to-select with hit-testing, selection overlay, tree panel, and read-only inspector work. |
| M4: Mutation and history | Add, delete, reorder, and reparent work through the palette and drag; undo/redo is correct. |
| M5: Property editing | The inspector edits props and modifiers with typed controls, and the canvas updates live. |
| M6: Codegen v1 | The full supported component and modifier set emits compiling Kotlin; golden tests pass; CI compiles generated output. |
| M7: Project export | Export works for loose files and for a runnable Gradle desktop project scaffold. |
| M8: Theming | The theme editor supports colors, typography, and shapes; props can reference theme tokens. |
| M9: Phase 1 complete | All Phase 1 exit criteria are met, and the editor has been used to build something real. |
| M10: Packaging | Signed installers exist for at least Windows and Linux, and the install path is documented. |

## Key scope risks

These risks are recorded because they directly affect what ViewForge will and will not attempt.

### Round-trip editing

Parsing hand-written Compose back into the IR is a compiler-grade problem. Arbitrary Kotlin contains control flow, custom composables, and computed values that have no IR representation.

This is the highest scope risk in the project and is mitigated by exclusion from v1. The editor owns the `.vforge` file; generated `.kt` files are output artifacts.

If round-trip support is demanded later, the tractable version is a narrow marked region, such as `// region ViewForge`, that is regenerated wholesale. General parsing is not the planned solution.

### Modifier chain combinatorics

Compose's `Modifier` API is large and order-sensitive. Supporting all modifiers is neither achievable nor testable.

The mitigation is a curated allowlist, plus an escape hatch for raw modifier expressions that are passed through to codegen unvalidated and flagged in the UI as unverified.

### Generated code quality drift

Generated code that compiles but is unpleasant to read would erode the core value of the project.

The mitigation is human-reviewed golden files plus a formatting pass over generated output.

### Canvas and output fidelity divergence

Because the canvas interprets the IR rather than executing generated code, the canvas and compiled output could drift.

The mitigation is automated screenshot diffing between the canvas render and compiled render. This is a Phase 1 exit criterion.

### Ecosystem churn

Compose Multiplatform moves quickly and has active deprecations.

The mitigation is to pin versions in the Gradle version catalog, upgrade deliberately, and never float versions.

### Premature multi-framework generalization

The long-term goal of framework packages creates pressure to generalize early.

The mitigation is that the SPI boundary exists from day one, but only one implementation, Compose, is written until Phase 5. Abstractions are revised against a second real implementation, not guessed in advance.

## Planning questions — resolved for v0.1.0-alpha-1

The following items were open during planning and were decided for the first release:

- **License:** Apache License 2.0 (chosen before the v0.1.0-alpha-1 release; see the repository `LICENSE`).
- **Editor chrome:** plain Material 3, not Jewel — avoiding the JetBrains Runtime dependency.
- **Packaging:** standard Compose Desktop packaging via vanilla jpackage, not Conveyor (ADR-022);
  the eventual pipeline is a tag-triggered workflow producing signed Windows/Linux installers with
  published checksums. The v0.1.0-alpha-1 build itself ships **unsigned, Windows-only** — code-signing
  and Linux packaging are later release-engineering steps.
- **Export model:** ViewForge owns a generated directory and regenerates it wholesale — safe
  regeneration replaces its own output and refuses to clobber unowned files (feature G10, ADR-029).
- **Gradle invocation:** the editor does not invoke Gradle; it generates source that the user builds.
- **AI assistance:** deferred entirely from v1, as it adds network, key-management, and
  prompt-injection surface without Phase 1 benefit.