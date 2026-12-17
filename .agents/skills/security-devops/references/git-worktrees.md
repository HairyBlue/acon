# Git Worktree Isolation for Parallel Workers

## Use When
Running 2 or more concurrent CLI coding workers on a shared repository where working-tree edits or build outputs could collide. (Skip worktrees for single-agent tasks or strictly disjoint directory slices.)

## Process
1. **Pre-Flight Check:** Run `git status -s` and `git worktree list`. Ensure `.worktrees/` is ignored in `.gitignore` or `.git/info/exclude` so worktree directories are never staged.
2. **Create Scoped Worktrees:** Create one worktree per parallel slice under `.worktrees/<slice-slug>` (`git worktree add -b feat/<slice-slug> .worktrees/<slice-slug>`), respecting branch-creation approval gates when active.
3. **Isolated Verification:** Reuse shared package caches (`pnpm`/`npm`/`uv`/`cargo`), run `build / typecheck / lint` inside each worktree, and confirm zero out-of-scope edits (`git status -s`).
4. **Safe Integration & Cleanup:** Review diffs before integrating. Never run `git worktree remove --force` on unreviewed work, and never run `git commit`, `git merge`, `git push`, or `git branch -D` without explicit user approval.
