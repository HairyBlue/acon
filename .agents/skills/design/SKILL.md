---
name: design
description: UI/UX craft, strict flat anti-AI-slop defaults, 5-state coverage, WCAG 2.2 AA accessibility, 68 aesthetic presets, rapid UI prototypes, and Figma Design / FigJam / Slides workflows.
---

# UI/UX Craft, Presets & Figma Design Suite

## Strict UI Defaults (Unless Explicitly Requested by the User)
1. **No Unrequested Icons or Hand-Rolled SVGs:** Default to clean text labels, typography, and spacing. Add icons only when requested, importing from the project's installed icon library rather than writing raw inline `<svg>` paths.
2. **No Badge or Pill Spam:** Reserve badges/pills strictly for requested status indicators or interactive filters.
3. **No Eyebrow / Kicker Subtext:** Start directly with the heading; do not add tiny uppercase kickers above titles.
4. **No CSS Gradients or Box Shadows by Default:** Define hierarchy with whitespace, tonal surface contrast, and crisp `1px` borders; avoid unmotivated neon/purple AI gradients and heavy shadows.
5. **Zero Primitive Reinvention & `<=300` Lines per File:** Reuse `<dialog>`, `FormData`, CSS Grid/container queries, and existing project UI components first; split component files before exceeding 300 lines.

## Build & Audit Checklist
1. **Hierarchy & Aesthetic Presets:** Keep one clear primary action per screen and a `60-30-10` semantic token palette. When a distinct visual direction is requested (clean, sleek, bento, editorial, brutalism, shadcn, etc.), read `styles/<preset>/DESIGN.md` (indexed in `styles/index.json`) and `craft/` guides on disk.
2. **Full 5-State Coverage:** Handle **Empty**, **Loading**, **Error** (actionable recovery), **Success**, and **Partial / Long-Text Overflow** states explicitly.
3. **Accessibility Floor (WCAG 2.2 AA):** Semantic landmarks/buttons, visible `:focus-visible` outlines, `4.5:1` normal text contrast (`3:1` large text/UI controls), explicit `<label>` + `aria-invalid` error wiring, `44x44px` primary touch targets, full keyboard navigation, and `prefers-reduced-motion`.
4. **Live Verification:** Pass `typecheck / lint / build`, and verify rendered layout + interactive states in a live browser (see `../engineering/references/browser-use.md`) when available.

## Reference Playbooks (Read On Demand)
| Task / Trigger | Reference Guide |
| :--- | :--- |
| Native Figma Design, FigJam, Slides inspection, canvas edits, or code handoff | [`references/figma-use.md`](references/figma-use.md) (+ `references/figma/*.md`) |
| Rapid throwaway HTML/UI or state-logic prototypes to compare 2-3 directions fast | [`references/prototype.md`](references/prototype.md) |
| Deep accessibility, form validation, typography, RTL, motion, or copywriting craft | `craft/*.md` |
| 68 curated aesthetic systems (`clean`, `sleek`, `bento`, `editorial`, `brutalism`, etc.) | `styles/<preset>/DESIGN.md` (`styles/index.json`) |
