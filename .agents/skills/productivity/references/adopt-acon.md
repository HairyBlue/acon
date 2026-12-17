# Adopt ACON Into a Target Repository

## Use When
Bootstrapping or syncing ACON's `AGENTS.md` constitution and categorized `.agents/skills/` into another project repository.

## Process
1. **Inspect Target Repo First (Read-Only):** Read existing `AGENTS.md`, `CLAUDE.md`, dependency manifests, and local `build / typecheck / lint` scripts so project-specific conventions are preserved.
2. **Zero-Symlink Physical Copy:** Copy real directories and files only (`0` symlinks inside `.agents/`, preventing broken links across Windows, WSL, Docker, CI, and git worktrees).
3. **Two-Tier Root `AGENTS.md` Merge:**
   - **Command Bridge:** ACON Normal Agent default, Search-First, 7-Rung YAGNI, Provider-Neutral routing, Zero Direct Git Mutations, and Critical Filesystem Redlines.
   - **Workshop Manual:** Target project's real stack, folder conventions, and verified `build / typecheck / lint` commands. Mirror to `CLAUDE.md` if needed.
4. **Copy Selected Categorized Skills:** Copy `.agents/skills/<category>/` (`engineering`, `design`, `security-devops`, `productivity`, `business`, `marketing`, or the subset requested) into `<target>/.agents/skills/` (no `.agents/rules/` or `.agents/reference/` clutter needed).
5. **Verify Clean Diff:** Confirm `find <target>/.agents -type l` returns empty, report `git -C <target> status -s`, and leave uncommitted for user review.
