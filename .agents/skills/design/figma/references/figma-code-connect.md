# Map published Figma components to code

1. Resolve the file, selected components, and source repository. Confirm the component library is published and mapping tools are exposed. Read component keys, properties, and variants, then identify the matching exported code components.
2. Compare supported props, defaults, nested slots, and variants. Propose a mapping with file locations and flag ambiguous matches. Keep existing mappings unless an update is in scope.
3. Apply approved mappings with the integration's advertised Code Connect operation. For repository templates, follow existing project conventions and run its Code Connect validation or dry-run command when available. Publishing or modifying a shared mapping requires its own authorization.
4. Read back each mapping and verify the Figma component opens the intended code example. List unresolved variants and any unverified mappings.

Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-code-connect/SKILL.md)
