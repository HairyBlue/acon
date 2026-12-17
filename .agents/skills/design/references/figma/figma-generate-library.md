# Build or sync a design system library from code

1. Inspect the source implementation, tokens, current shared libraries, and destination file. Use the [local Plugin API workflow](plugin-api.md). Record which foundations or component families are in scope and whether each asset can be reused.
2. Build or map foundations first. List token names, types, modes, and aliases, then bind real variables and styles in the components. Preserve established naming and avoid duplicate collections. Create the smallest representative component before expanding to related variants.
3. Validate default and applicable interactive, empty, error, or loading states. Test responsive resizing, long labels, text styles, and library token mode changes. Preserve links when updating existing instances or include a migration note.
4. Render a component specimen and read back the variable bindings and variant properties. Return component links and remaining work. Publish only with authorization.

Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-generate-library/SKILL.md)
