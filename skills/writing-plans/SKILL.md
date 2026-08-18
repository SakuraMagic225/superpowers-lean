---
name: writing-plans
description: Use when a change spans multiple files or steps, crosses components, needs migration or rollback planning, or is likely to take more than a short focused edit.
---

# Risk-Aware Implementation Plans

Plans should reduce coordination risk. Match their size to the work instead of turning every edit into a project document.

## Choose a depth

- **Low risk:** Use an inline checklist: target, change, and one verification command. Do not create a separate plan file.
- **Medium risk:** For two or more files or a user-visible behavior change, list the goal, files, ordered steps, affected tests, and open risks in a short plan.
- **High risk:** For migrations, rollback-sensitive work, security, public APIs, cross-component changes, or work likely to exceed 30 minutes, write a detailed plan with boundaries, dependencies, rollout/rollback, checkpoints, and explicit verification.

## Plan format

Keep the plan actionable:

1. Goal and non-goals.
2. Exact files or components and their responsibilities.
3. Ordered implementation steps and decision points.
4. Tests and verification commands at the affected scope.
5. Rollback or recovery notes when the change is hard to reverse.

Do not invent speculative file paths or split a short edit into artificial tasks. If requirements are still ambiguous, use `brainstorming` first.

## Completion check

Before executing a medium or high-risk plan, confirm that every requirement maps to a step and that each step has a concrete verification. High-risk plans also require explicit approval from the responsible person before implementation or execution, whether that approval comes from `brainstorming` or a standalone review. Stop and revise the plan when a dependency, rollback path, approval, or success criterion is missing.
