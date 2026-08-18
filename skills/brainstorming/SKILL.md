---
name: brainstorming
description: Use when a new feature, ambiguous requirement, cross-module change, irreversible behavior, or multiple plausible designs needs clarification before implementation.
---

# Risk-Aware Brainstorming

Use the smallest design checkpoint that makes the work safe. The purpose is to remove ambiguity and expose meaningful trade-offs, not to create paperwork.

## Choose a depth

- **Low risk:** Documentation, configuration with no runtime semantic change, generated output, mechanical renames, or a precise one-file edit with no behavior change. Generated output and renames count as low risk only when their source, public contract, and user-visible behavior stay unchanged. Do not run a design workflow. State the assumption in one sentence and proceed.
- **Medium risk:** A local behavior change or a change touching a few files with a clear request. Write a 3-5 line design covering behavior, affected area, and verification. Ask only the unresolved question.
- **High risk:** Security, permissions, payments, migrations, public APIs, irreversible behavior, cross-component changes, or unclear requirements. Inspect project context, clarify constraints, compare real alternatives, and get approval before implementation.

## Process

1. Classify risk using ambiguity, blast radius, reversibility, and user visibility.
2. For medium or high risk, inspect the relevant code and tests before proposing a design.
3. Ask only questions whose answers could change the implementation. If a key answer is still unknown, treat the task as high risk rather than guessing.
4. Present alternatives only when there are genuinely different trade-offs.
5. Record the decision in the project's normal design location for high-risk work.

## Common mistakes

- Treating a typo, config edit, or mechanical rename as a product design problem.
- Asking questions whose answers cannot change the implementation.
- Writing a large specification when a short decision record is enough.

When the task becomes multi-step, use `writing-plans` at the depth selected by the same risk assessment.
