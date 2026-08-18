# Superpowers Lean

Superpowers Lean is a community derivative of [obra/superpowers](https://github.com/obra/superpowers). It keeps the useful engineering principles, but makes process depth depend on risk instead of applying every ceremony to every task.

This is not the official Superpowers plugin and is not endorsed by its authors.

## Risk modes

- **Low risk:** documentation, configuration, generated output, mechanical renames, or a precise one-file edit. Inspect the relevant context, make the change, and run a targeted check.
- **Medium risk:** a behavior change limited to a small area or a change touching a few files. Use a short design or plan, a focused test when behavior changes, and affected-scope verification.
- **High risk:** security, permissions, payments, migrations, public API changes, irreversible behavior, cross-component changes, or unclear production failures. Use the full design, planning, testing, debugging, and verification flow.

When risk is unclear, start with a short inspection and escalate only when scope, ambiguity, or blast radius warrants it.

## Included skills

- `brainstorming` - choose the smallest useful design checkpoint.
- `writing-plans` - plan multi-file or high-risk work without planning one-line edits.
- `test-driven-development` - use test-first development when behavior or regression risk justifies it.
- `systematic-debugging` - investigate root cause with a quick path for obvious local failures and a full path for unclear or distributed failures.
- `verification-before-completion` - always collect fresh evidence, with verification depth matched to risk.

## Design choices

The original project uses MIT licensing. This derivative preserves the copyright and license notice. The five skill names are retained so the concepts remain familiar, but their descriptions and hard gates are intentionally risk-aware.

## License

MIT. See `LICENSE` and `NOTICE`.
