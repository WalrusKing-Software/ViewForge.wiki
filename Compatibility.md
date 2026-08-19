# Compatibility

ViewForge carries **two independent version numbers**:

- The **application version** (e.g. `v0.2.0-alpha-1`) — the released build of the editor, following
  [Semantic Versioning](https://semver.org/).
- The **`.vforge` schema version** (`schemaVersion`, an integer) — the on-disk format of a project
  file, versioned and migrated independently of the app. Every `.vforge` file records its own
  `schemaVersion`.

They move on separate clocks: an app release only bumps the schema when a feature changes the file
format. The schema is the durable contract — see [Data Model](Data-Model) for the full definition.

---

## App version ↔ schema version

| App version | Released | Reads `.vforge` up to | Writes | Notes |
|---|---|---|---|---|
| `v0.1.0-alpha-1` | 2026-08-17 | **v2** | **v2** | First public alpha (Phase 1, Compose Desktop). |
| `v0.2.0-alpha-1` | *upcoming* | **v6** | **v6** | Read-only data binding + interactive state & events. |

"Reads up to" is the highest `schemaVersion` a build understands. A build opens **any file at or
below** that version (older files are migrated forward on load) and **refuses** a file above it.

---

## `.vforge` schema history

A **stamp** migration only re-labels the version (the older document is already structurally valid at
the new version); a **transform** migration rewrites the document's shape.

| Schema | Introduced in app | Change | Migration |
|---|---|---|---|
| **v1** | ≤ `v0.1.0-alpha-1` | Initial `.vforge` format. | — |
| **v2** | `v0.1.0-alpha-1` | `PropValue.ParamRef` — component parameters (a new member of the *closed* `PropValue` union). | `M1to2` (stamp) |
| **v3** | `v0.2.0-alpha-1` | `Screen.state` read-only data binding + the `vforge.repeat` node. | `M2to3` (stamp) |
| **v4** | `v0.2.0-alpha-1` | Nested lists — a record field carries a full state type; a sample cell becomes structured. **Changes the serialized shape.** | `M3to4` (**transform**) |
| **v5** | `v0.2.0-alpha-1` | Component-local state — a component gains its own `state`. | `M4to5` (stamp) |
| **v6** | `v0.2.0-alpha-1` | Interactive state & events — state becomes **writable**; nodes gain event `handlers` holding an ordered, closed list of actions. No evaluator (values are never executed). | `M5to6` (stamp) |
| **v7** *(reserved)* | Phase 2 | Node responsive per-breakpoint overrides. | `M6to7` |

---

## Compatibility policy

**Opening an older file (backward compatibility).** A newer app opens any older `.vforge` file and
migrates it forward on load, chaining migrations without skipping. The original file is backed up
before a migrated version is written back.

**Opening a newer file (forward compatibility).** An older app **cannot** open a file whose
`schemaVersion` exceeds what it supports. It **fails loudly** with a clear message and performs **no
partial load** — it never drops unknown data or renders a half-understood document. To open such a
file, upgrade the app.

**Why additive-looking changes still bump the version.** Several bumps (v3, v5, v6) only *add* fields,
but the `.vforge` parser tolerates unknown keys — an older build would *silently drop* the new data
and misrender. Bumping the version lets older builds refuse the file cleanly instead. Only v4 is a
shape-changing transform.

**Practical guidance.**

- Commit `.vforge` files to Git — they are pretty-printed with stable key order for clean diffs.
- If teammates share project files, keep everyone on the **same app version** (or newer).
- After a migrating open, saving upgrades the file to the current schema — do this deliberately if
  others on an older app still need to open it.

---

See also: [Data Model](Data-Model) · [Security](Security) · [Scope and Roadmap](Scope-and-Roadmap)
