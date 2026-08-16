# Getting Started

ViewForge is a Compose Desktop application written in Kotlin/JVM. It runs on Windows, macOS, and Linux.

Phase 1 (Compose Desktop) is feature-complete and shipping as v0.1.0-alpha-1 (first public alpha); Phase 2 (Android) is the next target. The instructions below build and run the editor from source.

## Prerequisites

### JDK 21

Use JDK 21. The project standardizes on JDK 21 and pins the toolchain in `gradle/libs.versions.toml`.

The README states JDK 17+ as the general minimum. Native packaging requires JDK 17+, and Compose Desktop requires at least JDK 11. JDK 21 is used as the installed toolchain to avoid a split JDK setup.

The pinned toolchain is applied through the `viewforge.kotlin-library` convention plugin.

### Git and repository access

ViewForge is hosted on a self-hosted Forgejo instance. Clone the repository and change into the project directory:

```bash
git clone <your-forgejo-repository-url>
cd viewforge
```

Replace `<your-forgejo-repository-url>` with the URL of the ViewForge repository on your Forgejo instance.

## Common commands

All build commands use the Gradle wrapper.

| Task | Command |
| --- | --- |
| Run the editor | `./gradlew :app:run` |
| Run all tests | `./gradlew allTests` |
| Run Compose package tests, including codegen golden tests | `./gradlew :packages:compose:test` |
| Apply formatting | `./gradlew spotlessApply` |
| Produce a native installer for the current operating system | `./gradlew :app:packageDistributionForCurrentOS` |

## Repository layout

```text
viewforge/
 ├── _docs/                       # all project documentation
 ├── build-logic/                 # convention plugins, shared Gradle config
 ├── gradle/libs.versions.toml    # single source of truth for versions
 ├── core/
 │   ├── model/                   # IR data classes, no framework deps
 │   ├── project/                 # .vforge serialization, migrations
 │   ├── command/                 # command pattern, undo/redo, history
 │   └── spi/                     # framework-package interfaces
 ├── editor/
 │   ├── canvas/                  # live IR rendering, hit-testing, overlays
 │   ├── panels/                  # palette, tree, inspector
 │   ├── state/                   # EditorState, selection, document session
 │   └── shell/                   # window, menus, dialogs, theming
 ├── packages/
 │   └── compose/                 # Compose framework package
 │       ├── components/          # component definitions + runtime renderers
 │       ├── modifiers/           # modifier definitions + renderers
 │       ├── codegen/             # KotlinPoet emitters
 │       └── targets/             # desktop, android, ios, wasm exporters
 ├── app/                         # desktop entry point, packaging config
 └── samples/                     # example .vforge projects used in tests
```

## Dependency versions

Dependency versions are pinned in `gradle/libs.versions.toml`. Dynamic versions are not used.

Upgrades should be made in the version catalog so that version changes remain one-file changes.

## Contributor orientation

Before making changes, read the documentation relevant to the area being changed:

- [Architecture](Architecture) for structural changes
- [Data Model](Data-Model) for the IR, `.vforge` format, props, and modifiers
- [Features](Features) for feature acceptance criteria
- [Technical Notes](Technical-Notes) for codegen, canvas, hit-testing, and performance
- [Security](Security) for file I/O, framework packages, and untrusted input
- [Architecture Decisions](Architecture-Decisions) for accepted and rejected design choices
- [Contributing](Contributing) for branching, commits, and workflow rules

When contributing code, branch from `develop`, not `main`. `main` holds only released code. `hotfix/*` branches are the exception and are used only for bugs in already-released versions.