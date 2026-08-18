---
name: systematic-debugging
description: Use when tests, builds, runtime behavior, performance, or integrations fail unexpectedly and the root cause is unclear, repeated, or spread across components.
---

# Risk-Aware Systematic Debugging

Do not patch symptoms blindly. Gather enough evidence to name a plausible root cause, then test that cause. The amount of investigation should match uncertainty and blast radius.

## Quick path

Use for a single-component, low-blast-radius failure that is reproducible and points clearly to one location:

1. Capture the exact error and a minimal reproduction.
2. Inspect the relevant code, recent diff, and inputs.
3. State one root-cause hypothesis.
4. Run one targeted check that could disprove it.
5. When behavior can regress, write and run a focused failing regression test before fixing the cause. Then verify the original failure and the affected scope.

## Full path

Use when the failure is intermittent, spans components, affects production, involves performance or data integrity, or survives a first fix:

1. Build a timeline from logs, traces, inputs, environment, and recent changes.
2. Reproduce or narrow the failure without changing production behavior.
3. Trace the relevant data and control flow across boundaries.
4. Compare a known-good case with the failing case.
5. Form competing hypotheses and test them one at a time.
6. Add a regression test or executable reproduction before implementing the fix.
7. Verify the fix at the affected integration and operational scope.

## Stop conditions

- A plausible fix is not evidence of a root cause.
- Repeated failures or a second failed fix mean the investigation should escalate to the full path.
- If no root cause can be established, report the evidence and uncertainty instead of claiming the issue is fixed.
