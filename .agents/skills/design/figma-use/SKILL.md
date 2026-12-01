---
name: figma-use
description: "Inspect and edit Figma files, create editable designs, and prepare handoffs across Figma Design, FigJam, and Slides."
---

# Figma Use

Load this skill when the task requires native Figma evidence, a native artifact, or Figma-specific handoff. Use [design-app-workflow](../design-app-workflow/SKILL.md) for shared design and handoff guidance. For supplied screenshots alone, use the review skill that fits the task.

Use the connected Figma integration first. Resolve the file key and target page or node from the Figma link or current selection. For review, inspect the node's structure and rendered frame using the available design context and screenshot tools. Check component instances, variables, and Auto Layout before deciding what to change.

Before authorized canvas writes, confirm the file and edit access. Before any `use_figma` read or write, load [the local Plugin API workflow](references/plugin-api.md) and add the local [FigJam](references/figma-use-figjam.md) or [Slides](references/figma-use-slides.md) guidance for that editor. Use the active tool schema for exact parameters. For visible edits in Figma Design, also read [screen assembly](references/figma-generate-design.md). For reusable library assets, also read [library construction](references/figma-generate-library.md). Read both references when the task includes both kinds of edits. If the schema exposes `skillNames`, use the values documented by that tool. `figma-use` is the local skill ID. Reuse library assets and verify the result by reading the changed nodes and rendering the affected frames where supported.

## Local Figma workflows

| Task | Local reference |
| --- | --- |
| Write editable nodes, components, variables, or Auto Layout in Figma Design | [Plugin API](references/plugin-api.md) |
| Write native FigJam board content | [figma-use-figjam](references/figma-use-figjam.md) |
| Edit native Figma Slides content | [figma-use-slides](references/figma-use-slides.md) |
| Translate between Figma Design and SwiftUI | [figma-swiftui](references/figma-swiftui.md) |
| Map published Figma components to code | [figma-code-connect](references/figma-code-connect.md) |
| Create a new draft Design file, FigJam board, or Slides deck | [figma-create-new-file](references/figma-create-new-file.md) |
| Create an editable diagram in FigJam | [figma-generate-diagram](references/figma-generate-diagram.md) |
| Bring an existing code project into Figma Design or Figma Make | [figma-code-workflows](references/figma-code-workflows.md) |
| Read or update project requirements and decisions in Figma Specs | [figma-spec](references/figma-spec.md) |
| Build or sync a design system library from code (example) | [figma-generate-library](references/figma-generate-library.md) |
| Assemble a full screen in Figma from a design system (example) | [figma-generate-design](references/figma-generate-design.md) |
| Document component anatomy, deliver a handoff, or place a usability guide on the canvas | [Native documentation](references/component-handoff.md) |
| Create an editable responsive variant | [Responsive frames](references/desktop-to-mobile.md) |
| Prototype a token and component system in Figma | [Editable system samples](references/design-system-gen.md) |
| Audit or correct native spacing and bindings | [Auto Layout spacing audit](references/spacing-audit.md) |
