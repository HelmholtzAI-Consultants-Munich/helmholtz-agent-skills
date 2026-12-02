---
name: test-debloat
description: Reviews and prunes bloated test suites by identifying phantom, trivial, redundant, and overly granular tests. Use when the user asks to prune, review, simplify, or improve a test suite.
---

# Test debloat

Thoroughly review the test suite and remove or consolidate bloat while preserving meaningful behavioral coverage.

Check for:
- **Phantom tests** — assertions that are always true, always false, or never exercise the behavior they claim to verify.
- **Useless tests** — tests checking trivial code, boilerplate, or language and framework guarantees that do not need testing.
- **Redundant tests** — tests duplicating coverage already provided elsewhere, or enumerating trivial parameter variations that add no failure modes.
- **Overly granular tests** — behavior that belongs in an integrated test but is unnecessarily split into narrow chunks coupled to implementation details.
- **Other typical test bloat** — excessive mocking that verifies mocks rather than behavior, brittle assertions, or dead fixtures and helpers.
