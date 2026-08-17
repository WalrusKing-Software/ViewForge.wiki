# Welcome to ViewForge

**ViewForge** is a local-first, desktop WYSIWYG UI editor for Compose Multiplatform. It allows you to compose a UI on a live canvas rendered by the real Compose runtime and export clean, idiomatic Kotlin source code that you own and can comfortably hand-edit.

While Compose is the first supported framework, ViewForge is architected from the ground up to be extended with pluggable language and framework packages over time.

## Current Status

**v0.1.0-alpha-1 — first public alpha; Phase 1 (Compose Desktop) is feature-complete.** The editor
builds, edits, themes, and exports a non-trivial Compose Desktop screen end to end, and shipped an
**unsigned** Windows installer (`.msi`/`.exe`). See the [Changelog](https://forgejo.thortower.net/WalrusKing-Software/ViewForge/src/branch/main/CHANGELOG.md)
for the full feature list. Early software — expect rough edges. Phase 2 (Android) is the next target;
see [Scope and Roadmap](Scope-and-Roadmap).

The main documented v0.1.0-alpha-1 limitation is that Compose targets beyond Desktop (Android/iOS/Web)
are later phases. (Image files can now be imported from disk into a saved project — see the Changelog
and Features.)

## Core Principles

* **Desktop-First and Local-First:** The v1 application makes no network requests. There are no cloud accounts, no telemetry, no sync, and no update checks. Your projects live entirely on your machine.
* **Real Fidelity:** The canvas interprets the Intermediate Representation (IR) at runtime and calls real composables. It does not compile generated Kotlin to preview it, ensuring sub-frame WYSIWYG updates without the overhead of bundling a compiler.
* **Code as a Product:** Generated Kotlin is treated as a first-class artifact. Code generation uses KotlinPoet's structural API rather than string concatenation, ensuring the output is readable, idiomatic, and meant to be committed to your main repository.
* **Framework-Agnostic Core:** The editor core knows nothing about Compose. Framework knowledge lives in isolated packages behind a Service Provider Interface (SPI).
* **One-Way Generation:** ViewForge is not a round-trip code editor. The `.vforge` project file is the single source of truth, and `.kt` files are output artifacts. Parsing arbitrary hand-written Compose back into the IR is explicitly excluded from v1.

## Wiki Navigation

Dive into the documentation to learn more about the project, its architecture, and how to contribute.

### Getting Started
* **[Getting Started](Getting-Started)** - Prerequisites (JDK 21), repository layout, building, and running the editor locally.
* **[Scope and Roadmap](Scope-and-Roadmap)** - Project vision, phasing (Desktop, Android, iOS, Web), milestones, and tech stack.

### Technical Deep Dives
* **[Architecture](Architecture)** - High-level system design, module responsibilities, the interpreted rendering model, and the framework package system.
* **[Data Model](Data-Model)** - The Intermediate Representation (IR) and the `.vforge` project file schema.
* **[Features](Features)** - The feature backlog, supported Compose components, and the Phase 1 modifier allowlist.
* **[Technical Notes](Technical-Notes)** - Known hard problems, deep dives, and implementation details.
* **[Architecture Decisions](Architecture-Decisions)** - Architecture Decision Records (ADRs) detailing non-obvious choices, including what was rejected and why.

### Development and Operations
* **[Contributing](Contributing)** - Git Flow branching strategy, commit conventions, and the working agreement for human and AI contributors.
* **[Security](Security)** - The threat model, handling untrusted `.vforge` files, and safe code generation.
* **[FAQ](FAQ)** - Frequently asked questions about the project's direction and limitations.

---

*ViewForge is hosted on our private Forgejo instance. For issue tracking, pull requests, and source code, please refer to the main repository.*