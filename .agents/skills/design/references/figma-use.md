# Figma Design, FigJam & Slides Workflow (`figma-use`)

## Process
1. **Inspect via Connected Figma Integration First:** Parse the file key and target node ID (`12-34` -> `12:34`) from the Figma URL or selection. Inspect node tree, component instances, variables/tokens, Auto Layout settings, and rendered screenshots before proposing edits.
2. **Load Matching Editor Guide from `references/figma/`:**
   - Canvas writes & Plugin API: [`figma/plugin-api.md`](figma/plugin-api.md)
   - Screen & library generation: [`figma/figma-generate-design.md`](figma/figma-generate-design.md), [`figma/figma-generate-library.md`](figma/figma-generate-library.md), [`figma/design-system-gen.md`](figma/design-system-gen.md)
   - FigJam & Slides: [`figma/figma-use-figjam.md`](figma/figma-use-figjam.md), [`figma/figma-generate-diagram.md`](figma/figma-generate-diagram.md), [`figma/figma-use-slides.md`](figma/figma-use-slides.md)
   - Developer handoff, Code Connect, SwiftUI & spacing audit: [`figma/component-handoff.md`](figma/component-handoff.md), [`figma/figma-code-connect.md`](figma/figma-code-connect.md), [`figma/figma-spec.md`](figma/figma-spec.md), [`figma/spacing-audit.md`](figma/spacing-audit.md), [`figma/desktop-to-mobile.md`](figma/desktop-to-mobile.md), [`figma/figma-swiftui.md`](figma/figma-swiftui.md)
3. **App-Like Semantic Layer Tree & Native Tokens:** Structure Auto Layout frames like semantic DOM landmarks (`Screen -> App -> header, main, footer`) with meaningful layer names (never `Frame 42`), reusing published components and variables.
4. **Read-Back Verification & Guardrails:** Read back modified nodes and render affected frames to verify spacing, fonts, and clipping. Use a draft page/section for explorations and never overwrite shared production libraries without explicit user confirmation.
