# Owner setup checklist

Last updated: 10-11-2026

The settings that live outside the repositories and that only the owner can
make, in the order they unblock each other. Each step points to the document
that holds the details; this file adds no rule of its own. Names only: no
value, hostname, address or account identifier is written here or in any
other file of the repositories.

Status on 10-11-2026: every step below is pending; the decisions it needed
are taken.

## 1. GitHub: secrets of the four repositories

In `kairo-docs`, `kairo-back`, `kairo-front` and `kairo-page`
(Settings, Secrets and variables, Actions):

| Secret | Used by |
|---|---|
| `PROMOTE_TOKEN` | `automerge-dev.yml` and `promote-dev-to-stg.yml` (shared git flow) |
| `GITLEAKS_LICENSE` | `ci.yml`, `gitleaks` job. Also in the Dependabot secret store, or Dependabot PRs fail the scan |
| `DEV_STANDARDS_DEPLOY_KEY` | `commit-lint.yml` and `pr-title.yml` (reads `@lumina-w/dev-standards`) |

Check: the default branch of each repository is `dev`.

## 2. GitHub: branch protection

The settings of `dev`, `stg` and `main` (required checks per branch, the
up-to-date rule on `dev`, review count, deletion and force push, merge
methods) are defined once in `rules/flow.json` of `@lumina-w/dev-standards`.
They are not copied here: that file is the only source.

- Decided on 10-11-2026: `lumina-w/agents` applies that file with its manual
  `repo-sync.yml` workflow, to the repositories listed in its
  `.github/repo-sync.config.yml`; the four Kairo repositories are added there
  in agents PR 36. After that PR merges:
  1. `BRANCH_PROTECTION_TOKEN` (organization secret of `agents`) must cover
     the four Kairo repositories: Administration write, Contents read.
  2. Run `repo-sync.yml` from Actions with `dry_run: true` and
     `repos: kairo-back`, read the plan, then run it without the dry run, for
     all four repositories.
- Decided on 10-11-2026: `kairo-back` also requires on `dev` its two jobs that
  `flow.json` does not list, `Types, Redis tests and coverage` and `Deploy
  scripts (shellcheck, compose config, backup and restore tests)`. Add them
  by hand once in the protection of `dev`; `repo-sync.yml` keeps any required
  check that `flow.json` does not manage.
- `kairo-docs`, `kairo-front` and `kairo-page` only run the secret scan in
  `ci.yml` today: the checks of `flow.json` that need a stack CI job do not
  exist there yet, and `repo-sync.yml` skips what it cannot find.

Why it matters: until the checks are required, `automerge-dev.yml` merges a
pull request into `dev` before its checks finish (it happened on 10-11-2026).

Check: the next pull request into `dev` shows its required checks as
"Expected" or pending and does not merge until they are green.

## 3. GitHub: environments of `kairo-back`

Create the environments `staging` and `production` (Settings, Environments)
with the secrets and variables listed in `kairo-back/docs/deployment.md`,
"CD workflows" (`VPS_SSH_KEY`, `VPS_KNOWN_HOSTS`, `VPS_HOST`, `VPS_USER`,
`VPS_SSH_PORT`, `VPS_DEPLOY_PATH`, `VPS_DEPLOY_ENABLED`).

- Leave `VPS_DEPLOY_ENABLED` unset until step 5 is done: pushes then publish
  images and the deploy job only writes a notice.
- Required reviewers on `production` are optional; with them, every
  production deploy waits for an approval.

## 4. Cloudflare (`DNS_PROVIDER`)

Zone of `PRODUCT_DOMAIN`, with the subdomains of `../VARIABLES.md`:

- `STAGING_APP_DOMAIN`: record to the VPS, proxied, with an Origin Rule that
  sends HTTP to 8080 and HTTPS to 8443; SSL/TLS Full (strict) for that
  hostname; "Always Use HTTPS" leaves `/.well-known/acme-challenge/` on HTTP
  (`vps-hostinger.md`, "Reverse proxy and TLS").
- `APP_DOMAIN`: record to the VPS, proxied (decided on 10-11-2026, the way
  the other Lúmina W products work), with the same SSL/TLS mode and ACME
  exception as staging.
- `PRODUCT_DOMAIN` and `STAGING_SITE_DOMAIN`: the records Vercel asks for
  when the landing project exists (`kairo-page`).
- Email records of `PRODUCT_DOMAIN` (SPF, DKIM, DMARC) from Brevo.

## 5. VPS (Hostinger)

Follow `kairo-back/docs/deployment.md`, "First setup of an environment",
once for `stg` and once for `prod`. On top of it:

- A deploy user, member of the `docker` group, owner of the clone, with a
  read-only deploy key for `kairo-back` and `docker login ghcr.io` with a
  read-only packages token. Its private SSH key goes to `VPS_SSH_KEY` (step 3)
  and the VPS host key to `VPS_KNOWN_HOSTS`.
- Firewall (SR-23 in `../security/security-requirements.md`): 80, 443 and SSH
  open; 8080 and 8443 open only to Cloudflare's published proxy ranges.
- In `deploy/.env.stg`, `PROXY_HTTP_PORT=8080` and `PROXY_HTTPS_PORT=8443`.
- `deploy/scripts/cloudflare-ips.sh <env>` before the first deploy (part of
  the first setup in `kairo-back/docs/deployment.md`), so nginx restores the
  visitor's address from the start.
- Then set `VPS_DEPLOY_ENABLED` to `true` in each environment.

Check: `deploy/scripts/status-report.sh <env> --print` on the VPS reports OK.

## 6. External uptime monitor

A third-party account (free tier) watching `https://<APP_DOMAIN>/api/v1/health`
(`vps-hostinger.md`, "Monitoring (MVP level)").

## 7. Open value

- `VPS_REGION` in `../VARIABLES.md`. Once known, it goes into that file and
  into the privacy documents (international transfers).

## After the setup

- Rehearse a restore on staging (`kairo-back/docs/deployment.md`, "Restore")
  and record the date in the checkpoint (SR-25).
- Run the manual release checks on staging (`../ROADMAP.md`, "Quality and
  release").
