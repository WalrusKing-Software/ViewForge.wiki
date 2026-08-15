# Contributing

This page is the workflow for contributing to ViewForge, for both human and AI-assisted contributors. It covers the branching model, commit and PR conventions, release process, and the working standards that keep changes reviewable.

## Before you start

Read the documentation relevant to the area you are changing before implementing anything.

| Working on | Read first |
| --- | --- |
| Anything structural | [Architecture](Architecture) |
| IR, `.vforge` format, props, modifiers | [Data Model](Data-Model) |
| A specific feature | [Features](Features) (has acceptance criteria) |
| Codegen, canvas, hit-testing, performance | [Technical Notes](Technical-Notes) |
| File I/O, packages, parsing untrusted input | [Security](Security) |
| "Why is it done this way?" | [Architecture Decisions](Architecture-Decisions) |

## Non-negotiable rules

These are hard constraints. If a change appears to require violating one, the design is wrong; raise it rather than working around it.

1. `core/` must not depend on Compose. Framework specifics live in `packages/compose`. There is an architecture test enforcing this; if it fails, fix the design, not the test.
2. Modifiers are an ordered list. Never model them as a map or reorder them anywhere in the pipeline. Order is semantic in Compose.
3. All document mutations go through commands in `core/command`. No direct mutation. Undo/redo depends on this, and so does future collaboration.
4. Codegen uses KotlinPoet's structural API. Never build Kotlin source with string concatenation or interpolation. This is a security requirement (GC-1/GC-2 in Security), not a style preference.
5. Every new component or modifier needs a golden-file test. IR fixture in, expected `.kt` out.
6. All file writes go through the guarded writer in `core/project`. No scattered `File.writeText`. Path validation lives in one place.
7. No network calls. v1 is entirely offline (ADR-011). Adding one is a security-relevant change requiring a documented decision.
8. Never evaluate user-supplied expressions. `RawExpression` is stored, displayed, and emitted as text, never executed.
9. Pin dependency versions in `gradle/libs.versions.toml`. No dynamic versions, ever.

## Git workflow

Model: Git Flow. `main` holds only stable, released code; `develop` is the integration branch; `release/x.y.z` branches stabilize and mark releases.

The intent is that `main` is never in an experimental or in-progress state. Anyone cloning `main` gets code that was actually released, and any commit on `main` corresponds to a shipped version.

```text
main        --o----------------o----------------o-->   released code only, tagged
                \             /                /
release/*        \      [0.3.0]          [0.4.0]      stabilization, version bump
                  \        |                |
develop    --o--o--o--o--o--o--o--o--o--o--o--o-->   integration; always buildable
              \   /   \   /      \    /
feature/*      o-o     o-o        o--o               short-lived
```

### Branch roles

