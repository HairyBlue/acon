# Create an editable diagram in FigJam

1. Extract the actors, steps, edge directions, decisions, and failure paths. Choose a supported diagram form from the live `generate_diagram` schema. For a flow, put outcomes on labeled edges. For a sequence, model the actual message order. For an entity diagram, state cardinalities.
2. Prepare only the syntax the integration accepts. For example, a small Mermaid flow can use `flowchart LR` with `A[Start] --> B{Ready?}` and labeled `Yes` and `No` branches. Check that IDs are unique and every referenced ID is defined.
3. Generate and inspect the result at the requested FigJam destination. If the tool cannot add it to an existing board, use the [native FigJam workflow](figma-use-figjam.md) when authorized.
4. Check that arrows, branches, and labels match the brief, then return the verified board and diagram link.

Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-generate-diagram/SKILL.md)
