# Variables

Single place for the values that are not final yet. Every other document in the
four Kairo repositories uses the variable names below instead of hardcoding a
value, so a decision changes one line here and nothing else.

Last updated: 09-11-2026

| Variable | Current value | Status | Notes |
|---|---|---|---|
| `PRODUCT_NAME` | Kairo | Provisional | Working name. Where documentation needs the product name in prose it writes "Kairo"; the final name must be swappable from one place (see below). |
| `PRODUCT_SLUG` | `kairo` | Provisional | Used in repository names, package names, Docker service names and URLs. Changes together with `PRODUCT_NAME`. |
| `COMPANY_NAME` | Lúmina W | Final | Owner of the product. The legal entity name used in `LICENSE` is "Lúmina W S.A.S". |
| `PRODUCT_DOMAIN` | TBD | Open | No domain has been chosen or bought. Documentation writes `PRODUCT_DOMAIN` where the domain would go. |
| `SUPPORT_EMAIL` | TBD | Open | Mailbox for support and privacy requests. Until it exists, security reports use the channel in `SECURITY.md`. |
| `GITHUB_ORG` | `lumina-w` | Final | GitHub organization that holds the TerraCore repositories and the four Kairo repositories. |
| `DOCS_REPO` | `kairo-docs` | Final | Canonical documentation repository. The other three repositories link here. |

## Repositories

| Role | Repository | Convention source |
|---|---|---|
| Backend (Django API) | `GITHUB_ORG/kairo-back` | Same suffix as `terracore-back` |
| Frontend (React PWA) | `GITHUB_ORG/kairo-front` | Same suffix as `terracore-front` |
| Landing (Astro site) | `GITHUB_ORG/kairo-page` | Same suffix as `terracore-page` |
| Documentation | `GITHUB_ORG/kairo-docs` | Same suffix as `terracore-docs` |

## The product name is provisional

"Kairo" is a working name and may change before launch. Rules so the rename is
cheap:

- Documentation writes "Kairo" in prose and `PRODUCT_NAME` / `PRODUCT_SLUG`
  where a value is meant to be substituted (environment variables, URLs,
  package names).
- When application code exists, the name must come from a single setting
  named `APP_NAME` (backend setting read from the environment, frontend build
  variable, landing site constant). No component, template, email or test
  hardcodes the string "Kairo".
- Repository names follow `PRODUCT_SLUG`. Renaming repositories is a GitHub
  operation with redirects; the documentation only needs this table updated.

## Open values that block the build phase

The checkpoint of 09-11-2026 (`docs/checkpoints/09-11-2026.md`) lists these as
open decisions:

- Final product name (`PRODUCT_NAME`, `PRODUCT_SLUG`).
- Domain (`PRODUCT_DOMAIN`) and support mailbox (`SUPPORT_EMAIL`).
- Gamification parameters: coins per completed period and the streak freeze
  price. Documented as configurable parameters `COINS_PER_*` and
  `STREAK_FREEZE_COST` in `docs/product/business-rules.md`.
