# Opt-In Test-Driven Development (Vertical Slices)

> **Activation Rule:** Activate **only** when the user explicitly requests TDD or new automated tests, or when updating an existing test for an intentional behavior change. Never add unrequested test suites on routine tasks.

## 1. Vertical-Slice Red -> Green -> Refactor
Write **one test -> one minimal implementation -> refactor** per behavior slice (never write 15 failing tests up front):
1. **RED:** Write one behavior-focused test through the module's public interface asserting an observable outcome (not internal private helper calls). Run it and confirm it fails for the expected reason.
2. **GREEN:** Write the minimum production code needed to make that test pass without breaking existing checks.
3. **REFACTOR:** Clean up duplication behind the public interface while all tests stay green.

## 2. Boundary-Only Mocking Discipline
- **Test Through Deep Public Interfaces:** Exercise real domain logic, parsers, validators, and in-memory adapters together so refactoring internals never breaks tests.
- **Mock Only True External Boundaries:** Stub third-party HTTP APIs, payment gateways, email/SMS senders, wall-clock time, or randomness at clean seams. Avoid mocking your own internal modules or chaining brittle ORM mock calls.
