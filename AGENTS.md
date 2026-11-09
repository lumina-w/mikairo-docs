# AGENTS.md

Rules for any coding or writing agent that edits `kairo-docs`. `CLAUDE.md`
holds the same rules for Claude Code with its specific sections; if the two
ever differ, `CLAUDE.md` wins and this file is fixed in the same change.

## Scope of this repository

Canonical documentation of Kairo (provisional name, Lúmina W). No application
code, now or later. The code repositories (`kairo-back`, `kairo-front`,
`kairo-page`) link here for everything product-wide.

## Before any change

- Read `docs/VARIABLES.md`, `docs/product/mvp-scope.md`,
  `docs/product/business-rules.md`, `docs/ROADMAP.md` and the latest file in
  `docs/checkpoints/`.
- Read every document the one you change links to. Entity, rule and phase
  names must stay identical in all of them.

## Rules

1. MVP only. Non-MVP ideas go to `docs/ROADMAP.md` and nowhere else. Nothing
   from Phase 2 starts until every MVP item is complete.
2. Everything committed is in English. No em dashes, no emojis.
3. Security first: every feature names its data sensitivity and its access
   rule; security and privacy documents are checked against the threat model.
4. No code, no executable configuration, no secrets, no real values. The
   OpenAPI file is a design document.
5. Nothing copied from TerraCore. Its structure is the reference; its content
   is out of bounds.
6. Conventional Commits with a mandatory scope, in English, at most 72
   characters: `docs(docs): ...` for documentation, `chore(config): ...` for
   repository configuration. Branches `<type>/<short-kebab-case-description>`
   cut from `dev`, one branch and one PR per task, PR into `dev`. Full flow in
   `.claude/shared-git-flow.md`.
7. Dates are `DD-MM-YYYY`. A new checkpoint is a new file in
   `docs/checkpoints/`; past checkpoints and past ADRs are never edited.
8. An architecture or stack decision gets a new numbered ADR in `docs/adr/`.
9. Never push to `dev`, `stg` or `main`, never merge, never force push.

## When to ask instead of assuming

- The change touches the MVP boundary (adds, removes or reinterprets a scope
  item).
- A business rule in `docs/product/business-rules.md` has to change.
- A value in `docs/VARIABLES.md` would be filled in.
- Two documents contradict each other and the correct one is not obvious.

Ask once, with the specific doubt, in the format:

```
BLOCKED: <task>
REASON: <what is missing or ambiguous>
NEED: <the decision or data required>
```

## Done criteria

- English only, consistent names, every internal link resolves, Mermaid
  renders, `docs/api/openapi.yaml` is valid YAML.
- `CHANGELOG.md` has an entry under "Unreleased" when the change is visible to
  readers of the documentation.
- `.claude/CHECKPOINT.md` reflects the new state (overwrite, never append).
