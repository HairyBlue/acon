# Spec Synthesis & Implementation Plans (Opt-In Only)

> **Activation Rule:** Use **only** when the user explicitly asks to turn a discussion into a spec (`to-spec`) or explicitly asks for an implementation plan (`/plan`, *"write a plan first"*), or on an approved multi-system rewrite. Default everyday coding uses direct execution.

## 1. Conversation-to-Spec (`to-spec`)
Synthesize decisions already agreed in the conversation plus verified codebase facts into a crisp spec (do **not** re-interview the user when synthesizing):
- **Problem & Goal:** 2 to 3 sentences stating the user outcome and why now.
- **In Scope / Out of Scope:** Explicit boundaries preventing scope creep.
- **Technical Design:** Data/schema changes, API/interface contracts, UI states (Empty, Loading, Error, Success), and auth/security rules.
- **Acceptance Criteria:** Observable, deterministic pass/fail checks (`build / typecheck / lint` + user-visible behavior).

## 2. Vertical-Slice Implementation Plan (`writing-plans`)
Break approved work into small, independently verifiable slices rather than horizontal "all DB, then all services, then all UI" layers:
1. **Context & Pinned Stack:** Target files, reused utilities, and zero-new-dependency check.
2. **Ordered Slices (2 to 6 steps):** For each slice, list **Exact Files Touched** (highlighting disjoint files that parallel workers can build concurrently vs. shared entry points reserved for final synthesis), **Concrete Change**, and **Verification Command**.
3. **Approval & Safety Gates:** Call out any migrations, external integrations, or destructive steps requiring explicit user approval before execution.
