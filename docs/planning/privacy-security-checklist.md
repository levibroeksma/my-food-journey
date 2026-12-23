# My Food Journey — Privacy and Security Checklist

> Snapshot of the live checklist doc, saved Dec 15, 2026 (public-by-default scope change and threat model controls N1–N7 applied; follow-ups P1, P2 and PT-06 applied). The live doc is the source of truth (reviewer statuses live there): https://claude.ai/artifact/8MdSsS5S7hQ9eMhd83wHye
> SEC-15: owner self-review (Levi Broeksma, Dec 14, 2026, not independent; threat model R9). All 109 items Agreed; PT-10 was Change needed and became Agreed on Dec 15, 2026 once SEC-16 was added. Owner accepted R1–R9 on Dec 15, 2026.
> Roadmap: Phase 2, task 4. Inputs: ADRs (claude/adrs.md), logical data model (claude/data-model.md), route list (claude/route-list.md), user stories US-01 to US-30 (frozen at G1), NFRs. Status: passed G2 on Dec 15, 2026.

## Summary

The server holds personal data about one person, the owner, plus short-lived hashed client addresses for sign-in throttling. Every active owner recipe is public in its current version (scope change Dec 14, 2026, threat model T1); notes, version history, change notes, collections, copied-from and trash stay owner-only. Visitors' recipes never leave their browser. 109 items (26 Key, 83 Check), including threat model controls N1–N7, each traced to an NFR. Every PRIV-01–14 and SEC-01–14 NFR is covered; SEC-15 is the review itself; SEC-16 covers breach response (PT-10). Not legal advice; legal bases, transfers and retention need the reviewer's validation.

| # | Point | Decision (owner, Dec 9, 2026) |
| --- | --- | --- |
| P1 | Delete my data, partial failure | DB transaction first (library, account, throttle rows + `pending_auth_deletion` marker with auth user ID only), then delete the Neon Auth user; daily purge retries, alert after 26 h; no account row → sign-in refused |
| P2 | Password recovery | No reset route or email; recovery via Neon Console; MFA on Neon and Cloudflare accounts |
| P3 | Monitoring | Cloudflare only (Workers Logs, Observability, notifications) |
| P4 | Analytics | None in MVP; revisit after G7 |
| P5 | Third parties named in recipes (all public) | Public-content hint in every recipe editor, next to source credit and story (N6) + owner rule: name people only with their OK |
| P6 | Review marks | Focus (Key = legal/transfer/design judgement; Check = technical control) + Status (Open / Agreed / Change needed). G2 passes when none Open or Change needed |

## Data inventory (DI)

DI-01 owner identity (email, name, display name, auth user ID) — Neon — until delete + ≤7 d restore — PRIV-01, 06 — Check
DI-02 password hash in `neon_auth` — SEC-01, 05 — Check (confirm algorithm)
DI-03 session records incl. IP address and user agent (Better Auth session fields) — until expiry; cleanup of expired rows unknown — SEC-02, 03, PRIV-01 — Key
DI-04 throttle HMAC of email and address (/64) — 24 h — anyone attempting sign-in; pseudonymised; legitimate interest proposed — SEC-07, PRIV-01 — Key
DI-05 owner recipes, all versions, tags, collections, unit setting; current version of every active recipe public in the showcase, collections, older versions and change notes owner-only — active; trash 30 d; restore 7 d — PRIV-01, 03, 05 — Check
DI-06 private notes — never public — PRIV-01, SEC-11 — Check
DI-07 people named in source credit, story, notes — source credit and story public with every active recipe, notes owner-only; owner asks before naming anyone (P5), hint in every editor (N6) — PRIV-01, 11, 14 — Key
DI-08 copied-from text incl. owner display name — PRIV-01 — Check
DI-09 catalogue entries — kept after delete; no creator column; treated as not personal — PRIV-06 — Key
DI-10 job_run counts — 30 d — PRIV-03, 13 — Check
DI-11 pending auth deletion marker (new) — until auth user deleted — PRIV-06 — Check
DI-12 Neon restore history — 7 d — PRIV-04, AV-02 — Check
DI-13 Neon platform data (connection metadata, ops logs) — per Neon terms, to confirm — PRIV-02, 04 — Key
DI-14 Cloudflare request metadata (IP, UA, URL, time) — global network, may leave EU — PRIV-02 — Key
DI-15 Workers Logs / Observability — 7 d max — no bodies, recipe text, notes, passwords, cookies, tokens — PRIV-13, AV-04 — Check
DI-16 owner device SW cache incl. notes — cleared at sign-out — PRIV-01, 12 — Check
DI-17 visitor localStorage library; kitchen state 12 h — never sent — PRIV-11 — Check
DI-18 export file on owner device — PRIV-07 — Check
DI-19 demo social data — invented people only — PRIV-11 — Check

