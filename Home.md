# Welcome to ViewForge

**ViewForge** is a local-first, desktop WYSIWYG UI editor for Compose Multiplatform. It allows you to compose a UI on a live canvas rendered by the real Compose runtime and export clean, idiomatic Kotlin source code that you own and can comfortably hand-edit.

While Compose is the first supported framework, ViewForge is architected from the ground up to be extended with pluggable language and framework packages over time.

## Current Status

**v0.4.0-alpha-1 — Phase 4 (Kotlin/Wasm) feature-complete.** Phases 1 (Desktop), 2 (Android), and 4
(Web/Wasm) have all shipped. The same `.vforge` project exports a Compose Desktop app, an Android app,
and a Kotlin/Wasm browser app from shared `commonMain` UI. Installers for Windows, Linux, and macOS are
published as unsigned alphas. See the [Changelog](https://forgejo.thortower.net/WalrusKing-Software/ViewForge/src/branch/main/CHANGELOG.md)
for the full feature list. Early software — expect rough edges.

Key capabilities added since Phase 1:
- **Phase 2 (v0.3.0-alpha-1):** Android target export, screen-to-screen navigation, per-breakpoint responsive
  overrides with inspector editing, Android accessibility advisories, and images via `Res.drawable`.
- **Phase 4 (v0.4.0-alpha-1):** Kotlin/Wasm browser export via `CanvasBasedWindow`; web preview profiles in
  the frame selector; a two-tier CI gate (Forgejo build + GitHub Actions headless-Chrome browser test).

Phase 3 (iOS) is permanently skipped (no Apple hardware). Phase 5 (framework package SDK) is future.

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