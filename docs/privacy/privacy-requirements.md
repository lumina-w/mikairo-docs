# Privacy requirements

Last updated: 10-11-2026

Kairo processes personal data of individuals in Colombia first, so the
baseline is **Law 1581 of 2012** (Habeas Data) with Decree 1377 of 2013, and
the design is **prepared for GDPR** so European users can be served later
without re-architecture. This document lists requirements, not legal advice.
The published texts are standard templates adapted to this inventory, not
product-specific legal drafting (decided on 09-11-2026).

## Roles

- **Data controller** ("responsable del tratamiento"): `COMPANY_NAME`
  (Lúmina W S.A.S).
- **Processors** ("encargados"): the VPS provider (Hostinger), Brevo
  (transactional email), Google (OAuth and calendar API, as an independent
  controller for its own services). Processing agreements or terms are
  reviewed and listed in the privacy policy.

## Data inventory

| Data | Source | Purpose | Legal basis (Law 1581) | Legal basis (GDPR) | Retention |
|---|---|---|---|---|---|
| Email, password hash, display name | Registration | Account and authentication | Consent at registration (explicit, informed) | Contract (art. 6.1.b) | Until deletion |
| Timezone, week start, language, theme, device alert preferences, onboarding completion | Settings | Correct dates and localization | Consent | Contract | Until deletion |
| Habits (titles, descriptions, values, relapses), categories | User input | Core service | Explicit consent; **sensitive data** when it reveals health (art. 5 and 6: explicit authorization, optional, informed) | Contract; explicit consent for health data (art. 9.2.a) | Until deletion |
| Focus sessions, timestamps | User action | Core service | Consent | Contract | Until deletion |
| Calendar connection (account email, encrypted tokens) and cached event titles and times | Google, with the user's authorization | Linking habits to blocks | Consent, plus Google's user data policy | Consent (art. 6.1.a) | Tokens until disconnect; cache until disconnect or deselection |
| Coins, streaks, milestones, reports | Derived | Core service | Consent | Contract | Until deletion |
| Audit events (hashed IP, user agent, action) | System | Security | Legitimate interest of the controller to secure the service, disclosed in the policy | Legitimate interest (art. 6.1.f) | 1 year |
| Export archives | User request | Portability | Consent | Legal obligation (art. 20) | 72 hours |
| Device id | PWA | Sync diagnostics and rate limiting | Consent | Legitimate interest | Until logout |
| Waitlist entry (name, email, consent time, page, language, user agent; no IP) | Landing form | Notify about the opening of Kairo | Explicit consent in the form | Consent (art. 6.1.a) | Until the user asks to leave or 12 months after launch, whichever comes first |

No analytics, advertising or profiling third parties in the app. The landing
may use privacy-respecting analytics only with a consent banner
(`kairo-page/docs/seo.md`).

## Rights and how the product serves them

| Right | Law 1581 | GDPR | How |
|---|---|---|---|
| Access and know | art. 8.a | art. 15 | Every data item is visible in the app; the export covers everything |
| Rectification | art. 8.a | art. 16 | Everything is editable in the app |
| Portability | implicit through access | art. 20 | Export in JSON and CSV, machine-readable |
| Deletion / revoke authorization | art. 8.e, art. 9 | art. 17 | Self-service deletion (`DELETE /me`: recent reauthentication plus typing the account email), a 7-day grace period before the purge, an informational email; revoking calendar consent is one tap |
| Proof of authorization | art. 8.b | art. 7.1 | Consent events stored (timestamp, policy version, checkbox text) |
| Complaint | art. 8.d, SIC | supervisory authority | The policy names the channel (`SUPPORT_EMAIL`) and the Colombian Superintendencia de Industria y Comercio |

Requests through `SUPPORT_EMAIL` (`contact@luminaw.co` for now) are answered within the legal terms (Law
1581: 10 business days for queries, 15 for claims; GDPR: one month).

## Consent flow

1. Registration shows the privacy policy and terms (both languages) with a
   required checkbox; the policy version is stored with the consent. The
   version the server accepts is `PRIVACY_POLICY_VERSION`
   (`../VARIABLES.md`), served to the PWA by `GET /meta/enums`.
2. A separate, explicit, optional checkbox authorizes processing of **sensitive
   data** (habits that may reveal health). Without it, the app still works
   but shows a notice when a habit is created in categories the user marks as
   health-related; the product does not infer sensitivity automatically.
3. Connecting Google Calendar is its own consent, at Google and in the app,
   explaining what is read (titles and times of selected calendars) and that
   nothing is written.
4. Any change of policy requires renewed acceptance on next login, with the
   diff summarized.

## Security measures (summary)

Detailed in `../security/security-requirements.md`: encryption in transit and
of backups, OAuth tokens encrypted at rest, per-user isolation, audit trail,
minimal calendar cache, log scrubbing, access restricted to the controller's
staff by need.

## International transfers

- Hosting: Hostinger VPS, data center location chosen at provisioning
  (document it in `../deployment/vps-hostinger.md` once decided; prefer a
  jurisdiction with an adequate level of protection or sign standard clauses).
- Brevo (EU-based) and Google (global): covered by their terms; listed in the
  policy as transfers.

## Policy documents (to be written in the landing, both languages)

- Privacy policy ("Política de tratamiento de datos personales"), with the
  content Decree 1377 art. 13 requires: controller identity, purposes, rights,
  channel, procedure, date and validity.
- Habeas Data authorization text (the registration checkbox).
- Terms of service.
- Cookie notice (the app uses only strictly necessary cookies; the landing's
  analytics, if any, need consent).

## Registration with the national database (RNBD)

Whether `COMPANY_NAME` must register its databases with the SIC's Registro
Nacional de Bases de Datos depends on its assets threshold; this is an open
item for the owner, tracked in the checkpoint.
