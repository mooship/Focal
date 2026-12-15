@AGENTS.md

## Project skills and agents

The skill `delete-first` in `.claude/skills/` is the procedure behind the engineering principle in `AGENTS.md`; load it before building a feature or when a change looks large. The read-only agents `fresh-eyes-reviewer`, `lean-reviewer` and `security-reviewer` in `.claude/agents/` run `sonnet`; use them for an independent read of a diff before a pull request.

## Models

In Claude Code the tiers in `AGENTS.md` are `haiku`, `sonnet` (default) and `opus`. Set the `model` parameter on every `Agent` call on purpose: leaving it out inherits the session's model, which may be the one above the most capable tier. Never start a `fable` agent without human authorisation in the current conversation.

## Personal preferences

Claude Code also reads `CLAUDE.local.md` (git-ignored) for your own working style.

## Editing the instruction files

Keep this file and `AGENTS.md` under about 200 lines each, with specific checkable rules in one place only. Procedures for one task belong in a skill. A rule that must always hold belongs in a hook or a check, not only in prose.