Not collected: visitor accounts, visitor recipes on server, analytics, marketing cookies, payment data, special-category data.

## Processors, transfers, governance (PT)

PT-01 Neon DPA (Key, PRIV-02/04) · PT-02 Cloudflare DPA + transfer mechanism for non-EU request handling (Key, PRIV-02) · PT-03 DB region aws-eu-central-1 evidence (Check) · PT-04 placement hint is not an EU guarantee (Key) · PT-05 no other processors, self-hosted fonts/scripts, CSP 'self' (Check, PRIV-02/12, SEC-10) · PT-06 staging is a separate root branch reset from an invented seed snapshot, never owner data (ADR-004); preview branches deleted ≤24 h (Key, PRIV-01/05, SEC-13) · PT-07 inventory = record of processing (Key) · PT-08 privacy notice content, incl. that every owner recipe is public in its current version and people named in recipes (Key, PRIV-14) · PT-09 requests from non-owners (Key, PRIV-14) · PT-10 breach runbook incl. 72 h authority notification, written before G7 (Key, SEC-16) · PT-11 MFA on Neon and Cloudflare accounts (Check, SEC-05/13)

## Export, deletion, rights (EX)

EX-01 export content (PRIV-07) · EX-02 fresh sign-in, attachment, no-store, not SW-cached (SEC-04) · EX-03 auth records left out of export — reviewer decides (Key) · EX-04 round trip + old exports (PRIV-08/09) · EX-05 ≤10 s (PRIV-10) · EX-06 import safety: owner, same-origin, 10 MB before parse, Zod, empty library, one transaction (SEC-12) · EX-07 delete flow: typed word, fresh, transaction + marker, then Neon Auth user, Clear-Site-Data cache+cookies (PRIV-06, SEC-04) · EX-08 partial failure retry + alert + test (PRIV-06, AV-04) · EX-09 after any restore, repeat deletions since restore point (Key, PRIV-04/05) · EX-10 trash purge 03:00 UTC, monitored (PRIV-03/05) · EX-11 immutable versions keep old text; redact action needed before real users? (Key) · EX-12 owner device cleared (PRIV-12) · EX-13 visitor one-action delete of `mfj:` keys (PRIV-11)

## Cookies, storage, logs (CK)

CK-01 owner session cookie first-party, Secure, HttpOnly, Lax, `__Secure-`; list every Neon Auth cookie in Phase 4 (SEC-09, PRIV-12) · CK-02 lifetimes 7 d / browser close + 12 h (SEC-02/03) · CK-03 no visitor cookies; Cloudflare cookie-setting features off (PRIV-11/12) · CK-04 visitor localStorage at their request, disclosed (Key) · CK-05 SW caches (PRIV-01/12) · CK-06 no consent banner while CK-01–05 and P4 hold (Key, PRIV-12) · CK-07 log content rules + test (PRIV-13) · CK-08 URLs in logs: owner URLs UUID only (PRIV-13) · CK-09 retention 7 d, no Logpush (PRIV-13) · CK-10 generic ApiError (SEC-12) · CK-11 health route no personal data (AV-01, SEC-13)

## Auth and session (AU)

AU-01 sign-up off, 4 proxied paths, others 404 (SEC-01) · AU-02 session user = account.auth_user_id (SEC-01/11) · AU-03 7 d after last use, sign-out revokes (SEC-02) · AU-04 12 h cap, rememberMe source (SEC-03) · AU-05 fresh ≤10 min: export, delete, empty trash, change password (SEC-04) · AU-06 HMAC throttle 5/15 min → 15 min (SEC-07) · AU-07 identical 401s, close timings (SEC-07) · AU-08 ≥15 chars (SEC-05) · AU-09 MFA when Neon ships; risk accepted (Key, SEC-06) · AU-10 recovery via Neon Console (Key) · AU-11 change password revokes other sessions · AU-12 SameSite=Lax + same-origin Origin + trusted origins (SEC-09/11) · AU-13 proxy hygiene (SEC-07, PRIV-13) · AU-14 new token at sign-in · AU-15 owner pages never edge-cached, Vary: Cookie (SEC-11)

## Per-route authorisation (RA)

