---
name: land-pr
description: Open, check and land a Focal pull request with the gh CLI: branch, commit, run the build and tests, open the pull request, watch CI, fix failures, and merge only when the maintainer has authorised it and every required check is green. Use when work in this repository is finished.
---

# Land a change

1. Work on a branch named for the change (`feat/…`, `fix/…`, `chore/…`), in a worktree under `.claude/worktrees/`.
2. Run the build and the tests from `AGENTS.md`. If `xcodebuild` is unavailable, say so; do not claim a pass. For a visible change run the `review-accessibility` skill; for a larger one a `fresh-eyes-review`.
3. Commit with a Conventional Commit message and the co-author trailer.
4. Push and `gh pr create`. The body states what changed, how it was checked, and what was not. No "Generated with" line, no personal details. Link the issue with `Fixes #n` or `Part of #n`.
5. Watch CI with `gh pr checks` and waits, not a tight loop. If a check fails, read its log and fix it on the branch.
6. When every required check is green and the maintainer has authorised the merge for this pull request: `gh pr merge --squash --match-head-commit <full head sha>`, then read the pull request state to confirm. Never use `--admin` or `--auto`.
7. Clean up: remove the worktree (after checking it holds nothing unpushed) and delete the local and remote branch.
