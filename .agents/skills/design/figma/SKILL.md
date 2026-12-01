---
name: figma
description: "Inspect and edit Figma files, create editable designs, and prepare handoffs across Figma Design, FigJam, and Slides."
---

# Figma Design

Use this skill for Figma file access, native inspection and edits, and Figma-specific handoff. Use the general design skill for the design judgment. For a broad critique, use `better-interface` and follow the read steps below if you need evidence from Figma. For requested edits, also use the relevant Figma edit reference.

Use the connected Figma integration first. Resolve the file key and target page or node from the Figma link or current selection. For review, inspect the node's structure and rendered frame using the available design context and screenshot tools. Check component instances, variables, and Auto Layout before deciding what to change.

Before authorized canvas writes, confirm the file and edit access. Before any `use_figma` read or write, load [the local Plugin API workflow](references/figma-use.md) and add the local [FigJam](references/figma-use-figjam.md) or [Slides](references/figma-use-slides.md) guidance for that editor. Use the active tool schema for exact parameters. For visible edits in Figma Design, also read [screen assembly](references/figma-generate-design.md). For reusable library assets, also read [library construction](references/figma-generate-library.md). Read both references when the task includes both kinds of edits. Follow the tool's documented `skillNames` convention when available. Reuse library assets and verify the result by reading the changed nodes and rendering the affected frames where supported.

## Local Figma workflows

| Task | Local reference |
| --- | --- |
| Write editable nodes, components, variables, or Auto Layout in Figma Design | [figma-use](references/figma-use.md) |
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

## Community design workflows

Use these references as workflow examples while working in Figma. Keep shared review criteria in the general design suite, including `better-interface` for broad audits and `find-animation-opportunities` for motion discovery.

- [superfuture-design-review](references/superfuture-design-review.md) for severity-ranked critique.
- [desktop-to-mobile](references/desktop-to-mobile.md) for responsive adaptation.
- [senior-uiux-product-designer](references/senior-uiux-product-designer.md) for broad product design review.
- [usability-test-guide](references/usability-test-guide.md) for usability test planning.
- [design-system-gen](references/design-system-gen.md) for design-system exploration.
- [anti-ui-slop](references/anti-ui-slop.md) for interface craft and originality.
- [create-anatomy](references/create-anatomy.md) for component anatomy documentation.
- [spacing-audit](references/spacing-audit.md) for spacing and token review.
- [component-handoff](references/component-handoff.md) for component handoff.
- [balise-ux-writing](references/balise-ux-writing.md) for interface copy.

The [Community source index](references/community-sources.md) records attribution and review coverage.
