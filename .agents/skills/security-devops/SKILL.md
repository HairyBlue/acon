---
name: security-devops
description: Two-axis code & OWASP/API security review, taint auditing, secrets hygiene, isolated multi-agent git worktrees, hardened shell scripting, and strict git/filesystem safety gates.
---

# Code Review, Defensive Security & DevOps Guardrails

## 1. Two-Axis Diff & Security Review Checklist
1. **Axis 1 - Spec Match & Simplicity (YAGNI):** Confirm every requested requirement works end to end, flag unrequested scope creep or dead wrappers, verify UI files stay `<=300 lines`, and confirm `build / typecheck / lint` pass (do not demand unrequested test suites).
2. **Axis 2 - Defensive Security & Taint Trace (`Source -> Validation -> Sink`):**
   - Check dependency manifests first, then trace untrusted inputs across routes, background jobs, file paths, and tool/webhook handlers.
   - Audit **OWASP Web & API Top 10**: BOLA/BFLA object & role checks on every read/write, SQL/NoSQL/Command/Template Injection, XSS & open redirects, SSRF on user-supplied URLs, Mass Assignment, path traversal/symlink escapes, rate limiting, and raw-body HMAC + replay protection on webhooks.
   - For deep audits, load [`core/taint-analysis.md`](core/taint-analysis.md), [`core/anti-hallucination.md`](core/anti-hallucination.md), [`threat-models/owasp-top-10.md`](threat-models/owasp-top-10.md), [`threat-models/d1-d10-matrix.md`](threat-models/d1-d10-matrix.md), [`threat-models/api-contracts.md`](threat-models/api-contracts.md), and [`threat-models/webhooks-and-event-integrity.md`](threat-models/webhooks-and-event-integrity.md).
3. **Secrets & Privacy Zero-Leakage:** Confirm zero hardcoded keys, tokens, `.env` values, private keys, or personal identifiers (in public templates) in code, logs, or tracked files.
4. **Git & Critical Filesystem Redlines:** Confirm zero unauthorized `git commit`, `push`, `tag`, `merge`, `reset --hard`, `checkout --`, or `clean -fd`, and zero touches to OS/system or credential paths (`/etc`, `/usr`, `/bin`, `/boot`, `~/.ssh`, `~/.gnupg`, outside workspace).
5. **Review Verdict Output:** Lead with **PASS** or **FAIL**, then list findings labeled **`[VERIFIED FLAW]`**, **`[SPEC / CONTRACT MISMATCH]`**, or **`[MANUAL REVIEW]`** with exact `file:line` evidence and minimal root fix (see [`reporting/report-template.md`](reporting/report-template.md)).

## 2. Shell Script & Git Worktree Hygiene
- **Shell Scripts:** Always use `#!/usr/bin/env bash`, `set -euo pipefail`, cleanup `trap` handlers for temp files, quoted `"${vars}"`, and explicit tool checks (`command -v`).
- **Parallel Multi-Agent Git Worktrees:** When running 2+ concurrent CLI coding workers on overlapping repo areas, isolate them in `.worktrees/<slice>` per [`references/git-worktrees.md`](references/git-worktrees.md).
