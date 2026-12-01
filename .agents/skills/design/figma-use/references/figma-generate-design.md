# Assemble a full screen in Figma from a design system

1. Resolve the target frame, approved sizes, source brief or running view, and affected states. Read the [local Plugin API workflow](plugin-api.md) before canvas changes. Inspect the surrounding layout, existing instances, and available library assets.
2. Map screen regions to reusable components and tokens. Set up the wrapper frame and constraints using native Auto Layout where appropriate. Add sections in small batches, importing real components instead of recreating them when available.
3. Preview each batch. Compare layout, text wrapping, sizing, and spacing to the source. Where authorized, use the screenshot or capture tool as a visual reference for a running application. Keep the delivered frame editable.
4. Render the completed screen at representative widths and read back the native node IDs. Check component bindings, long content, accessibility annotations, and scoped states. Return direct frame links and the unresolved visual differences.

Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-generate-design/SKILL.md)
