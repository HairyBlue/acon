# Interaction contract

For a flow that depends on application data or permissions, link the design states to the actual implementation contract. Record the trigger, observable outcome, and recovery for each applicable case. Mark unresolved behavior before treating a handoff as ready.

- **Designer owns visible state and recovery.** Define what users see and can do while waiting, on success, with no data, on invalid input, when access is denied, and when an operation fails. Specify message placement, focus and announcements, retained input, and which recovery action should be available. Apply [state coverage](../../craft/state-coverage.md).
- **Backend owns actual validation, permissions, and responses.** Provide the enforced rules and permission conditions, successful and empty response shapes, and stable statuses or codes with field paths where applicable. State whether an operation can have partially succeeded, whether retry is safe, and which details the client may expose. For forms, use the [schema contract](../../craft/form-validation.md#schema-as-cross-stack-truth).
- **Frontend owns the mapping and verification.** Map the actual statuses, fields, and request lifecycle to the specified states. Exercise success, empty, field and form errors, denied access, and retry or rollback wherever applicable. Verify that entered values, keyboard focus, and assistive announcements follow the design. Report any response or state that could not be exercised.

Use the project's contract and fixtures as evidence. A generic error state should give users a truthful next action when a response is unexpected.
