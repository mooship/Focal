---
name: delete-first
description: "Challenge whether a Focal change should be built at all, before and after it is written: whether the code, option, abstraction, file or document needs to exist, what the repository or the platform already does, what can be deleted instead, and the smallest change that meets the goal. Use before building a feature, when a change looks large for what it claims, and when asked to simplify, cut or lean out a change. The independent read is the lean-reviewer agent."
---

# Delete first

`AGENTS.md` says the best code is the code that is not written. This skill is the procedure for asking that on one change, before the design is settled and again on the diff. It runs earlier and stricter than `simplify`; `fresh-eyes-reviewer` reads a diff against everything in `AGENTS.md`, this reads it only for what could be less.

Example: a change adds a second date-formatting helper beside `formatDueDate` in `Extensions.swift`. The question in section 1 is whether the existing helper does the job; the new one survives only if it names the case the old one cannot serve.

## 1. Before building

Answer each in a sentence or two, with a path for anything you say exists. "Do not know" means look, not guess.

1. **Does it need to exist?** Which goal fails without it? A piece that serves no goal, or a case nobody has, is cut.
2. **What already does this?** Search the repository first (`TaskStore`, the models, the helpers and views in `Extensions.swift`), then the SwiftUI and SwiftData platform APIs. Do not add a package.
3. **What can be deleted instead?** A change that removes code, a branch, a setting or a document and meets the goal beats one that adds. A deletion is its own change.
4. **What is the smallest change that meets the goal?** Compare it with what is planned and list what the larger version adds and who needs it.
5. **Does each addition earn its place?** For every new file, type, setting, `AppStorage` key and document, name its first user. A protocol needs two implementations, counting the test double.

Stop at the first answer that removes work, and say what the change becomes.

## 2. At review

Read the diff for each of these, with `path:line` and the proposed deletion:

- An addition no goal needs, or duplication of an existing helper or view.
- A speculative protocol or generic with one implementation.
- Dead code, an unused parameter, a branch no input reaches, a setting nobody reads.
- A document that restates the code.
- A test that repeats another test's assertions with different data and no different outcome (say what it duplicates).
- Net lines: added minus removed.

Check each proposal before making it: search for users of what you would delete.

## 3. What you never propose

- The only test of a behaviour, or any accessibility, privacy or security measure (VoiceOver labels, Reduce Motion handling, the undo window extension).
- Removing the localisation catalog structure; it is kept on purpose.
- A proposal never overrides `AGENTS.md`. When unsure whether something is required, report the question, not a cut.

## 4. Report

Order proposals by risk, safest removal first. Each is `path:line - what could go. Saves: N lines or files. Fix: delete, merge or simplify, and what stays`. Add a short "kept" list of what you questioned and found necessary. If you propose nothing, say what you searched. The author decides; a deletion that is its own change goes under Issues to file.
