# Architecture

The data, state and UI layers, the extensions and the tests. `AGENTS.md` holds the rules; this file describes the code as it is.

## Data layer

- `Focal/FocalTask.swift` — `@Model` type: `id`, `title`, `note`,
  `createdAt`, `completedAt`, `dueDate`, `estimatedMinutes`, `recurrence`,
  and a cascade-delete `subtasks` relationship (inverse of `SubTask.task`).
  `sortedSubtasks` returns them in creation order. Also defines `TaskLimit`
  (`titleMax: 80`, `noteMax: 300` — enforced by `LimitedTextField`, not by
  SwiftData itself) and `RecurrenceRule` (`daily`/`weekdays`/`weekly`/
  `monthly`, with `nextDate(from:)` and `nextDate(from:notBefore:)`).
- `Focal/SubTask.swift` — `@Model` type for a task's checklist items
  (`title`, `isCompleted`, `createdAt`, inverse `task` relationship).
- Due dates are always day-granularity: every picker that sets one starts
  from `Calendar.current.startOfDay(for: Date())`
  (`QuickAddSheet.swift`, `EditTaskSheet.swift`) — don't assume a `dueDate`
  carries a meaningful time component.

## State layer

- `Focal/TaskStore.swift` — `@Observable` class, the sole owner of all
  `FocalTask`/`SubTask` mutations. Owns the session queue: a randomised,
  non-repeating cycle of incomplete task IDs (`sessionQueue`), reseeded by
  `advance(with:)` whenever it runs dry — due-today/overdue tasks are
  shuffled and placed first, everything else shuffled after. `advance(with:)`
  accepts a pre-fetched list to skip a redundant SwiftData fetch.
  - Mutating API: `done()` / `done(taskID:)`, `notNow()`,
    `addTask(title:note:dueDate:estimatedMinutes:recurrence:subtaskTitles:)`
    (`@discardableResult`, returns the created `FocalTask`), `deleteTask(_:)`,
    `prioritizeTask(_:)` ("Focus now"), `restoreTask(_:)`,
    `addSubtask(to:title:)`, `deleteSubtask(_:)`,
    `updateSubtask(_:title:isCompleted:)`, `toggleSubtask(_:in:)`, and
    `completeIfAllSubtasksDone(_:)` (auto-completes a task once every
    subtask is checked off).
  - `deleteTask(_:)` and `done`/`done(taskID:)` both record a `pendingUndo`
    (`TaskStore.PendingUndoAction`, `.delete`/`.complete`) that a single
    `undo()` reverses within the undo window (6s, 12s while VoiceOver or
    Switch Control is running — `UIAccessibility.isVoiceOverRunning` /
    `.isSwitchControlRunning`). Undoing a completed recurring task deletes
    the next occurrence `done(taskID:)` spawned for it, so undo never leaves
    a duplicate behind — this also clears a stale `currentTaskID` if that
    spawned occurrence was the task on screen, so the queue re-advances
    instead of pointing at a deleted object.
  - Completing a recurring task (`done`/`done(taskID:)`) spawns its next
    occurrence via `RecurrenceRule.nextDate(from:notBefore:)` **before**
    marking the original complete — the rollover preserves the rule's
    cadence anchor rather than resetting to "today": an overdue **daily**
    task rolls to today, but an overdue **weekly**/**monthly** task steps
    forward by its period from the original due date until landing on a
    non-past date, so it keeps the same weekday/day-of-month
    (`FocalTests/TaskStoreTests.swift`:
    `doneOnOverdueWeeklyRecurringTaskKeepsCadenceAnchor`).
  - Read-only state the UI depends on: `currentTask`/`currentTaskID`,
    `pendingUndo` (backs the undo banner), `notNowStreak` (consecutive
    `notNow()` calls, reset by `done(taskID:)`, `deleteTask(_:)`,
    `prioritizeTask(_:)`, or any queue reseed), `queueCleared` (increments
    each time the queue empties — drives `MainView`'s empty-state bounce
    animation), and
    `hasCompletedCycle` (`notNowStreak >= sessionQueue.count` — true once
    every queued task has been passed over at least once; `MainView` swaps
    its "N tasks" caption for "You've seen them all." when this is true).
- `Focal/NotificationManager.swift` — singleton wrapping
  `UNUserNotificationCenter` for the single inactivity-reminder
  notification. `TaskStore.updateInactivityNotification()` calls
  `reschedule(taskTitle:)`/`cancelAll()` on every queue-changing action,
  passing `currentTask?.title` so the notification body names the task.
- `Focal/DefaultsKey.swift` — `DefaultsKey` enum: the single source of truth
  for all `UserDefaults`/`@AppStorage` key strings and color-scheme value
  constants. Add new persisted settings here, not as inline string literals.

## UI layer

- `Focal/FocalApp.swift` — creates `ModelContainer` (schema:
  `[FocalTask.self, SubTask.self]`) and `TaskStore` in `init()`, injects both
  into the environment. Owns `preferredScheme` from `@AppStorage`.
- `Focal/MainView.swift` — root view. Shows the current task card (title,
  note, subtask checklist, and estimate/due/recurrence meta badges) with
  Done / Not now buttons; animates task transitions (respects Reduce Motion
  and the in-app animations toggle). Hosts the undo banner. Done / Not now
  stack vertically at accessibility Dynamic Type sizes
  (`dynamicTypeSize.isAccessibilitySize`).
- `Focal/QuickAddSheet.swift` — sheet for adding a new task. A "More
  options" disclosure exposes due date, estimate, recurrence; a Subtasks
  section adds checklist items. Guards accidental dismissal with a discard
  confirmation once any field is non-empty.
- `Focal/EditTaskSheet.swift` — sheet for editing or deleting an existing
  task, including its scheduling fields and subtasks; saves task fields via
  `@Environment(\.modelContext)` directly, but routes subtask add/update/
  delete through `TaskStore` (`addSubtask`/`updateSubtask`/`deleteSubtask`).
  Guards unsaved changes with a discard confirmation.
- `Focal/AllTasksView.swift` — sheet listing all incomplete and completed
  tasks, ordered by due-date urgency (overdue/soonest first, then no-due-date
  tasks by creation order) rather than raw insertion order. Shows a friendly
  empty state when there are no tasks at all. Incomplete rows: a leading
  checkbox completes the task directly, tap the rest of the row to edit,
  long-press context menu for Done / "Focus Now" / Edit / Delete,
  swipe-right for "Focus now", swipe-left for Done / Delete. Completed rows:
  swipe-right to restore, swipe-left to delete. Opens Settings via the gear
  icon (pushed via `navigationDestination`, not a sheet).
- `Focal/SettingsView.swift` — notifications (inactivity threshold), color
  scheme, animations toggle. If notification permission is denied,
  reverts the toggle and shows an alert with an "Open Settings" action
  (`UIApplication.openSettingsURLString`).
- `Focal/LimitedTextField.swift` — reusable `TextField` with a live
  character counter (shown once within 20 characters of the limit, red at
  the limit) and a hard clamp via `onChange`. This — not SwiftData — is
  what actually enforces `TaskLimit.titleMax`/`noteMax`.

## Extensions

- `Focal/Extensions.swift` — `String.nilIfEmpty: String?` (empty string →
  nil) and `String.trimmed: String` (strips leading/trailing whitespace
  only — does not coerce to nil). Shared formatting helpers
  (`formatEstimateMinutes`, `formatDueDate` → `DueDateDisplay`,
  `metaBadge`), the `View.undoBanner(_:animate:onUndo:)` modifier, and
  reusable views: `EstimatePicker`, `RecurrencePicker`, `SubtaskInputField`,
  and `UndoBanner` (posts a VoiceOver announcement on appear via
  `AccessibilityNotification.Announcement`).

## Testing

- **TDD.** Write the failing test in `TaskStoreTests` before implementing new
  `TaskStore` behaviour — every existing test already follows this pattern; a
  behaviour change with no test exercising it is not finished work.
- **Unit tests** (`FocalTests/TaskStoreTests.swift`) use **Swift Testing**
  (`import Testing`, `@Test`, `#expect`), not XCTest. All 49 tests live in
  one `TaskStoreTests` struct, each building an isolated in-memory
  `TaskStore` via the private `makeStore(tasks:)` helper
  (`ModelConfiguration(isStoredInMemoryOnly: true)`).
- To run a single test: `-only-testing:FocalTests/TaskStoreTests/methodName`
  (see Build & Test Commands above).
- `FocalUITests/` is stub-only (see Code Style above) — there is no UI test
  coverage of any actual screen.

