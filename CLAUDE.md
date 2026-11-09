# CLAUDE.md

Guidance for Claude Code when working in `kairo-docs`, the canonical
documentation repository of Kairo by Lúmina W.
`AGENTS.md` carries the same rules for any other agent; the two files never
contradict each other, and this file wins over `~/.claude/CLAUDE.md` where they
overlap.

## What this repository is

- The single source of truth for the product scope, architecture, data model,
  API design, security, privacy, deployment, quality, roadmap, checkpoints and
  ADRs of Kairo. The code repositories (`kairo-back`, `kairo-front`,
  `kairo-page`) link here and never duplicate these documents.
- Documentation only. There is no application code anywhere in Kairo yet
  (status: documentation phase), and this repository will never hold any.

## Read before acting

1. `docs/VARIABLES.md`: product-wide values and the `APP_NAME` rule.
2. `docs/product/mvp-scope.md` and `docs/product/business-rules.md`: the scope
   boundary and the rules every other document must agree with.
3. `docs/ROADMAP.md`: what is MVP and what is not.
4. `docs/checkpoints/` (latest file) and `.claude/CHECKPOINT.md`: current state.
5. The document you are about to change, and every document it links to, so
   names of entities, rules and phases stay identical across files.

## Rules

- **MVP only.** Anything outside `docs/product/mvp-scope.md` is documented in
  `docs/ROADMAP.md` (Phase 2, Phase 3+ or Backlog of ideas) and nowhere else.
  No Phase 2 work starts until every MVP item is complete.
- **English only** for everything committed. Product copy is bilingual (es, en)
  by design, but this repository documents it in English.
- **Security first.** Every feature description names its data sensitivity,
  authentication and authorization rule. Changes to security or privacy
  documents are reviewed against `docs/security/threat-model.md`.
- **Consistency across repositories.** Entity names (`Habit`, `HabitLog`,
  `FocusSession`, ...), rule names and phase names are the ones in
  `docs/product/glossary.md` and `docs/data-model/erd.md`. A rename happens in
  every file in the same change.
- **No code.** No endpoints, models, migrations, components, styles or
  executable configuration. `docs/api/openapi.yaml` is a design document, not a
  served specification.
- **No secrets or real configuration values.** Variable names and descriptions
  only. No hostnames, IPs, keys or account identifiers.
- **Nothing from TerraCore.** Its structure is the reference for layout and
  tooling; its content, data and internals never appear here.
- **No em dashes** anywhere, and no emojis.
- **Dates** in file names and headers use `DD-MM-YYYY`, numbers only.
- **Conventional Commits** with a mandatory scope (see Shared git flow). Docs
  changes use `docs(docs): ...`; repo configuration uses `chore(config): ...`.
- **Decisions** that change the architecture or the stack get a new ADR in
  `docs/adr/` (next number, never edit a past ADR except to mark it
  superseded).
- **Checkpoints** are dated files in `docs/checkpoints/DD-MM-YYYY.md`, one per
  date, never edited after the day they describe. `.claude/CHECKPOINT.md` is
  the short living state the `/checkpoint` command overwrites.

## Commands

There is no toolchain in this repository yet. Future commands, placeholders
until a docs site or linters exist:

| What | Command (future) |
|---|---|
| Markdown lint | `TBD` |
| Mermaid render check | `TBD` |
| OpenAPI lint | `TBD` (an OpenAPI 3.1 linter against `docs/api/openapi.yaml`) |
| Link check | `TBD` |

Until then, "done" for a documentation change means: the text is in English,
every internal link resolves, Mermaid blocks render, the OpenAPI document is
valid YAML, and no other document contradicts the change.

## Working here

**Allowed without asking:** reading any file, `git status`, `git log`,
`git diff`, `git branch -a`.

**Never do:** push to `dev`, `stg` or `main`; merge anything; commit secrets or
real configuration values; copy TerraCore content; document or plan Phase 2
work outside `docs/ROADMAP.md`; create application code.

## Git

### Shared git flow

<!-- shared-git-flow:start -->

@.claude/shared-git-flow.md

<!-- shared-git-flow:end -->

`.commitlintrc.json` extends `@lumina-w/dev-standards/commitlint` and the
shared flow callers of `lumina-w/agents` live in `.github/workflows/`,
byte-identical to the other Lúmina W repos. Local hooks: run
`bash <path to dev-standards>/setup.sh` once per clone. GitHub settings that
are still pending: `CONTRIBUTING.md`.