| Branch | Lifetime | Purpose | Merges from | Merges to |
| --- | --- | --- | --- | --- |
| main | Permanent | Released, stable code only. Every commit is a tagged release. | release/*, hotfix/* | — |
| develop | Permanent | Integration branch. All completed work lands here first. | feature/*, fix/*, chore/*, docs/*, refactor/*, test/*, back-merges from release/* and hotfix/* | release/* |
| release/x.y.z | Days | Stabilize a version: version bump, changelog, release-blocking fixes only. | develop (at cut), bugfixes committed directly | main and develop |
| hotfix/x.y.z | Hours to days | Urgent fix to a released version. | main | main and develop |
| feature/* etc. | Hours to days | One unit of work. | develop | develop |
| spike/* | Throwaway | Exploration. Never merged. Deleted after learning. | — | — |

### Branch naming

```text
<type>/<short-kebab-description>
```

| Type | Use | Branches from | Merges to |
| --- | --- | --- | --- |
| feature/ | New capability | develop | develop |
| bugfix/ | Bug fix in unreleased work | develop | develop |
| hotfix/ | Fix to released code | main | main + develop |
| refactor/ | Behavior-preserving restructure | develop | develop |
| docs/ | Documentation only | develop | develop |
| test/ | Tests only | develop | develop |
| chore/ | Build, deps, tooling | develop | develop |
| release/ | Version stabilization | develop | main + develop |
| spike/ | Exploration | develop | nothing |

Examples:

```text
feature/modifier-reorder-ui
bugfix/canvas-hit-test-zoom
release/0.3.0
hotfix/0.3.1
spike/jewel-evaluation
```

Distinguish `bugfix/` from `hotfix/` strictly. `bugfix/` fixes something not yet released and goes through `develop` normally. `hotfix/` branches from `main` because the bug is in released code and cannot wait for the next release train.

Spikes matter here. When exploring whether an approach works, branch as a spike, learn, throw it away, then implement cleanly. Merging exploratory code is how prototypes quietly become permanent.

### Feature workflow

```bash
git checkout develop && git pull
git checkout -b feature/modifier-reorder-ui
# ... work, commit at logical checkpoints ...
git push -u origin feature/modifier-reorder-ui
# open PR: feature/modifier-reorder-ui -> develop
# CI green + diff reviewed -> squash merge
git branch -d feature/modifier-reorder-ui
```

Keep feature branches short-lived. Merge within a few days. Long-running branches diverge from `develop` and produce painful merges, doubly true when an AI agent is generating large diffs.

Rebase onto `develop` (do not merge `develop` into the feature branch) to keep history linear before opening the PR.

### Release workflow

Cut a release branch when `develop` contains everything intended for the version, usually at a milestone boundary (M1 through M10 in the project plan).

```bash
git checkout develop && git pull
git checkout -b release/0.3.0
```

On the release branch:

- Bump the version in `gradle/libs.versions.toml` / `build.gradle.kts`.
- Update `CHANGELOG.md`.
- Run the full verification pass: cross-OS builds, codegen compilation, screenshot diffs.
- Fix only release-blocking bugs. Commit them directly to the release branch.

No new features on a release branch. If it is not a fix for something broken in this release, it goes to `develop` and waits for the next one. This rule is the entire point of having the branch.

Finishing the release:

```bash
# PR: release/0.3.0 -> main  (merge commit, NOT squash; preserve the release history)
git checkout main && git pull
git tag -a v0.3.0 -m "M3: selection and inspection"
git push origin v0.3.0
# CRITICAL: back-merge so fixes are not lost
# PR: release/0.3.0 -> develop
```

The back-merge to `develop` is the step most often forgotten, and forgetting it silently reintroduces bugs you already fixed. Treat it as part of the release, not a follow-up.

Delete the release branch after both merges land. The tag on `main` is the permanent marker; the branch was scaffolding.

### Hotfix workflow

```bash
git checkout main && git pull
git checkout -b hotfix/0.3.1
# fix, bump patch version, update CHANGELOG
# PR -> main, tag v0.3.1
# PR -> develop  (or into an open release/* branch if one exists)
```

If a `release/*` branch is open when a hotfix lands, merge the hotfix into that branch too, or the in-flight release will ship with the bug reintroduced.

### Merge strategies

| Merge | Strategy | Why |
| --- | --- | --- |
| feature/* to develop | Squash | One logical change, one commit. Keeps develop readable. |
| release/* to main | Merge commit (`--no-ff`) | Preserves the release as a distinct, identifiable event in history. |
| release/* to develop | Merge commit | Carries release fixes back with attribution intact. |
| hotfix/* to main / develop | Merge commit | Same reasoning as releases. |

Never squash a release or hotfix merge. You lose the individual fix commits, which are exactly what you want visible when investigating a regression later.

### Branch protection

`main`:

- PRs only; no direct commits
- Only from `release/*` or `hotfix/*`
- Required CI: full matrix build, all tests, codegen compilation
- No force-push, no deletion
- Linear history not required (merge commits are intentional here)

`develop`:

- PRs only; no direct commits
- Required CI: build, unit tests, lint, codegen golden tests
- Branch must be up to date before merge
- No force-push, no deletion

## Commit conventions

[Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <subject>

[body: why, not what]

[footer: Refs #12]
```

Scopes mirror modules: `core`, `model`, `canvas`, `inspector`, `codegen`, `compose-pkg`, `app`, `ci`, `docs`.

```text
feat(canvas): add drag-to-reparent with drop validation
fix(codegen): preserve modifier order when weight is present
refactor(model): extract PropValue into sealed hierarchy
chore(deps): bump kotlinpoet to 2.1.0
```

Breaking changes, including `.vforge` schema changes, get a `!`:

```text
feat(model)!: split children into children + slots

BREAKING CHANGE: schemaVersion bumped to 2; migration in core/project/migrations/M1to2.kt
```

### Commit hygiene with AI agents

- Commit at logical checkpoints, not at session ends. A commit should be revertible in isolation.
- Never commit a diff you have not read. The commit is your assertion that you understand it.
- If a session produces a sprawling change, split it into multiple commits before opening the PR.

## Pull requests

Every merge into `develop` or `main` goes through a PR, even solo. It provides a diff view, a CI gate, and a written record of intent.

Template:

```text
## What
[One paragraph]

## Why
[Link to the feature/issue; what problem this solves]

## How
[Notable implementation decisions; anything non-obvious]

## Target
- [ ] Base branch is correct (develop for features/fixes; main only for release/hotfix)

## Verification
- [ ] Unit tests added/updated
- [ ] Golden-file tests updated (if codegen touched)
- [ ] Generated output compiles (if codegen touched)
- [ ] Manually exercised in the editor
- [ ] Schema change? -> migration + fixture added, version bumped

## Risks
[What might this break?]
```

## Versioning and releases

Semantic versioning, with pre-1.0 caveats:

- `0.x.y` until Phase 1 exit criteria are met. Anything may break.
- `0.MINOR.0` per completed milestone (M1 through M10).
- `1.0.0` when Phase 1 is complete, dogfooded, and packaged.

`.vforge` schema versions are independent of app versions and are tracked in the Data Model. Do not couple them; the file format will stabilize long before the app does.

Tags live on `main` only. A tag on `develop` or a feature branch means the model has been violated somewhere.

### Release checklist

1. `develop` green; milestone scope complete.
2. Cut `release/x.y.z`.
3. Bump version; update `CHANGELOG.md` (Keep a Changelog format).
4. Full verification: cross-OS build, codegen compilation, screenshot diffs, security checklist (Security, pre-release checklist).
5. Merge to `main` (merge commit), tag `vx.y.z`, push tag.
6. CI builds and signs cross-OS artifacts from the tag.
7. Back-merge `release/x.y.z` to `develop`.
8. Publish the release with notes and installers.
9. Delete the release branch.

## Working standards

### Before writing code

- Propose a plan first for anything beyond a small fix, and wait for approval. Correcting a plan is far cheaper than correcting a large diff.
- Check whether it is already decided. The Architecture Decisions log records rejected alternatives with reasons; re-proposing them wastes a session.
- State assumptions explicitly. If the docs do not cover something, say so and ask rather than inventing a convention silently.

### While writing code

- Small, reviewable diffs. A change that cannot be reviewed carefully will not be, and unreviewed agent code is the main quality risk in this project.
- One concern per branch and session where practical. Do not mix a refactor into a feature.
- Write the test with the code, not after.
- Update docs in the same change when behavior diverges from what is documented. Stale docs actively mislead future sessions.

### Correctness expectations

- Prefer failing loudly over degrading silently. A visible error placeholder beats a wrong render.
- Never lose user work. Autosave, atomic writes, recoverable failures. The editor crashing is bad; the editor destroying a project file is unacceptable.
- Do not claim something works without verifying it. If a change cannot be tested in this environment, say so plainly rather than asserting success.

## Anti-patterns to avoid

Things that look reasonable and are actively wrong here.

| Anti-pattern | Why it is wrong |
| --- | --- |
| Storing modifiers as `Map<String, Any>` | Destroys order, which is semantic. |
| Writing per-component inspector UI | The inspector is data-driven from `PropDefinition`. Adding a component must not require UI code. |
| Deep-copying the whole document per edit | Kills recomposition skipping and allocation performance. Rebuild only the root-to-node path. |
| Using the semantics tree for selection | Does not map 1:1 to IR nodes; framework-specific (ADR-009). |
| Adding components to hit a count | Phase 1 exit criteria demand depth, not breadth. |
| String props "for now" | Every consumer then re-parses inconsistently (ADR-006). |
| Coordinate math inline at call sites | Breaks under zoom/pan. One canonical transform, one place. |
| Testing codegen only by string equality | Passes while emitting code that does not compile. CI must actually compile fixtures. |
| Treating a `ClassLoader` as a security boundary | It is not one on the JVM. See Security. |
| Generalizing the SPI for hypothetical frameworks | One implementation until Phase 5 (ADR-007). |

## Build and test

```bash
./gradlew :app:run                    # run the editor
./gradlew allTests                    # all tests
./gradlew :packages:compose:test      # codegen golden tests
./gradlew spotlessApply               # format
./gradlew :app:packageDistributionForCurrentOS
```

Toolchain: JDK 21. Compose Desktop needs 11+, and 17+ is required for native packaging. The toolchain is pinned in `gradle/libs.versions.toml` and applied via the `viewforge.kotlin-library` convention plugin. See [Getting Started](Getting-Started).

## Working with AI agents

Conventions that keep agent-assisted work reviewable under this model:

- Always branch from `develop`, never from `main`. `main` is for releases and hotfixes only.
- Tell the agent the base branch explicitly at the start of a session.
- One branch per feature, one session per branch where practical. Mixing unrelated work produces diffs that are hard to review and hard to revert.
- Start each session by pointing at the relevant docs. `CLAUDE.md` carries standing context; name the specific feature and its acceptance criteria for the task at hand.
- Ask for a plan before implementation on anything non-trivial. Correcting a plan is far cheaper than correcting a thousand-line diff.
- Never merge a diff you have not read, however good the tests look. Tests written by the same agent that wrote the code are not independent verification.
- Commit before large refactors so there is a clean revert point.
- Update docs in the same PR as the code that invalidates them. Stale docs actively mislead the agent in future sessions.
- Never let an agent perform release-branch operations unattended. Merges to `main`, tagging, and back-merges are the steps where mistakes are most expensive and least visible.

## When uncertain

Ask. Specifically:

- If a requirement conflicts with an ADR, flag the conflict rather than quietly picking one.
- If a feature seems to need round-trip parsing, network access, or expression evaluation, stop; these are explicitly excluded.
- If implementing something would require Compose types in `core/`, the design is wrong; raise it.
- If a change would alter the `.vforge` schema, confirm first; it needs a version bump, a migration, and a fixture.

## Issue labels

| Label | Meaning |
| --- | --- |
| phase-1 ... phase-5 | Roadmap phase |
| p0 ... p3 | Priority (matches Features) |
| area:core, area:canvas, area:codegen, area:inspector, area:packaging | Module |
| breaking-schema | Requires a `.vforge` migration |
| security | See Security |
| release-blocker | Must be fixed before the current release/* ships |
| blocked | With a note on what it is blocked on (for example, macOS hardware) |
| spike | Exploratory; expect throwaway code |

## Related pages

- [Getting Started](Getting-Started) for local setup and the JDK 21 toolchain
- [Scope and Roadmap](Scope-and-Roadmap) for the milestones that gate releases
- [Architecture Decisions](Architecture-Decisions) for ADR-012 (Git Flow) and the rejected trunk-based model
- [Security](Security) for the pre-release checklist referenced in the release workflow
- [Data Model](Data-Model) for `.vforge` schema versioning, independent of app versions