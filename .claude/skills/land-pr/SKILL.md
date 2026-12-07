---
name: land-pr
description: Open, check and land a Focal pull request with the gh CLI: branch, commit, run the build and tests, open the pull request, watch CI, fix failures, and merge only when the maintainer has authorised it and every required check is green. Use when work in this repository is finished.
---

# Land a change

1. Work on a branch named for the change (`feat/…`, `fix/…`, `chore/…`), in a worktree under `.claude/worktrees/`.
2. Run the build and the tests from `AGENTS.md`. If `xcodebuild` is unavailable, say so; do not claim a pass. For a visible change run the `review-accessibility` skill; for a larger one a `fresh-eyes-review`.
3. Commit with a Conventional Commit message and the co-author trailer.
4. Push and `gh pr create`. The body states what changed, how it was checked, and what was not. No "Generated with" line, no personal details. Link the issue with `Fixes #n` or `Part of #n`.
5. Wait for CI as below. If a check fails, read its log and fix it on the branch.
6. When every required check is green and the maintainer has authorised the merge for this pull request: `gh pr merge --squash --match-head-commit <full head sha>`, then read the pull request state to confirm. Never use `--admin` or `--auto`.
7. Clean up: remove the worktree (after checking it holds nothing unpushed) and delete the local and remote branch.

## Waiting for CI

`gh pr checks <n>` is a one-shot read: it exits 0 when every check passed, 8 while one is pending and 1 on a failure. To wait, start a loop in the background (the tool's background option) with a long interval, once the first checks are listed, because a loop that starts before any check exists may end at once on the exit code:

```bash
until gh pr checks <n> --required; [ $? -ne 8 ]; do sleep 120; done
```

Read the loop's output only when it finishes, then read `gh pr checks <n>` once more for the final state. Do not poll in the foreground, and do not report while a loop is still running: stop it first.