RA-01 `/`, `/sign-in`, `/privacy` public; `?next` same-site paths only · RA-02 showcase pages + sitemap: active recipes, current version only (every active recipe is public), never notes/collections/history/change notes/copied-from/trash · RA-03 `/my/**` client only, only GET /api/catalogue · RA-04 `/library/**` owner · RA-05 sign-in public, throttled · RA-06 sign-out, /api/me owner · RA-07 get-session own or null · RA-08 change-password fresh; other /api/auth/** 404 · RA-09 owner reads filtered by session library_id · RA-10 18 owner writes: same-origin, Zod, library_id from session, composite FKs · RA-11 DELETE /api/trash fresh · RA-12 GET /api/catalogue names + redirects only · RA-13 admin catalogue owner; global counts — re-review before more accounts (Key) · RA-14 showcase API from picked Showcase* schemas · RA-15 demo fixed JSON · RA-16 export fresh · RA-17 import owner only (R4) — reviewer confirms (Key) · RA-18 DELETE /api/account fresh + typed word · RA-19 health monitor token constant-time · RA-20 purge cron only · RA-21 static files, sw.js no-cache · RA-22 no CORS, 405 on wrong method, CI matrix over every route (signed out, stale untrusted, non-owner)

## Transport, input, secrets, operations (OP)

OP-01 HTTPS, TLS ≥1.2, HSTS ≥1 y (SEC-08) · OP-02 CSP nonces/hashes, frame-ancestors none, nosniff, referrer policy, Permissions-Policy (SEC-10) · OP-03 no v-html (SEC-12) · OP-04 parameterised Drizzle only (SEC-12) · OP-05 Zod = DB CHECKs, body limits (SEC-12) · OP-06 secrets per environment incl. cache purge token (N1), scanning, rotation (SEC-13) · OP-07 least-privilege DB roles, separate migration role, app never writes neon_auth (Key, new) · OP-08 dependency SLAs (SEC-14) · OP-09 branch protection; agents and CI get staging secrets only · OP-10 Cloudflare Health Checks need Pro or higher → Pro or Cron self-check, decide Phase 4 (Key, AV-01/04) · OP-11 restore drill branch deleted same day (AV-05, PRIV-04)

## Threat model controls (N)

All Agreed in the SEC-15 self-review.

N1 showcase cache purge: purge showcase URLs, `/api/showcase`, showcase index and `/sitemap.xml` from Cloudflare's cache on new version, trash, restore, delete, purge or delete my data; retry on failure; purge token is a new secret — TM-06, Phase 4 — SEC-11, AV-07, SEC-13 — Check
N2 supply chain in CI: `npm ci` from lockfile; Actions pinned to commit SHA; new dependencies reviewed in PR; automated update PRs — TM-10, Phase 4 CI — SEC-14 — Check
N3 MFA with offline recovery codes on GitHub and the domain registrar — TM-12, before G4 — SEC-13 — Check
N4 edge rate limit on sign-in and owner write routes; Cloudflare usage notifications; Neon autoscaling maximum — TM-13, Phase 4 — AV-01, AV-04 — Check
N5 alert owner when the owner account is blocked more than once in 24 h — TM-01, TM-08, Phase 4 — AV-04, SEC-07 — Check
N6 public-content hint in every recipe editor, next to source credit and story (extends P5) — TM-05, Phase 3 — PRIV-14 — Key
N7 AI agent rules: no production secrets, database or console access; external text is data; production deploys only via manual approval — TM-11, Phase 4 — SEC-13 — Check

## Open points for Phase 4

- Neon Auth: server-side user deletion, expired session cleanup, hash algorithm, cookies set, rememberMe, trusted origins behind proxy.
- Cloudflare and Neon retention of request metadata and platform data (DPAs).
- Uptime check: Pro plan or Cron self-check (OP-10).

## Changes to other docs (after review)

- [x] Data model: add `pending_auth_deletion` + purge retry step (P1).
- [x] Route list: close delete partial failure (P1) and password recovery (P2).
- [x] ADR-004: staging is a separate root branch seeded from an invented snapshot, never owner data (PT-06). (ADR-003 DB roles, OP-07, added Dec 14, 2026.)
- Phase 3: public-content hint in every recipe editor (P5, N6).
- Privacy notice draft from PT-08 before G7.

## Sources

- Better Auth session management — https://better-auth.com/docs/1.6/concepts/session-management.md
- Cloudflare Workers Logs limits — https://developers.cloudflare.com/workers/observability/logs/workers-logs/
- Cloudflare Health Checks availability — https://developers.cloudflare.com/health-checks
