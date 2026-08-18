---
name: test-driven-development
description: Use when behavior changes, a bug fix, a shared or public contract changes, or meaningful regression risk makes a repeatable test valuable.
---

# Risk-Aware Test-Driven Development

Test-first development is a tool for discovering and protecting behavior. Use the full RED-GREEN-REFACTOR loop when the change can regress behavior; do not manufacture a failing test for work that has no behavior contract.

## Full loop

For medium or high-risk behavior changes:

1. Write one focused test for the desired behavior or bug reproduction.
2. Run it and confirm it fails for the expected reason.
3. Implement the smallest change that makes it pass.
4. Run the focused test and the affected suite.
5. Refactor only while the tests stay green.

Prefer real behavior over mocks. Keep each test focused on one observable outcome.

## Valid lightweight exceptions

Skip the test-first gate for pure documentation, configuration that does not change runtime semantics, generated output whose source and contract are unchanged, mechanical renames with no contract impact, formatting, or throwaway prototypes. For these, use the narrowest useful check: schema validation, typecheck, formatter, generator diff, or an affected test.

If a supposedly mechanical change, configuration edit, or generated artifact alters behavior, a public/shared contract, or a regression-prone path, reclassify it and use the full loop. Configuration that changes security, permissions, billing, data integrity, retries, timeouts, or other runtime semantics is not a lightweight exception and needs a contract or integration test; manual checking alone is not a substitute. If a bug cannot be reproduced yet, use `systematic-debugging` to gather evidence and create a failing test or executable reproduction before choosing the fix.

## Common mistakes

- Writing a test that passes before the change and calling it RED.
- Testing an implementation detail instead of an observable contract.
- Adding a large test suite when one regression test would establish the behavior.
- Treating a missing test harness as proof that the change is low risk; use an explicit manual or integration check and record the gap.
