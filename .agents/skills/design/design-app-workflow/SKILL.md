---
name: design-app-workflow
description: "Design, verify, and hand off product flows across apps. Use for responsive layouts, component specifications, and interaction contracts with Frontend and Backend."
---

# Design App Workflow

1. Confirm the audience, main task, target surface, and deliverable. Inspect surrounding screens for existing components, tokens, layout constraints, and states. Ground findings in specific screens, rank them by user impact, and propose a concrete fix for each.
2. For work on a native artifact, use the requested app's authorized integration first. Load the app's guidance for the needed operations and discover its structured read, editable write, and render or export capabilities. If access is missing, name the exact blocker and use supplied evidence for the review it supports.
3. For authorized edits, confirm the destination and scope. Reuse native editable components, tokens, and layout primitives. Use a draft area for alternatives when available. Read back the edited artifact and inspect its rendering at relevant sizes and states. Report any verification gaps.
4. Hand off the artifact link, component and state specifications, responsive behavior, accessibility expectations, and observable acceptance criteria. Use the [interaction contract](references/interaction-contract.md) for validation, permissions, response states, and recovery.

Use [layout and components](references/layout-and-components.md) for responsive adaptation, token and spacing audits, and component anatomy. Use [usability test planning](references/usability-test-guide.md) for a moderated test script. Apply [accessibility](../craft/accessibility-baseline.md), [state coverage](../craft/state-coverage.md), and [copywriting](../craft/copywriting.md) guidance where applicable. The [Community source index](references/community-sources.md) records attribution and review coverage.
