# Data Model

This page defines the intermediate representation, or IR, and the `.vforge` project file format.

Everything else in the system is downstream of this model. Changes here are expensive, so this page should be treated as the contract.

Current schema version: 2. (Version 2 added component parameters via `PropValue.ParamRef`; see
the PropValue section and Versioning below. ADR-028.)

## Design requirements

| Requirement | Reason |
| --- | --- |
| Framework-agnostic core shape | Phase 5 requires the same tree to describe non-Compose UIs. |
| Ordered modifiers | Compose `Modifier` chains are non-commutative; order is semantic. |
| Typed prop values, not strings | The inspector, validation, and codegen all need types. Strings would force re-parsing everywhere. |
| Stable node IDs | Selection, undo, diffing, and future collaboration all key on identity. |
| Versioned and migratable | Files outlive schema versions. |
| Diff-friendly | Users will commit `.vforge` files to Git. Stable key ordering and no volatile fields are required. |
| Forward-tolerant | Unknown fields should be preserved where possible rather than silently dropped. |

## The project file

A `.vforge` file is JSON, serialized with `kotlinx.serialization`. It is pretty-printed with stable key order so diffs remain clean.

```json
{
  "schemaVersion": 1,
  "id": "01J8X...",
  "name": "My App",
  "createdAt": "2026-08-09T12:00:00Z",
  "framework": {
    "packageId": "compose-multiplatform",
    "packageVersion": "1.0.0"
  },
  "targets": ["desktop"],
  "theme": {},
  "screens": [],
  "components": [],
  "assets": []
}
```

Important rules:

- `schemaVersion` is required and controls migration behavior.
- `id` is a ULID and remains stable for the life of the project.
- `framework.packageVersion` records what produced the file. On load, version mismatches produce a warning, not a hard failure.
- `targets` is a list from day one, even though Phase 1 only enables `desktop`. Adding it later would require a migration.
- Absolute paths are not allowed anywhere in the file. Asset references are project-relative so the file remains portable and does not leak the author's directory structure into version control.

## Screen

A screen is a top-level, exportable UI entry point.

```json
{
  "id": "scr_01J8X...",
  "name": "HomeScreen",
  "root": {},
  "previewProfile": "desktop_1280x800"
}
```

The screen `name` becomes the generated composable function name. It must be a valid Kotlin identifier after normalization. This should be validated at edit time, not only at codegen time.

## Reusable component

A reusable component is a user-defined composable that can be reused across screens.

```json
{
  "id": "cmp_01J8X...",
  "name": "PrimaryButton",
  "parameters": [
    {
      "name": "label",
      "type": "String",
      "default": {
        "kind": "literal",
        "value": "Click"
      }
    },
    {
      "name": "onClick",
      "type": "Function0<Unit>",
      "default": null
    }
  ],
  "root": {}
}
```

Instances reference reusable components through a node whose `type` is `"vforge.userComponent"`. Its props carry the referenced component ID under the `componentId` key, plus argument values keyed by parameter name. An instance is a **reference resolved at render and codegen time, never inlined** — which is what makes every instance update when the definition is edited (ADR-024).

Parameters (schema 2) connect the two sides: a node inside the component's `root` references a parameter with `PropValue.ParamRef(param)`, and an instance supplies the argument value as an ordinary `PropValue` in its own props under the parameter name. Codegen emits each component as a `@Composable fun` with typed parameters and each instance as a call passing the arguments; render resolves each `ParamRef` against the instance's args, falling back to the parameter default (ADR-028).

Cycle detection is required. A user component must not, directly or transitively, contain itself. This must be validated on every mutation, not only on save, because a cycle will hang the renderer.

## Node

`Node` is the central IR type.

```kotlin
@Serializable
data class Node(
    val id: NodeId,
    val type: String,
    val name: String? = null,
    val props: Map<String, PropValue> = emptyMap(),
    val modifiers: List<ModifierEntry> = emptyList(),
    val children: List<Node> = emptyList(),
    val slots: Map<String, List<Node>> = emptyMap(),
    val locked: Boolean = false,
    val hidden: Boolean = false
)
```

### Field notes

#### `id`

Node IDs are ULIDs rather than UUIDs. They are sortable, compact, and time-ordered, which makes diffs and debug logs more readable.

Node IDs are never reused and never reassigned. Copy and paste operations generate fresh IDs.

#### `type`

`type` is a fully qualified string namespaced by package.

Example:

```text
compose.foundation.layout.Column
```

Component types are strings, not enums, because the package registry supplies them at runtime and `core` must not know the full set.

#### `children` versus `slots`

`children` is the default content region.

`slots` handles components with multiple named regions. For example, a `Scaffold` may have:

- `topBar`
- `bottomBar`
- `floatingActionButton`
- `content`

Keeping `children` and `slots` separate avoids encoding slot identity into child ordering, which would be fragile.

#### `locked`

`locked` is editor-only metadata. It prevents selection and mutation.

#### `hidden`

`hidden` is editor-only metadata. A hidden node is excluded from both render and codegen.

A state where something is visible in the editor but not present in the output would be a fidelity lie, so `hidden` removes the node from both.

