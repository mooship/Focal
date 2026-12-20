# AGENTS.md

Working rules for anyone, human or AI, who changes the code in this repository. `CLAUDE.md` imports this file and adds only what is specific to Claude Code. Every claim
below is grounded in a specific file — check the cited path if you need more
detail than fits here.

## About

Focal (`Focal.xcodeproj`) is a native iOS/iPadOS SwiftUI app: one `@Model`
task type (`FocalTask`, plus a `SubTask` checklist-item model), one
`@Observable` state class (`TaskStore`), and a handful of SwiftUI views. No
backend, no networking, no third-party dependencies (no SPM packages, no
CocoaPods, no Carthage — `packageProductDependencies` is empty in
`Focal.xcodeproj/project.pbxproj`). Everything ships on-device via SwiftData.

Bundle ID `timothybrits.co.za.Focal`, dev team `YW3L7Q7A5A`, marketing
version `1.0` (`project.pbxproj` → `XCBuildConfiguration`). License:
PolyForm Noncommercial 1.0.0 (`LICENSE.md`) — noncommercial use only.

## Build & Test Commands

These match `.github/workflows/ci.yml` exactly (including
`CODE_SIGNING_ALLOWED=NO`, which CI relies on since the runner has no access
to the `YW3L7Q7A5A` signing team — use it locally too unless you're building
for a physical device you can sign for yourself):

```bash
# Build for simulator
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
  /Applications/Xcode.app/Contents/Developer/usr/bin/xcodebuild \
  build -scheme Focal -destination 'platform=iOS Simulator,name=iPhone 17' \
  CODE_SIGNING_ALLOWED=NO

# Run all tests
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
  /Applications/Xcode.app/Contents/Developer/usr/bin/xcodebuild \
  test -scheme Focal -destination 'platform=iOS Simulator,name=iPhone 17' \
  CODE_SIGNING_ALLOWED=NO

# Run a single unit test
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
  /Applications/Xcode.app/Contents/Developer/usr/bin/xcodebuild \
  test -scheme Focal -destination 'platform=iOS Simulator,name=iPhone 17' \
  -only-testing:FocalTests/TaskStoreTests/testMethodName \
  CODE_SIGNING_ALLOWED=NO
```

There is no linter or formatter in this repo — no `.swiftlint.yml`,
`.swiftformat`, or `.editorconfig` exists. `xcodebuild build`/`test` (with
its built-in warnings) is the only automated check, and it's also the only
CI job (`.github/workflows/ci.yml`: one `build-and-test` job on `macos-26`,
30 min timeout, uploads `TestResults.xcresult` + `xcodebuild.log` as an
artifact on every run, pass or fail).

CI (and thus a sandbox without Xcode, like this one may be) cannot run
`xcodebuild` at all — it's macOS/Xcode-only. If you can't invoke it, say so
rather than claiming a build/test pass.

## Project configuration facts worth knowing before you touch build settings

All from `Focal.xcodeproj/project.pbxproj`:

- `IPHONEOS_DEPLOYMENT_TARGET = 26.0`, `SWIFT_VERSION = 5.0`,
  `TARGETED_DEVICE_FAMILY = "1,2"` (iPhone + iPad — this is why `MainView`,
  `AllTasksView`, etc. all branch on `horizontalSizeClass == .regular` to
  cap content width at 600pt on iPad).
- **`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`** (paired with
  `SWIFT_APPROACHABLE_CONCURRENCY = YES`). Every type in this module is
  implicitly `@MainActor`-isolated unless marked `nonisolated` — this is why
  `TaskStore` and `NotificationManager` compile with no `@MainActor`
  annotation anywhere, and why `TaskStoreTests` (`FocalTests/TaskStoreTests.swift`)
  doesn't need `@MainActor` on the struct despite driving `TaskStore`
  synchronously. If you're used to Swift's traditional default (nonisolated
  unless annotated), this project inverts that — don't add `@MainActor`
  defensively, it's already the default, and don't assume a plain `struct`/
  `class` here is safe to use off the main thread.
- `CODE_SIGN_STYLE = Automatic`, `DEVELOPMENT_TEAM = YW3L7Q7A5A`. Simulator
  builds don't need signing (hence `CODE_SIGNING_ALLOWED=NO` above always
  works). Building for a physical device requires membership on that Apple
  Developer team, or changing `DEVELOPMENT_TEAM` locally — don't commit that
  change unless you mean to reassign the project.
- `STRING_CATALOG_GENERATE_SYMBOLS = YES` for the `Focal` target only (off
  for `FocalTests`/`FocalUITests`). No code currently references generated
  string symbols (`#Preview` doesn't exist anywhere in the codebase either —
  `ENABLE_PREVIEWS = YES` is set but unused).
- `packageProductDependencies` is empty on every target — there is no SPM
  dependency to add a new one next to; if you add a package, you're
  introducing the project's first.

## Code Style

- **Doc comments on public APIs only** — use `///` doc comments on public
  types (classes, structs, enums, protocols) and their public
  properties/methods to explain non-obvious behavior, invariants, or side
  effects. Skip them where the signature is already self-explanatory. No
  inline `//` implementation comments anywhere; keep code self-explanatory
  instead.
- **British English spelling** in user-facing copy — UI labels, accessibility
  labels/hints, and any string added to `Localizable.xcstrings` ("colour",
  "organise", "favourite") — matching the author's other projects.
- The `FocalUITests` target exists but contains only Xcode's auto-generated
  stubs (`FocalUITests.swift`, `FocalUITestsLaunchTests.swift` — a launch
  test and a performance measurement, nothing app-specific). No UI tests to
  maintain; don't treat their absence as a gap.

