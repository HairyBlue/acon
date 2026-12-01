# Translate between Figma Design and SwiftUI

1. Determine the requested direction. Fetch the selected Figma frame, component states, and screenshots or inspect the requested SwiftUI views and their reusable components.
2. For design to code, map navigation, lists, toolbars, and controls to existing or native SwiftUI patterns. Preserve dynamic type, semantic colors, SF Symbol names, accessibility labels, and state. Verify in Xcode or using the project's build and preview where available.
3. For code to canvas, use the [local Plugin API workflow](plugin-api.md) and [screen assembly](figma-generate-design.md). Map existing SwiftUI primitives and theme values to the library, create editable states, and render at the target device width.
4. Document differences that require an interaction or accessibility behavior that the canvas cannot verify.

Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-swiftui/SKILL.md)