## PropValue

Props are never bare strings. They use a sealed hierarchy serialized with a `kind` discriminator.

```kotlin
@Serializable
sealed interface PropValue {
    @Serializable
    @SerialName("literal")
    data class Literal(val value: JsonPrimitive) : PropValue

    @Serializable
    @SerialName("theme")
    data class ThemeRef(val token: String) : PropValue

    @Serializable
    @SerialName("resource")
    data class ResourceRef(val assetId: String) : PropValue

    @Serializable
    @SerialName("expression")
    data class RawExpression(val code: String) : PropValue

    @Serializable
    @SerialName("binding")
    data class StateBinding(val path: String) : PropValue

    @Serializable
    @SerialName("param")
    data class ParamRef(val param: String) : PropValue
}
```

The value kinds are:

| Kind | Meaning |
| --- | --- |
| `literal` | A direct JSON primitive value. |
| `theme` | A reference to a theme token, such as `colors.primary`. |
| `resource` | A reference to an asset by asset ID. |
| `expression` | A raw Kotlin expression escape hatch. |
| `binding` | Reserved for state binding in Phase 2 or later. |
| `param` | A reference to a reusable component's parameter (schema 2). |

### ParamRef — component parameters (schema 2)

`ParamRef` is only meaningful inside a reusable component's `root`: it names one of the component's
`parameters`. At render and codegen time it resolves against the argument value the *instance*
supplies, falling back to the parameter's `default`; it is never evaluated. Adding a new member to
the *closed* `PropValue` hierarchy is forward-incompatible — a v1-only build cannot deserialize
`{"kind":"param"}` — so it took the schema to **version 2** (unlike an additive optional field). The
1→2 migration only stamps the version. (ADR-028.)

### RawExpression escape hatch

`RawExpression` passes a literal Kotlin expression straight through to codegen.

This is necessary because no allowlist will ever cover everything. It is also dangerous because it cannot be validated, may not compile, and may not render.

Rules:

- The canvas cannot evaluate it. It must render a visible placeholder, never a silent wrong result.
- The UI must mark any node using a raw expression as unverified.
- Codegen emits it verbatim. It is the user's responsibility.
- It should be documented as an advanced feature.
- ViewForge must never generate one automatically.

## PropDefinition

`PropDefinition` is supplied by the framework package. It drives the inspector UI and validation.

```kotlin
data class PropDefinition(
    val name: String,
    val type: PropType,
    val required: Boolean,
    val default: PropValue?,
    val enumValues: List<String>? = null,
    val range: ClosedFloatingPointRange<Float>? = null,
    val description: String? = null
)
```

`PropType` determines the editor control:

- `Color` uses a color picker.
- `Dp` uses a numeric stepper with a unit.
- `Enum` uses a dropdown.
- Other types use their appropriate typed controls.

The inspector is fully data-driven. Adding a component must never require writing inspector UI.

## ModifierEntry

```kotlin
@Serializable
data class ModifierEntry(
    val id: String,
    val type: String,
    val args: Map<String, PropValue> = emptyMap(),
    val enabled: Boolean = true
)
```

Order is data. The list index is semantic and must be preserved through every serialization, copy, and undo operation. The inspector must support drag-reordering.

`enabled: false` skips the modifier in both render and codegen. This allows experimentation without losing configuration.

### Phase 1 modifier allowlist

The Phase 1 modifier allowlist is deliberately constrained:

- `padding`
- `size`
- `width`
- `height`
- `fillMaxWidth`
- `fillMaxHeight`
- `fillMaxSize`
- `background`
- `border`
- `clip`
- `alpha`
- `weight`
- `align`
- `clickable`
- `offset`
- `aspectRatio`
- `shadow`
- `rotate`
- `scale`

Anything else goes through `RawExpression` until it is promoted to a first-class modifier definition.

## Theme

```json
{
  "colors": {
    "primary": {
      "light": "#6750A4",
      "dark": "#D0BCFF"
    },
    "onPrimary": {
      "light": "#FFFFFF",
      "dark": "#381E72"
    }
  },
  "typography": {
    "titleLarge": {
      "fontFamily": "default",
      "fontSize": 22,
      "fontWeight": 400,
      "lineHeight": 28
    }
  },
  "shapes": {
    "small": 4,
    "medium": 8,
    "large": 16
  },
  "spacing": {
    "xs": 4,
    "sm": 8,
    "md": 16,
    "lg": 24,
    "xl": 32
  }
}
```

Theme rules:

- Colors store light and dark pairs from the start. Retrofitting dark mode into a single-value schema would require a migration.
- `spacing` is not a Material concept, but it is universally useful. It generates as a simple object.
- Theme tokens are referenced by `PropValue.ThemeRef`.
- Token renames can propagate automatically when theme references are used instead of literal values.
- The UI should encourage theme token references over literal colors.

## Assets

```json
{
  "id": "ast_01J8X...",
  "type": "image",
  "path": "assets/logo.png",
  "originalName": "logo.png",
  "width": 512,
  "height": 512
}
```

Asset rules:

- Asset paths are always project-relative.
- Assets are copied into the project directory on import.
- Assets are never referenced in place.
- This keeps projects portable and avoids broken references when files move.

## Versioning and migration

Migrations are defined as transformations between schema versions.

```kotlin
interface Migration {
    val fromVersion: Int
    val toVersion: Int
    fun migrate(json: JsonObject): JsonObject
}
```

Migration rules:

- `schemaVersion` increments on any breaking change.
- Migrations are chained, for example 1 to 2 to 3. They are never skipped.
- Every migration has a test using a real fixture file committed to `samples/`.
- Migrations operate on `JsonObject`, not deserialized classes. This avoids keeping every historical version of every data class alive forever.
- Loading a newer schema than the application supports must fail with a clear message. It must never partially load.
- The original file must be backed up before writing a migrated version.

### Additive-change policy

Adding an optional field with a default does not require a version bump. `kotlinx.serialization` can handle missing fields via defaults.

Version bumps are reserved for:

- Renames.
- Removals.
- Semantic changes.

## Worked example

The following project defines one screen with a centered column containing a title and a button.

```json
{
  "schemaVersion": 1,
  "id": "01J8XABCDEF",
  "name": "Demo",
  "framework": {
    "packageId": "compose-multiplatform",
    "packageVersion": "1.0.0"
  },
  "targets": ["desktop"],
  "theme": {
    "colors": {
      "primary": {
        "light": "#6750A4",
        "dark": "#D0BCFF"
      }
    }
  },
  "screens": [
    {
      "id": "scr_01",
      "name": "HomeScreen",
      "previewProfile": "desktop_1280x800",
      "root": {
        "id": "n_01",
        "type": "compose.foundation.layout.Column",
        "props": {
          "horizontalAlignment": {
            "kind": "literal",
            "value": "CenterHorizontally"
          },
          "verticalArrangement": {
            "kind": "literal",
            "value": "Center"
          }
        },
        "modifiers": [
          {
            "id": "m_01",
            "type": "compose.fillMaxSize",
            "args": {}
          },
          {
            "id": "m_02",
            "type": "compose.padding",
            "args": {
              "all": {
                "kind": "literal",
                "value": 24
              }
            }
          }
        ],
        "children": [
          {
            "id": "n_02",
            "type": "compose.material3.Text",
            "props": {
              "text": {
                "kind": "literal",
                "value": "Welcome"
              },
              "style": {
                "kind": "theme",
                "token": "typography.titleLarge"
              },
              "color": {
                "kind": "theme",
                "token": "colors.primary"
              }
            }
          },
          {
            "id": "n_03",
            "type": "compose.material3.Button",
            "props": {
              "onClick": {
                "kind": "expression",
                "code": "{ /* TODO */ }"
              }
            },
            "modifiers": [
              {
                "id": "m_03",
                "type": "compose.padding",
                "args": {
                  "top": {
                    "kind": "literal",
                    "value": 16
                  }
                }
              }
            ],
            "slots": {
              "content": [
                {
                  "id": "n_04",
                  "type": "compose.material3.Text",
                  "props": {
                    "text": {
                      "kind": "literal",
                      "value": "Get started"
                    }
                  }
                }
              ]
            }
          }
        ]
      }
    }
  ],
  "components": [],
  "assets": []
}
```

Expected generated output:

```kotlin
// Generated by ViewForge — do not edit.
// Source: Demo.vforge, schema 1

@Composable
fun HomeScreen(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier.fillMaxSize().padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {
        Text(
            text = "Welcome",
            style = MaterialTheme.typography.titleLarge,
            color = MaterialTheme.colorScheme.primary,
        )

        Button(
            onClick = { /* TODO */ },
            modifier = Modifier.padding(top = 16.dp),
        ) {
            Text(text = "Get started")
        }
    }
}
```

This example is intended to be the first golden-file test. Both the IR fixture and the expected generated output should be committed to `samples/`, and the transformation should be asserted exactly.

## Open modeling questions

The following modeling questions are recorded in the data model document:

### Root modifier parameter

Generated composables take `modifier: Modifier = Modifier` by convention.

The open question is whether the root node's own modifiers should merge with the caller's modifier, and in which order.

Current recommendation: caller modifier first, then the node's modifiers, matching Compose convention.

### Lists and repeaters

Phase 1 supports static children only.

A `LazyColumn` bound to a data source needs a repeater concept. This requires real design work and is deferred.

### Responsive variants

Per-breakpoint prop overrides will be needed for Phase 2, particularly for Android.

The open question is whether they live on the node or as a separate override layer. This should be decided before Phase 2, because retrofitting it would affect every node.

### Interaction and navigation

Interaction and navigation editing are out of scope for v1.

`StateBinding` is reserved so that this capability can arrive later without a schema break.

## Related decisions

The following decisions directly shape this data model:

- Modifiers are stored as an ordered list, not a map.
- `PropValue` is a typed union, not a collection of bare strings.
- The `.vforge` file is the source of truth.
- Generated `.kt` files are output artifacts.
- Schema changes require migrations, fixtures, and version bumps.

Full records are on the [Architecture Decisions](Architecture-Decisions) page.