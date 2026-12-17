---
name: engineering
description: Software engineering suite covering ponytail anti-overengineering, deep-module codebase design & ADRs, REST APIs & zero-downtime DB migrations, debugging & refactoring, process automation & AI workflows, live browser verification, opt-in specs/plans, and opt-in TDD.
---

# Software Engineering, Automation & Web Verification Suite

## Core Invariants (Always Active)
1. **Verify Pinned Manifests First:** Read `package.json`, `pyproject.toml`, `composer.json`, `Cargo.toml`, or `go.mod` and search existing utilities/models before choosing APIs. Never add dependencies without explicit user approval.
2. **7-Rung Simplicity (Ponytail):** Apply in order: (1) YAGNI, (2) Codebase reuse, (3) Runtime stdlib, (4) HTML/CSS/OS platform natives, (5) Already-installed packages, (6) 1-to-2-line inline clarity, (7) Minimum working diff (`<=300 lines` per file).
3. **Safety Floor:** Never trade away parameterized queries, boundary runtime schema validation, explicit error handling, or WCAG 2.2 AA accessibility for shorter code.
4. **Deterministic Verification:** Verify via project **compiler, typecheck, and linter** checks (plus existing tests). Author new automated tests **only** when explicitly requested or when an intentional behavior change updates an existing test.

## Reference Playbooks (Read On Demand)
Load only the matching reference guide for the task at hand:

| Task / Trigger | Reference Guide |
| :--- | :--- |
| Anti-overengineering check, bloat audit, tech-debt scan, or diff simplicity review | [`references/ponytail.md`](references/ponytail.md) |
| Module boundaries, deep interfaces, seams/adapters, `CONTEXT.md` domain model, or ADRs | [`references/codebase-design.md`](references/codebase-design.md) |
| Backend endpoints, RFC 7807 errors, idempotency, webhooks, or zero-downtime DB migrations | [`references/api-and-migrations.md`](references/api-and-migrations.md) |
| Bug root-cause investigation, performance regressions, or behavior-preserving refactoring | [`references/debugging-and-refactoring.md`](references/debugging-and-refactoring.md) (+ [`references/fowler-smells.md`](references/fowler-smells.md)) |
| Trigger-Transform-Action specs, idempotent HMAC webhooks, n8n/Make/OpenBot flows, or AI node QA | [`references/automation-ai.md`](references/automation-ai.md) |
| Snapshot-first browser automation, isolated parallel tabs, live local app dogfooding, or auth gates | [`references/browser-use.md`](references/browser-use.md) |
| Synthesizing an architectural discussion into a technical spec or `/plan` (opt-in only) | [`references/spec-and-plan.md`](references/spec-and-plan.md) |
| Explicit user request for Test-Driven Development or new automated test suites (opt-in only) | [`references/tdd.md`](references/tdd.md) |
