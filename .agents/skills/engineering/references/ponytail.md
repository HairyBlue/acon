# Ponytail: Anti-Overengineering & Bloat Audit

## 1. The 7-Rung Decision Ladder (Evaluate Top to Bottom)
1. **Rung 1 - YAGNI:** Is an immediate user requirement or failing reproduction demanding this right now? Delete speculative hooks, future-proofing wrappers, and unrequested features.
2. **Rung 2 - Codebase Reuse:** Grep `utils/`, `lib/`, `services/`, and models first. Never write a second date formatter, HTTP wrapper, or modal primitive.
3. **Rung 3 - Standard Library First:** Prefer native runtime primitives (`crypto.randomUUID()`, `structuredClone()`, `URLSearchParams`, `pathlib.Path`, `dataclasses`, `DateTimeImmutable`) over packages.
4. **Rung 4 - Platform Natives:** Prefer `<dialog>`, `<details>`, `FormData`, CSS Grid, `@container`, and `:has()` over custom JS state machines.
5. **Rung 5 - Zero New Dependencies:** Solve with packages already locked in the manifest. Require explicit user approval before adding any dependency.
6. **Rung 6 - Inline Clarity:** Keep 1-to-2-line idiomatic logic inline at the call site until real duplication (`3+` call sites) earns extraction.
7. **Rung 7 - Minimum Working Diff:** Touch only the files required to satisfy the request and pass `build / typecheck / lint`.

## 2. Non-Negotiable Safety Floor
Simplicity never excuses skipping: (1) parameterized queries & tenant/role authorization, (2) boundary runtime input validation, (3) actionable error handling, (4) semantic accessibility, or (5) passing build/typecheck/lint checks.

## 3. On-Demand Ponytail Audits (When Invoked Explicitly)
- **Bloat Audit (`ponytail-audit`):** Scan target module(s) for single-use wrapper layers, pass-through abstractions, dead exports, redundant dependencies replaceable by stdlib, and files `>300 lines`. Rank cuts by lines removed vs. zero behavior change.
- **Debt Triage (`ponytail-debt`):** Distinguish *toxic debt* (blocks current changes, hides bugs, leaks internal state across seams) from *inert ugly code* (untouched, stable). Recommend refactoring only high-interest seams.
- **Diff Simplicity Review (`ponytail-review`):** Inspect `git diff` and flag any symbol, file, config flag, or dependency not required by the user's prompt.
