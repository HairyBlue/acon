---
name: design-app-workflow
description: "Review, edit, verify, and hand off designs in the requested app using its authorized integration."
---

# Design App Workflow

1. Confirm the requested app, file or canvas, target audience, main task, and deliverable. Use the app's authorized integration first. Check which operations it exposes for this file, including structured reads, native edits, and rendering or export. Load the app's own guidance for those operations. When access is missing, name the exact blocker and use supplied evidence for any review it supports.
2. Inspect the target and surrounding screens. Identify reusable components, tokens, layout constraints, and states. Ground findings in specific screens and states, rank them by user impact, and propose a concrete fix for each. Apply the design suite's craft guidance for accessibility, responsive layout, interaction states, and copy.
3. For authorized edits, confirm the destination and scope. Reuse the app's native editable components, tokens, and layout primitives where supported. Keep alternatives in a draft area when one is available.
4. Read back the edited artifact and inspect its rendered view at relevant sizes and states when supported. Report any missing verification. For Frontend, provide artifact links, component and state specifications, responsive behavior, accessibility expectations, and testable acceptance criteria.
