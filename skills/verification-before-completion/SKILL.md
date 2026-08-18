---
name: verification-before-completion
description: Use whenever a change is about to be reported complete, committed, merged, or handed off.
---

# Risk-Aware Verification

Before claiming completion, collect fresh evidence from the current change. "Verified" means the check matches the risk and scope; it does not mean running the largest possible command every time.

## Match verification to risk

- **Low risk:** Inspect the diff and run the narrowest useful check, such as formatting, Markdown lint, schema validation, typecheck, generator diff, or an affected test.
- **Medium risk:** Run the affected unit/integration tests plus the relevant typecheck or build. Inspect warnings and the final diff.
- **High risk:** First identify the repository or release baseline checks that apply. Run the full relevant suite and required integration, migration, security, compatibility, staging, or performance checks. Confirm rollback or recovery evidence where applicable.

## Verification gate

1. State what claim needs evidence and which command or check proves it.
2. Run that check after the current change.
3. Read the result, exit status, failures, and relevant warnings. Check the result against the repository or release baseline rather than silently narrowing the required scope.
4. Report the actual scope verified. If a required check could not run, say so explicitly and do not imply it passed.

## Common mistakes

- Reusing an old test result after changing the code.
- Calling a partial check a full-suite result.
- Reporting "done" when the change was not exercised at its real integration boundary.
- Running an unnecessarily broad suite for a trivial non-behavioral edit and mistaking cost for confidence.
