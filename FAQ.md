# FAQ

Frequently asked questions about ViewForge, its design choices, and its limitations.

## General

### What is ViewForge?
ViewForge is a local-first, desktop WYSIWYG UI editor for Compose Multiplatform. It allows you to build a UI tree on a live canvas rendered by the real Compose runtime, and then export clean, idiomatic Kotlin source code that you can commit to your repository and hand-edit.

### Why is it a desktop application instead of a web app?
Because Compose is the first and primary supported framework, a native Compose Desktop editor renders the target framework natively at zero integration cost. A browser-based editor would require Compose-in-Wasm bridging (which is real work on a less mature foundation) and a companion process for filesystem access. The desktop shell also aligns with the local-first, privacy-focused design of the project. (See ADR-001)

### Is there a cloud version or sync feature?
No. ViewForge v1 makes no network requests. There are no accounts, no sync, no telemetry, and no cloud backup. Your projects live entirely on your machine in `.vforge` files. (See ADR-011)

## Usage and Features

### Can I open my existing Compose project in ViewForge?
No, not in v1. Parsing arbitrary, hand-written Kotlin/Compose source back into the editor's intermediate representation (IR) is a compiler-grade problem. Real codebases contain control flow, custom composables, and computed values that have no IR representation. 

ViewForge is currently a one-way tool: the `.vforge` project file is the source of truth, and `.kt` files are output artifacts. If round-trip editing is demanded later, the planned approach is to support a narrow, marked region (e.g., `// region ViewForge`) that is regenerated wholesale, rather than attempting general parsing. (See ADR-003)

### Why can't I find a specific Compose component or modifier in the palette?
The Phase 1 component and modifier sets are deliberately small. Compose's `Modifier` API is vast and order-sensitive, and supporting "all modifiers" is neither achievable nor testable in a reasonable timeframe. 

ViewForge uses a curated allowlist for Phase 1. If you need a modifier or component that is not in the allowlist, you can use the `RawExpression` escape hatch in the inspector to pass a literal Kotlin expression straight through to codegen. These nodes are flagged as "unverified" in the UI because the canvas cannot evaluate them. (See Features and Technical Notes §1)

### Does ViewForge compile and run my code to show the preview?
No. The canvas interprets the IR at runtime and calls real Compose composables. Compiling generated Kotlin on every keystroke would be far too slow for a WYSIWYG editing loop (seconds to minutes per build). 

The accepted cost of this interpreted model is that the canvas and the generated output can theoretically drift. This is mitigated by co-locating the renderer and the codegen emitter for every component, and by making screenshot-diff testing between the canvas and compiled output a strict Phase 1 exit criterion. (See ADR-002 and Architecture §4)

### What does the "unverified" badge on a node mean?
It means the node uses a `RawExpression` for one of its props or modifiers. This is an escape hatch that passes a literal Kotlin expression straight through to codegen without validation. The canvas cannot evaluate it, so it renders a placeholder. The generated code will contain your expression verbatim; it is your responsibility to ensure it compiles and behaves correctly.

## Technical

### Why does ViewForge use a `.vforge` file instead of just editing `.kt` files?
The `.vforge` file (a structured JSON document) is the editor's source of truth. It stores the UI tree, theme, and metadata in a way that is framework-agnostic, versioned, migratable, and easily diffable in Git. Treating the generated Kotlin as the source of truth would require parsing it back into the editor, which is explicitly excluded from v1 scope.

### Why does the generated code sometimes look slightly different from the canvas?
While the canvas and codegen share the same underlying value parsers to prevent divergence, there are known acceptable divergences:
- Font rendering differs slightly across operating systems.
- `RawExpression` props cannot be evaluated on the canvas.
- Platform-specific behavior (like Android system insets) can only be approximated in a desktop preview.
Any other divergence is treated as a P0 bug. (See Technical Notes §2)

### Why are modifiers stored as an ordered list instead of a property map?
Compose's `Modifier` chain is non-commutative. `Modifier.padding(8.dp).background(Red)` renders differently than `Modifier.background(Red).padding(8.dp)`. Modeling modifiers as a map would destroy this ordering, making entire categories of layout unreachable and causing the canvas to misrepresent the output. (See ADR-005 and Data Model §7)

## Roadmap

### Will ViewForge support Android, iOS, and Web?
Yes, in phases. 
- **Phase 1 (Feature-complete — v0.1.0-alpha-1):** Compose Desktop (JVM).
- **Phase 2 (Next):** Android target (source-set-aware output, device preview frames).
- **Phase 3:** iOS target (currently blocked on macOS hardware for verification).
- **Phase 4:** Web target (Kotlin/Wasm, explicitly experimental).
Each phase must be end-to-end complete and dogfooded before the next begins. (See Scope and Roadmap)

### Will ViewForge support other frameworks like React, Flutter, or SwiftUI?
The long-term goal (Phase 5) is to extract the framework-specific parts of the editor behind a stable Service Provider Interface (SPI) so that non-Compose packages become possible. However, this generalization is deliberately deferred until Compose support is genuinely good. Abstractions will be revised against a real second implementation, not guessed in advance. (See ADR-007)