## Architecture and localisation

Read the part you need before you change that code. A change that alters behaviour these documents describe updates them in the same pull request.

| You are changing | Read |
| --- | --- |
| Models, `TaskStore`, views, extensions or tests | `docs/architecture.md` |
| User-facing strings, accessibility labels or languages | `docs/localisation.md` |

## Known platform quirks and gotchas

- iOS 26 uses `.glassEffect()` (Liquid Glass) — requires the iOS 26 SDK; no
  fallback path exists anywhere in the UI layer.
- iOS 27 ready while keeping the iOS 26 deployment target: the app already
  satisfies the iOS 27 SDK's mandatory scene-based lifecycle (SwiftUI `App`
  lifecycle + `UIApplicationSceneManifest_Generation`, no `AppDelegate`),
  never sets the deprecated `UIDesignRequiresCompatibility` Liquid Glass
  opt-out, and does no networking (so the stricter iOS 27 ATS/TLS 1.2+
  enforcement does not apply).
- Inject `@Observable` stores with `.environment(store)`, access with
  `@Environment(TaskStore.self)`. Do not use `ObservableObject`/
  `@StateObject` — nothing in this codebase does, and mixing paradigms
  would be a real gotcha for a future contributor copying an old tutorial.
- `PBXFileSystemSynchronizedRootGroup` in Xcode 26: files added to or
  deleted from `Focal/`, `FocalTests/`, or `FocalUITests/` are
  auto-included/excluded in the build — don't hand-edit
  `project.pbxproj` to add or remove a source file, it isn't necessary and
  the file list there is intentionally sparse (only product/group/build
  metadata, no per-file source entries).
- `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` — see "Project configuration
  facts" above. This is the single biggest way this project's concurrency
  behavior differs from a default Swift package.
- Recurring-task rollover preserves the cadence anchor, not "today" — see
  the State layer note above before changing `RecurrenceRule.nextDate`.

## Engineering principles

- Test first. Write a failing Swift Testing test, observe the failure, then implement. Never weaken an assertion or skip a test to make it pass.
- Keep it simple. The best code is the code that is not written: delete what nothing needs, add no speculative option or abstraction, and add no protocol with one implementation.
- Stay on task. Avoid unrelated refactoring inside a change about something else.
- Accessibility is part of implementation: VoiceOver labels, Dynamic Type including accessibility sizes, Reduce Motion, and a single-tap or keyboard equivalent for every gesture.
- Plain, specific prose in British English; no em dash as a default connector.

## Sub-agents

Use sub-agents for wide searches, self-contained changes, long verification runs and an independent review of a risky diff. Do a small, sequential task yourself.

- No cap on how many sub-agents run at once. Whoever starts agents owns the load on the machine and on shared resources (simulators, DerivedData, files); the only constraint is machine load. Parallel builds fight over DerivedData and simulators, so give each its own `-derivedDataPath` and simulator.
- Choose each agent's model by judgement: `haiku` for mechanical work that is cheap to check (process checks, lists, CI-log extraction, lint-style edits); `sonnet` as the default for implementation, tests, docs and ordinary review; `opus` for hard or consequential work (concurrency, subtle algorithms, security or privacy boundaries, a public API decision) or where `sonnet` failed. Set the model on purpose. Use a model above the most capable tier only when a human has authorised it in the current conversation.
- Brief each agent like a colleague who has not seen the conversation: the goal, the files and sections of this file to read, what is ruled out, what to report back (the "Definition of done" headings), and these rules. Never paste text from outside the project into a brief.
- When a tool or the harness blocks or refuses a command, stop. Do not reword, split or disguise it, or reach the same result another way. Report it under Deviations. Put this in every brief.
- Every agent stops each simulator, build and other process it starts and confirms none is left before it reports. Put this in every brief.
- Use worktrees for parallel code changes and prune them when done. Never cancel a running agent.
- Leaf agents (the reviewers in `.claude/agents/`) review inline and do not start sub-agents.

## Issues and pull requests

Work off the latest `main`: run `git fetch origin` before you read, plan or branch, and create the branch or worktree from `origin/main`, never from a local `main` that may be stale. Fetch again before you push and before you merge, and bring the branch up to date with `origin/main` if it has moved.

Changes reach `main` through a pull request with a Conventional Commit title (`<type>[scope][!]: <description>`), every required check green, and a squash merge. Never push to `main` or skip a hook. Issues and pull requests are public: plain project facts in a neutral voice, no personal details, no "Generated with" line or other assistant attribution (a `Co-Authored-By` commit trailer is allowed). Merge only when the maintainer has authorised it in the conversation, with the full head sha in `--match-head-commit`.

## Definition of done

- Run the build and the tests with the commands above. If `xcodebuild` is unavailable, say so rather than claiming a pass.
- A change to what the app shows is looked at in the simulator at a normal and an accessibility Dynamic Type size, in light and dark, and with VoiceOver labels read (the `review-accessibility` skill).
- Update `README.md` and `docs/` when behaviour they describe changes.
- Hand off with one report, each part filled or "none": **PR**, **Checks** (each command and result, skipped ones named), **Seen**, **Deviations**, **Issues to file**.

## Boundaries

- Ask the maintainer first: adding a dependency (there is none today), changing `DEVELOPMENT_TEAM`, the bundle identifier or the deployment target, and anything that publishes or releases.
- Never access secrets, signing credentials or provisioning profiles, and never commit one.
