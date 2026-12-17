# Rapid UI & Logic Prototyping

## Use When
Visual feel, layout density, or state flow is ambiguous and comparing 2 to 3 quick throwaway prototypes beats debating in prose.

## Rules
1. **Isolate Throwaway Code:** Build prototypes in a clearly labeled scratch HTML file or temporary preview route so experimental code never pollutes production modules.
2. **Compare Distinct Directions:** Vary layout structure, density, or interaction flow meaningfully across 2 to 3 options (not trivial color swaps) using realistic sample data and all 5 UI states.
3. **Promote Cleanly:** Once the user picks a direction, implement production code cleanly against real project primitives and delete temporary scratch files (with confirmation if tracked).
