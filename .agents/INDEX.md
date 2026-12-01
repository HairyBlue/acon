# Agentic Conventions & Control Plane Network (ACON) — Index & Lookup Matrix

This index maps developer symptoms, task goals, technology stacks, and engineering workflows to the exact skill or rule in `.agents/` and the root `AGENTS.md` Control Plane constitution.

## Provenance and MIT notice

Capability and optional-learning discovery pointers are informed by Fleet `docs/PHILOSOPHY.md` and `skills/compound-learning/SKILL.md`, revision `0af843fa2c92413ea16c50e50bd8a9e24f1d1995`. See the [local provenance and full MIT notice](reference/crew/README.md#provenance-and-mit-notice). No source runtime or new skill is imported.

## End provenance and MIT notice

---

## 1. Quick Symptom & Task Lookup

| Symptom / Task Goal | Likely Cause / Area | Recommended Skill or Rule |
| :--- | :--- | :--- |
| **Agent Orchestration & Control Plane** | Capability discovery and authorized routing before delegated SHIP; reading conventions alone does not establish execution support. Missing required capabilities mean BLOCKED | [`AGENTS.md`](../AGENTS.md), [`.agents/rules/agent-control-plane.md`](rules/agent-control-plane.md), [portable fleet reference](reference/crew/README.md) |
| **Relentless plan / design interrogation** | Plan has unresolved branches, ambiguities, or missing edge cases | [`.agents/skills/productivity/grill-me/SKILL.md`](skills/productivity/grill-me/SKILL.md) |
| **Grill plan while generating ADRs & domain docs** | Need to sharpen domain terms while interrogating a design | [`.agents/skills/productivity/grill-me/SKILL.md`](skills/productivity/grill-me/SKILL.md), [`.agents/skills/engineering/domain-modeling/SKILL.md`](skills/engineering/domain-modeling/SKILL.md) |
| **Turn conversation into a formal spec** | Architecture settled, need an actionable specification | [`.agents/skills/engineering/to-spec/SKILL.md`](skills/engineering/to-spec/SKILL.md) |
| **API & RESTful contract design** | Resource modeling, RFC 7807 problem details, idempotency keys, cursor pagination | [`.agents/skills/engineering/api-design/SKILL.md`](skills/engineering/api-design/SKILL.md) |
| **Prompt engineering & agent briefing** | Brain dump to clean task spec, 9-dimension extraction, model calibration | [`.agents/skills/productivity/prompt-master/SKILL.md`](skills/productivity/prompt-master/SKILL.md) |
| **Opt-in TDD and code review** | Explicit Captain request for red-green-refactor TDD or two-axis diff review | [`.agents/skills/engineering/tdd/SKILL.md`](skills/engineering/tdd/SKILL.md), [`.agents/skills/engineering/code-review/SKILL.md`](skills/engineering/code-review/SKILL.md) |
| **Refactoring & code smell cleanup** | Fowler refactoring catalog, Two-Hats rule, guard clauses, strangler fig | [`.agents/skills/engineering/refactoring/SKILL.md`](skills/engineering/refactoring/SKILL.md) |
| **Zero-downtime database migrations (High-Traffic Prod)** | 5-phase Expand/Contract, concurrent indexing, lock timeouts, batched backfills | [`.agents/skills/engineering/zero-downtime-migrations/SKILL.md`](skills/engineering/zero-downtime-migrations/SKILL.md) |
| **Rigorous code review (Standards + Spec)** | Two-axis diff review against coding standards and issue specs | [`.agents/skills/engineering/code-review/SKILL.md`](skills/engineering/code-review/SKILL.md) |
| **Frontend file structure & zero custom primitives** | Modular files (≤300 lines), pragmatic logic separation, reuse UI primitives | [`.agents/skills/engineering/frontend-conventions/SKILL.md`](skills/engineering/frontend-conventions/SKILL.md) |
| **Deep module & clean architecture design** | Designing interfaces with small surfaces and hidden complexity | [`.agents/skills/engineering/codebase-design/SKILL.md`](skills/engineering/codebase-design/SKILL.md), [`.agents/skills/engineering/improve-codebase-architecture/SKILL.md`](skills/engineering/improve-codebase-architecture/SKILL.md) |
| **Enforce deep modules in TypeScript** | Setting up dependency-cruiser boundary rules | [`.agents/skills/engineering/setup-ts-deep-modules/SKILL.md`](skills/engineering/setup-ts-deep-modules/SKILL.md) |
| **Bug diagnosis or performance regression** | Fast-path direct fix for obvious bugs; systematic feedback loop for elusive bugs | [`.agents/skills/engineering/diagnosing-bugs/SKILL.md`](skills/engineering/diagnosing-bugs/SKILL.md) |
| **Throwaway prototype for UX/logic** | Validate UI interaction or state before writing production code | [`.agents/skills/engineering/prototype/SKILL.md`](skills/engineering/prototype/SKILL.md) |
| **Interactive CLI setup wizard for humans** | Guide user through manual cloud/secret/dashboard setup | [`.agents/skills/engineering/wizard/SKILL.md`](skills/engineering/wizard/SKILL.md) |
| **Session compacting & agent handoff** | Hand off ongoing conversation state to another session | [`.agents/skills/productivity/handoff/SKILL.md`](skills/productivity/handoff/SKILL.md) |
| **Writing or structuring implementation plans (`docs/plans/`)** | Opt-in implementation planning (`/plan` or major architectural rewrites) | [`.agents/skills/productivity/writing-plans/SKILL.md`](skills/productivity/writing-plans/SKILL.md) |
| **Authoring skills & guidelines for AI** | Writing effective prompt files, skills, and AGENTS.md | [`.agents/skills/productivity/writing-for-agents/SKILL.md`](skills/productivity/writing-for-agents/SKILL.md) |
| **Technical writing & post-mortems / optional durable learning** | RFCs, architecture decisions, post-mortems; for reusable lessons, propose evidence-grounded, deduplicated text in-session first. Persist only after separate Captain approval of exact text/path/scope and assigned-worker verification; transient handoff is not durable learning | [`.agents/skills/productivity/technical-writing-for-engineers/SKILL.md`](skills/productivity/technical-writing-for-engineers/SKILL.md), [portable learning acceptance](reference/crew/README.md#acceptance-scenarios) |
| **General progress report — daily, weekly, monthly, or custom (including legacy daily/Notion/Obsidian wording)** | Provenance-labeled local Markdown for manual-only reports; optional Git metadata only after the user confirms scope | [`.agents/skills/productivity/daily-progress-report/SKILL.md`](skills/productivity/daily-progress-report/SKILL.md) |
| **MPOR Efficiency report and accomplishment narrative** | Human-confirmed function groups, expected-output rows/units, Efficiency-only table, period narrative, optional plain-text cards | [`.agents/skills/productivity/mpor-report/SKILL.md`](skills/productivity/mpor-report/SKILL.md) |
| **Developer stories & portfolio case studies** | Anti-slop technical narratives, builder journeys, dispatches, CASI framework | [`.agents/skills/productivity/developer-story/SKILL.md`](skills/productivity/developer-story/SKILL.md) |
| **Anti-overengineering & YAGNI code razor** | Stop AI bloat, 7-Rung Decision Ladder, helper elimination, debt ledger | [`.agents/skills/productivity/ponytail/SKILL.md`](skills/productivity/ponytail/SKILL.md) |
| **Adopt ACON into repository / sync** | Bootstrap Control Plane, skills catalog, zero-symlink invariant, Two-Tier AGENTS.md | [`.agents/skills/productivity/adopt-acon/SKILL.md`](skills/productivity/adopt-acon/SKILL.md) |
| **Inbox triage, reply drafts & second-brain notes** | Filter emails/messages into crisp replies and clean local Markdown notes | [`.agents/skills/productivity/inbox-and-notes-triage/SKILL.md`](skills/productivity/inbox-and-notes-triage/SKILL.md) |
| **Personal day planning** | Prioritize daily tasks, schedules, and non-coding ops | [`.agents/skills/productivity/personal-day-planning/SKILL.md`](skills/productivity/personal-day-planning/SKILL.md) |
| **OnlineJobs.ph & remote job scouting** | Evaluate postings, catch attention checks/red flags, draft tailored proposals | [`.agents/skills/productivity/job-hunt-onlinejobs/SKILL.md`](skills/productivity/job-hunt-onlinejobs/SKILL.md) |
| **Sports storyboarding, technique & tactics** | Numbered sports animation panels, editor steps, player mechanics, and team positioning | [`.agents/skills/sports/SKILL.md`](skills/sports/SKILL.md) |
| **SEO & organic growth** | Keyword opportunity mapping, technical SEO/CRO audits, intent-first briefs | [`.agents/skills/seo-growth/SKILL.md`](skills/seo-growth/SKILL.md) |
| **Business & client operations** | SOP builder, client status/scope guard, competitor & spend audit | [`.agents/skills/business/SKILL.md`](skills/business/SKILL.md) |
| **Amazon FBA & Seller Central ops** | ASIN/margin research, listing SEO, PPC wasted-spend audit, FBA restock/reviews | [`.agents/skills/amazon-ops/SKILL.md`](skills/amazon-ops/SKILL.md) |
| **Craft UI/UX design & intent routing** | Stop generic AI slop, enforce hierarchy, select from 67 styles | [`.agents/skills/design/SKILL.md`](skills/design/SKILL.md), [`.agents/skills/design/interface-design/SKILL.md`](skills/design/interface-design/SKILL.md) |
| **Impeccable Design Director & Engine** | 23 lifecycle commands, craft floor quality floor, mechanical anti-pattern detector CLI | [`.agents/skills/design/impeccable/SKILL.md`](skills/design/impeccable/SKILL.md) |
| **Clean / Minimalist UI design** | Ample whitespace, 8pt grid, clear contrast, low clutter | [`.agents/skills/design/styles/clean/DESIGN.md`](skills/design/styles/clean/DESIGN.md), [`.agents/skills/design/styles/minimal/DESIGN.md`](skills/design/styles/minimal/DESIGN.md) |
| **Slick / Modern SaaS UI design** | Linear/Vercel feel, dark elevation, Inter + Mono, subtle borders | [`.agents/skills/design/styles/sleek/DESIGN.md`](skills/design/styles/sleek/DESIGN.md), [`.agents/skills/design/styles/bento/DESIGN.md`](skills/design/styles/bento/DESIGN.md) |
| **Audit or strip generic AI design slop** | Eliminate unmotivated purple gradients, flat hierarchy, monotone grid | [`.agents/skills/design/interface-design/commands/design-deslop.md`](skills/design/interface-design/commands/design-deslop.md), [`.agents/skills/design/interface-design/commands/design-review.md`](skills/design/interface-design/commands/design-review.md) |
| **Explicit multi-domain UI audit** | Read-only existing-interface audit across accessibility, layout, writing, typography, and polish; evidence, coverage, prioritized findings, and verdict | [`.agents/skills/design/better-interface/SKILL.md`](skills/design/better-interface/SKILL.md) |
| **Motion opportunity discovery** | Read-only scan of existing interaction seams; gate by frequency, purpose, speed, function, and reduced motion | [`.agents/skills/design/find-animation-opportunities/SKILL.md`](skills/design/find-animation-opportunities/SKILL.md) |
| **Form UX & schema validation** | Real-time validation timing, accessible inputs, multi-step flows, error recovery | [`.agents/skills/design/craft/form-validation.md`](skills/design/craft/form-validation.md) |
| **UI state coverage (5 states)** | Empty, loading, error, success, and partial states across interactive surfaces | [`.agents/skills/design/craft/state-coverage.md`](skills/design/craft/state-coverage.md) |
| **Accessibility baseline (WCAG 2.2)** | Contrast ratios, focus rings, touch targets, screen readers, keyboard navigation | [`.agents/skills/design/craft/accessibility-baseline.md`](skills/design/craft/accessibility-baseline.md) |
| **Motion, springs & micro-interactions** | Physics-based animation, spring dynamics, transition choreographies, reduced motion | [`.agents/skills/design/craft/motion.md`](skills/design/craft/motion.md) |
| **Typography hierarchy & rhythm** | Type scales, vertical rhythm, font pairing, line-height calibration, tension contracts | [`.agents/skills/design/craft/typography-hierarchy.md`](skills/design/craft/typography-hierarchy.md) |
| **Color tokens & palette discipline** | Semantic color tokens, 60-30-10 rule, dark mode surfaces, accent caps | [`.agents/skills/design/craft/color.md`](skills/design/craft/color.md) |
| **RTL & BiDi layout support** | Logical CSS properties, mirroring, bi-directional text, RTL-safe icons | [`.agents/skills/design/craft/rtl-and-bidi.md`](skills/design/craft/rtl-and-bidi.md) |
| **UX laws & cognitive models** | Fitts's Law, Hick's Law, Miller's Law, Jakob's Law, Doherty Threshold | [`.agents/skills/design/craft/laws-of-ux.md`](skills/design/craft/laws-of-ux.md) |
| **Static code security audit** | OWASP Top 10 (2021), OWASP API Security Top 10 (2023), D1-D10 matrix, taint analysis, AST triage, closed-loop remediation | [`.agents/skills/security-devops/security-audit/SKILL.md`](skills/security-devops/security-audit/SKILL.md) |
| **Secrets & credential leakage protection** | Zero-leakage policy for env files, API keys, and credentials | [`.agents/rules/security-secrets-guard.md`](rules/security-secrets-guard.md) |
| **Git pre-commit hooks & guardrails** | Block destructive git commands or set up Husky/lint-staged | [`.agents/skills/security-devops/git-guardrails/SKILL.md`](skills/security-devops/git-guardrails/SKILL.md), [`.agents/skills/security-devops/setup-pre-commit/SKILL.md`](skills/security-devops/setup-pre-commit/SKILL.md) |
| **Git worktrees & branch isolation** | Multi-agent worktree isolation topology, lifecycle, collision avoidance | [`.agents/skills/security-devops/git-worktrees/SKILL.md`](skills/security-devops/git-worktrees/SKILL.md) |
| **Shell automation & bash scripts** | Strict modes (`set -euo pipefail`), cleanup traps, safe quoting, `getopts` | [`.agents/skills/security-devops/shell-scripting/SKILL.md`](skills/security-devops/shell-scripting/SKILL.md) |

---

## 2. Category & Suite Index

| Category / Directory | Count | Main Entry File |
| :--- | :--- | :--- |
| **[`skills/design/`](skills/design/)** | 4 Skills + 67 Presets + 17 Craft References | Master design orchestrator, craft engineering (`interface-design`), Impeccable Design Director (`impeccable`), `better-interface`, `find-animation-opportunities`, 67 curated aesthetic style presets, and 17 design craft references |
| **[`skills/engineering/`](skills/engineering/)** | 14 Skills | Architecture, refactoring, debugging, code review, API design, frontend-conventions, domain-modeling, codebase-design, opt-in TDD, zero-downtime migrations |
| **[`skills/productivity/`](skills/productivity/)** | 14 Skills | Anti-overengineering (`ponytail`), MPOR reports (`mpor-report`), daily progress reports (`daily-progress-report`), interrogation (`grill-me`), 9-dimension prompting (`prompt-master`), opt-in planning (`writing-plans`), repository adoption (`adopt-acon`), handoffs, developer stories, inbox triage, day planning, job scouting (`assistant` symlinks here) |
| **[`skills/seo-growth/`](skills/seo-growth/)** | 3 Skills | Search-intent keyword mapping, technical SEO & CRO audits, SEO content briefs |
| **[`skills/business/`](skills/business/)** | 3 Skills | Step-by-step SOPs, client delivery & scope guard, competitor & spend audits |
| **[`skills/amazon-ops/`](skills/amazon-ops/)** | 4 Skills | ASIN/margin research, listing SEO & backend keywords, PPC wasted-spend audit, FBA restock & review triage |
| **[`skills/security-devops/`](skills/security-devops/)** | 6 Skills | Security audit (universal engine), git guardrails, git worktrees, shell scripting, conventional commits, setup-pre-commit |
| **[`rules/`](rules/)** | 4 Global Rules | [`.agents/rules/`](rules/) (`agent-control-plane.md`, `security-secrets-guard.md`, `git-conventional-commits.md`, `progress-reporting.md`) |
| **[`reference/schemas/`](reference/schemas/)** | 7 Markdown contract specifications | Normative readable field/rule tables: [ScoutReport](reference/schemas/scout-report.md), [ShipDiff](reference/schemas/ship-diff.md), [GrillInterview](reference/schemas/grill-interview.md), [TaskContract](reference/schemas/task-contract.md), [HandoffState](reference/schemas/handoff-state.md), [BearingsDigest](reference/schemas/bearings-digest.md), and [ReviewReport](reference/schemas/review-report.md). Markdown documents are normative documentation, not executable validation schemas. |
| **[`reference/`](reference/)** | 1 Reference Catalog | Consolidated reference catalogs (`fowler-smells.md`) |
