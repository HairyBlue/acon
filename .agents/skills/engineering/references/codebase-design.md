# Deep-Module Codebase Design, Domain Modeling & ADRs

## 1. Deep Modules & Seams
- **Deep Module:** Pack substantial behavior behind a small, obvious interface (`interface << implementation`). Avoid **shallow modules** (pass-through classes, 1-line wrappers, config bags that expose every internal step).
- **Vocabulary:**
  - **Module:** Any unit with an interface and an implementation (function, package, or slice).
  - **Interface:** Everything a caller must know (types, invariants, error modes, ordering constraints).
  - **Seam:** The exact boundary where behavior can be swapped without editing callers. One adapter = hypothetical seam (keep it simple); two real adapters (e.g., Postgres + in-memory test fake, or Stripe + PayPal) = earned seam.
  - **Locality:** Changes, bugs, and domain rules stay concentrated inside one module instead of shotgun-scattered across callers.
- **Design It Twice:** On non-trivial modules or schemas, sketch 2 genuinely different interface shapes (e.g., pull vs. push, stateful handle vs. pure batch function), compare caller ergonomics, and pick the narrower interface.
- **Deletion Test:** Good module boundaries let you delete a feature by deleting a folder/file rather than surgically editing 15 shared files.

## 2. Domain Modeling (`CONTEXT.md` & Ubiquitous Language)
- Reuse exact domain nouns from `CONTEXT.md` (or existing schema/types) in code, routes, and UI copy; never invent parallel synonyms for the same concept (e.g., mixing `Organization`, `Workspace`, and `Tenant`).
- When domain rules change or a repo lacks `CONTEXT.md` and the user asks to model the domain, document core entities, invariants, lifecycle state transitions, and edge-case scenarios concisely.

## 3. Architecture Decision Records (`docs/adr/NNNN-slug.md`)
Record an ADR only when making or revising a high-consequence architectural choice (storage engine, auth boundary, queue/event topology, multi-tenancy model):
- **Status:** `Proposed | Accepted | Superseded by NNNN`
- **Context:** Concrete constraints, load/data facts, and why a decision is needed now.
- **Options Considered:** 2 to 3 realistic options with honest pros/cons.
- **Decision & Consequences:** Chosen option, trade-offs accepted, and what would trigger revisiting it.
