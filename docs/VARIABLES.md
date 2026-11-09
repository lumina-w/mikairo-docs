# Variables

Single place for product-wide values. Every other document in the four Kairo
repositories uses the variable names below instead of hardcoding a value, so a
decision changes one line here and nothing else.

Last updated: 09-11-2026

## Product and company

| Variable | Value | Status | Notes |
|---|---|---|---|
| `PRODUCT_NAME` | Kairo | Final (09-11-2026) | Name shown to users. In code it comes from one setting, `APP_NAME` (see below). |
| `PRODUCT_SLUG` | `kairo` | Final | Repository names, package names, Docker Compose project and service prefixes. |
| `COMPANY_NAME` | Lúmina W | Final | Owner of the product. The legal entity name used in `LICENSE` is "Lúmina W S.A.S". |
| `GITHUB_ORG` | `lumina-w` | Final | GitHub organization of the TerraCore repositories and the four Kairo repositories. |
| `DOCS_REPO` | `kairo-docs` | Final | Canonical documentation repository. The other three repositories link here. |

## Domains and contact

| Variable | Value | Status | Notes |
|---|---|---|---|
| `PRODUCT_DOMAIN` | `kairo.co` | Final (09-11-2026) | Registered domain. The landing (Vercel) is served here. Email is sent from this domain (SPF, DKIM, DMARC through Brevo). |
| `APP_DOMAIN` | `app.kairo.co` | Proposed | PWA and API on the same origin, on the Hostinger VPS. Same pattern as the other Lúmina W products. To be confirmed by the owner. |
| `STAGING_APP_DOMAIN` | `stg.kairo.co` | Proposed | Staging PWA and API, on the same VPS as production. To be confirmed by the owner. |
| `STAGING_SITE_DOMAIN` | `www-stg.kairo.co` | Proposed | Staging landing (Vercel preview built from `stg`). To be confirmed by the owner. |
| `SUPPORT_EMAIL` | `contact@luminaw.co` | Final for now (09-11-2026) | Support, privacy and security mailbox until a product mailbox exists. |
| `CONTACT_WHATSAPP` | `573108283088` | Final | Lúmina W WhatsApp, digits only with the country code, no `+`. Same number the Lúmina W landing (`luminaw-page`) links to. |
| `WHATSAPP_DEFAULT_MESSAGE` | es: "Quiero saber más sobre Kairo"; en: "I want to know more about Kairo" | Final | Prefilled text of the landing's WhatsApp link (`https://wa.me/<CONTACT_WHATSAPP>?text=<message>`), built from `PRODUCT_NAME`. |

## Infrastructure

| Variable | Value | Status | Notes |
|---|---|---|---|
| `REVERSE_PROXY` | Nginx | Final (09-11-2026) | ADR 0007. |
| `VPS_LAYOUT` | One Hostinger VPS for staging and production | Final (09-11-2026) | Two Docker Compose projects, `kairo-stg` and `kairo-prod`, on the same VPS. |
| `VPS_REGION` | TBD | Open | Hostinger data center region. Needed for the privacy policy (international transfers). |

## Gamification parameters

Server settings, never hardcoded (rules R18 and R19 of
`product/business-rules.md`). The contract of 09-11-2026 names them and marks
the defaults TBD; the owner decision recorded the same day (5 coins per rule,
freeze 100 coins) is kept as the pending proposal until the owner confirms.

| Variable | Value | Status |
|---|---|---|
| `COINS_PER_MINIMUM` | TBD (proposal: 5) | Open, to be confirmed by the owner |
| `COINS_PER_TARGET` | TBD (proposal: 5, extra on top of the minimum) | Open, to be confirmed by the owner |
| `STREAK_FREEZE_PRICE` | TBD (proposal: 100) | Open, to be confirmed by the owner |
| `STREAK_FREEZE_WINDOW_HOURS` | 48 | Final (contract 09-11-2026) |
| `AT_RISK_ELAPSED_RATIO` | 0.7 | Default proposed in the documentation |

Removed by the contract of 09-11-2026: `COINS_PER_CLEAN_DAY` (a clean period
of a negative habit is a met minimum), `COINS_MILESTONE_BONUS` (milestones
earn no coins) and `MAX_FREEZES_PER_HABIT_WEEK` (freezes are applied by the
user, one per period).

## Repositories

| Role | Repository | Convention source |
|---|---|---|
| Backend (Django API) | `GITHUB_ORG/kairo-back` | Same suffix as `terracore-back` |
| Frontend (React PWA) | `GITHUB_ORG/kairo-front` | Same suffix as `terracore-front` |
| Landing (Astro site) | `GITHUB_ORG/kairo-page` | Same suffix as `terracore-page` |
| Documentation | `GITHUB_ORG/kairo-docs` | Same suffix as `terracore-docs` |

## One place for the product name in code

The name is final, but it still lives in a single setting so copy, emails,
manifests and metadata never drift:

- Backend: `APP_NAME` setting read from the environment.
- Frontend: `VITE_APP_NAME` build variable.
- Landing: one site constant fed by `PUBLIC_APP_NAME`.

No component, template, email or test hardcodes the string "Kairo".

## Open values

- `VPS_REGION`.
- `COINS_PER_MINIMUM`, `COINS_PER_TARGET`, `STREAK_FREEZE_PRICE`.
- Confirmation of the proposed subdomains (`APP_DOMAIN`, `STAGING_APP_DOMAIN`,
  `STAGING_SITE_DOMAIN`).
