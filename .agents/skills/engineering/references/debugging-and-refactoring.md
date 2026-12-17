# Root-Cause Bug Diagnosis & Two-Hats Safe Refactoring

## 1. Bug Diagnosis Loop
1. **Fast Path vs. Evidence Loop:** Fix obvious compiler/type/import typos directly. For elusive, flaky, or state/timing bugs, gather concrete runtime evidence first (exact stack trace, failing payload, logs, recent `git diff`, or live `browser-use` console/network check) before patching code.
2. **Trace & Prove Root Cause:** Trace actual data flow from input source to failure point. State the verified root cause (not a symptom guard that masks corrupt data), check sibling call sites for the same bug, and apply the smallest root fix.
3. **Two-Strike Calm Reset:** If 2 consecutive fix attempts fail on the same symptom, **stop patching**. List what was tried, which assumption was falsified, and capture one fresh runtime observation before making edit #3.

## 2. Two-Hats Behavior-Preserving Refactoring
1. **Two-Hats Rule (Kent Beck / Martin Fowler):** Never mix behavior changes/new features with structural refactoring in the same step. Confirm a clean passing baseline (`build / typecheck / lint`, plus existing tests) before and after refactoring.
2. **High-Leverage Moves:**
   - Replace deep nested `if/else` pyramids with early guard clauses.
   - Delete dead code, unused exports, and commented-out blocks.
   - Inline pointless 1-line pass-through wrappers; extract functions/modules only when `3+` call sites share real logic or a file exceeds `300 lines`.
   - Use **Strangler Fig** when replacing tangled legacy subsystems incrementally behind an existing seam.
3. **Preserve Contracts:** Keep exported signatures, HTTP payloads, DB columns, and error codes identical unless the user explicitly requested a breaking change. Consult [`fowler-smells.md`](fowler-smells.md) for smell-to-remedy mappings.
