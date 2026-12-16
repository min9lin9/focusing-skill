# Contributing

Thanks for helping. This is a prompt skill, not a code library, so the most useful
contributions are:

- A new synthetic case in `checks.md` - one table row: the input conversation and the
  pass condition, written as what the user can do next.
- A translation of the skill or README. Open an issue first so we don't duplicate work.
- A bug report where the skill broke its own rules. Quote the conversation and redact
  anything personal.

## Ground rules

- Keep `focusing/SKILL.md` host-agnostic: no tool calls, no host-specific syntax.
- Every behavior change needs a `checks.md` row that would have caught it.
- English is canonical. Translations go in `*.ko.md` files or `focusing/references/`.
- CI checks links and Markdown style; run `npx lychee .` locally if you can.

## Pull requests

1. Fork the repo and branch from `main`.
2. Keep the change small and explain why in the PR body.
3. Fill in the PR template.

We don't accept agent-written PRs that fix an issue somebody else filed unless a
maintainer asked for one. Add your report to the existing issue instead.
