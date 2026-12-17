# Creating & Orchestrating an Agent Crew (`crew-orchestration`)

## Use When
Operating as an Orchestrator / Chief of Staff / Team Lead, designing a new bot team, or running `/teamwork` / *"use a crew"* across multiple agents. (When working as a single Normal Agent on a small or tightly coupled task, execute directly without multi-agent relay overhead.)

## 1. Designing or Sizing a Crew
1. **Four Core Roles:**
   - **Orchestrator / Team Lead (`Reasoning Tier`):** Intakes the goal, resolves genuine ambiguity, decomposes disjoint slices, assigns exact skill paths, and synthesizes verified results. Never authors code and reviews its own output.
   - **Scout (`Fast Read-Only`):** Maps existing utilities, manifests, schemas, and exact file boundaries so concurrent workers never collide. Never modifies files.
   - **Specialist Workers (`Budget / Workhorse Tier`):** Execute bounded slices in parallel across **non-overlapping file scopes** (both cross-layer like Backend + Frontend, and intra-layer like 2+ Frontend workers on separate pages or 2+ Backend workers on separate endpoints). Hold shared wiring files (`App.tsx`, router registries, barrel exports) for a single final Synthesis step.
   - **Independent Reviewer (`Read-Only QA / Security`):** Audits the uncommitted diff (`security-devops/SKILL.md`) in a separate context from the writer before sign-off.
2. **Provider-Neutral Two-Tier Routing:** Pair any high-reasoning lead model with cost-efficient workhorse models across any provider (Gemini, Anthropic, OpenAI, open-weights, or mixed).
3. **Runtime Surface Selection:**
   - *OpenBot / OpenMausBot:* Discover live teammates (`list_agents` or channel members), assign via `channel_assign` (in channels) or `send_message` (direct chat), and yield until replies arrive (never poll in loops).
   - *T3 Code:* Coordinate persistent project crew threads (`t3_thread_list` -> `t3_thread_send` + `t3_thread_wait`).
   - *CLI Subagents / Parallel Panes:* Isolate concurrent writers on shared repos using `security-devops/references/git-worktrees.md` (`.worktrees/<slice>`).

## 2. Standalone Worker Brief Contract (`TaskContract`)
A teammate or subagent cannot see your private chat context. Every delegation message must stand alone and include:
- **Goal & Definition of Done:** Exact outcome expected and observable acceptance checks.
- **Strict File / Scope Ownership:** Allowed files/folders to edit and files explicitly off-limits.
- **Skills to Read First:** Exact skill + `references/*.md` paths to read on demand (never paste 400-line skills inline when the worker has file access).
- **Hard Guardrails:** Zero `git commit`/`push`/branch deletes, zero unapproved dependencies, zero critical OS/credential path touches, zero live external sends/posts/applies/payments without explicit user approval.
- **Required Evidence Return (`ScoutReport` / `ShipDiff`):** Exact files read or changed, `build / typecheck / lint` command results, and remaining risks/blockers.

## 3. Consolidated Status & Bearings Recap (`BearingsDigest`)
When completing a multi-agent phase or answering *"status / recap / bearings"*, report four crisp sections:
1. **Needs Your Call:** Decisions or approvals blocking the next step (or `None`).
2. **Landed & Verified:** Completed slices + what passed verification (`build/typecheck/lint` + QA review).
3. **Underway:** Active parallel assignments and owners.
4. **Next Up:** Immediate queued step once current work or approval clears.
