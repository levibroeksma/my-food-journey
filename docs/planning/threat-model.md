# My Food Journey — Threat Model

> Snapshot of the live threat model doc, saved Dec 15, 2026 (G2 passed; R9 and SEC-15 verdicts added). The live doc is the source of truth: https://claude.ai/artifact/Qm1U1p8wqy9oyKJYZrWBzd
> Roadmap: Phase 2, task 5. Inputs: ADRs (claude/adrs.md), data model (claude/data-model.md), route list (claude/route-list.md), privacy and security checklist (claude/privacy-security-checklist.md), user stories US-01 to US-30, NFRs. Status: passed G2 on Dec 15, 2026, after the owner's SEC-15 self-review; residual risks R1–R9 accepted by the owner. Not a compliance sign-off.

Thirteen threats rated for the MVP: before controls, seven are rated High; after controls, none are High and eight stay Medium, mostly because MFA is not yet available and a single owner is the only reviewer.

## Decisions (owner, Dec 10–14, 2026)

| # | Point | Decision |
| --- | --- | --- |
| T1 | Recipe visibility | Every active owner recipe is public, current version only. Notes, version history, change notes, collections, copied-from and trash stay owner-only. A copy belongs fully to whoever made it. The private/public setting is dropped. Changes frozen G1 scope (see "Changes to frozen docs"). |
| T2 | Share links | Not a separate threat. A recipe's link is its public URL; demo share links are fixed JSON. |
| T3 | Owner lockout through the sign-in throttle | Accepted as residual risk, with an alert on repeated blocks |
| T4 | Stale showcase cache | Purge the recipe's showcase URLs, the index and the sitemap from Cloudflare's cache when a recipe changes or leaves the showcase |
| T5 | Rating | Likelihood × impact, Low / Medium / High, before and after controls |
| T6 | Scope | Five named threats plus supply chain and AI agents, provider account compromise, availability abuse. Lost owner device out of scope. |

## Rating method

Likelihood — Low: needs rare access or skill. Medium: plausible for an opportunistic attacker or a common mistake. High: expected, often automated.
Impact — Low: inconvenience, no personal data. Medium: owner-only data exposed, or service down for hours. High: account takeover, loss or tampering of the library, or a personal data breach.

| Likelihood \ Impact | Low | Medium | High |
| --- | --- | --- | --- |
| Low | Low | Low | Medium |
| Medium | Low | Medium | High |
| High | Medium | High | High |

## Assets

| ID | Asset | Where it lives | What must hold |
| --- | --- | --- | --- |
| A1 | Owner sign-in: password, session cookie, Neon Auth user and sessions | Password manager, browser, `neon_auth` | Only the owner can act as the owner |
| A2 | Owner library content: recipes, versions, tags, catalogue lines | Neon `app` schema | Integrity and availability; current versions public |
| A3 | Owner-only data: notes, version history, change notes, collections, copied-from, trash | Neon `app` schema, owner device cache | Never shown to visitors (US-10, US-26) |
| A4 | Owner identity and export file | Neon, owner device (DI-01, DI-18) | Confidentiality |
| A5 | Shared ingredient catalogue | Neon `app` schema | Only the owner changes it (US-24) |
| A6 | Sign-in throttle rows (HMAC of email and address) | `auth_throttle`, 24 h (DI-04) | Not reversible |
| A7 | Secrets: database URL, Neon Auth cookie secret, `THROTTLE_KEY`, `MONITOR_TOKEN`, cache purge token | Cloudflare secret store, per environment | Never in code, logs or agent context |
| A8 | Provider and code accounts: Neon, Cloudflare, GitHub, domain | Provider consoles | Only the owner signs in |
| A9 | Service availability and running cost | Cloudflare Worker, Neon compute | 99.5% uptime (AV-01), no runaway bill |

## Entry points

| ID | Entry point | Who can reach it | Auth level |
| --- | --- | --- | --- |
| E1 | Public pages: `/`, `/showcase/**`, `/my/**`, `/sign-in`, `/privacy`, `/sitemap.xml` | Anyone | public |
| E2 | Public API: `/api/showcase/**`, `/api/catalogue`, `/api/demo/**`, `/api/health` | Anyone | public; health details with monitor token |
| E3 | Auth proxy: 4 proxied `/api/auth/**` paths and `/api/me` | Anyone (sign-in), owner (rest) | public / owner / fresh |
| E4 | Owner API incl. admin catalogue, export, import, delete my data | Owner session | owner / fresh |
| E5 | Visitor localStorage `mfj:*` keys | Visitor, scripts on the origin | none (Zod on load) |
| E6 | Edge cache and service worker cache | Anyone (edge), owner device (SW) | none |
| E7 | Build chain: GitHub repo, CI, npm dependencies, AI coding agents | Owner, agents, package authors | GitHub permissions, branch protection |
| E8 | Provider consoles: Neon, Cloudflare, GitHub, registrar | Account holders | Provider sign-in and MFA |
| E9 | Daily purge (Cron Trigger) | Cloudflare scheduler | cron, no HTTP route |

## Threats and controls

| ID | Threat | Entry | Before | Controls (checklist → NFR) | After |
| --- | --- | --- | --- | --- | --- |
| TM-01 | Account takeover by password guessing or credential stuffing | E3 | H × H = High | AU-06, AU-07 → SEC-07; AU-08 → SEC-05; AU-01 → SEC-01; AU-09 → SEC-06; N5 | L × H = Medium |
| TM-02 | Session hijack or CSRF | E3, E4 | M × H = High | CK-01 → SEC-09; AU-12 → SEC-09, SEC-11; AU-14; AU-03, AU-04, CK-02 → SEC-02, SEC-03; AU-15; OP-02 → SEC-10 | L × H = Medium |
| TM-03 | Damaging actions with a stolen live session (export, delete, empty trash, change password) | E4 | L × H = Medium | AU-05, RA-11, RA-16, RA-18 → SEC-04; AU-11; EX-07; edits are versions (US-13) | L × M = Low |
| TM-04 | Injection: SQL, stored XSS on public pages, open redirect via `?next`, poisoned import or localStorage | E1, E2, E4, E5 | M × H = High | OP-04 → SEC-12; OP-03, OP-02 → SEC-10, SEC-12; OP-05 → SEC-12; RA-01; EX-06 → SEC-12; RA-10; Zod on load (ADR-002) | L × H = Medium |
| TM-05 | Owner-only data exposed via showcase or public API; other libraries' IDs; health details | E1, E2, E4 | M × M = Medium | RA-02, RA-14 → SEC-11, PRIV-11; RA-09, RA-10 → SEC-11; RA-22; CK-11, RA-19 → AV-01, SEC-13; N6 (DI-07) → PRIV-14 | L × M = Low |
| TM-06 | Stale caches serve trashed, deleted or superseded recipes; owner pages cached | E6 | M × M = Medium | N1 → SEC-11, AV-07; AU-15 → SEC-11; CK-05, EX-12 → PRIV-12; RA-21 | L × M = Low |
| TM-07 | Auth proxy abuse: unlisted Neon Auth endpoints, forged forwarding headers, open relay, enumeration, non-owner user | E3 | M × H = High | AU-01, RA-08 → SEC-01; AU-13 → SEC-07, PRIV-13; `CF-Connecting-IP` only → SEC-07; AU-07 → SEC-07; AU-02 → SEC-01, SEC-11; AU-12 | L × H = Medium |
| TM-08 | Owner locked out via per-account throttle | E3 | M × L = Low | Accepted (T3); N5; trusted-device session → SEC-02; email off public pages | M × L = Low |
| TM-09 | Secrets leak; leaked `THROTTLE_KEY` makes hashes guessable | E7 | M × H = High | OP-06 → SEC-13; OP-09; CK-07, DI-15 → PRIV-13; AU-06 24 h → SEC-07 | L × H = Medium |
| TM-10 | Supply chain: malicious npm package or GitHub Action | E7 | M × H = High | OP-08 → SEC-14; OP-02, PT-05 → SEC-10, PRIV-02; N2 | L × H = Medium |
| TM-11 | AI coding agent misuse, incl. instructions hidden in issues, docs or web pages | E7 | M × H = High | OP-09; OP-07; PT-06 → PRIV-01; OP-06 → SEC-13; N7 | L × H = Medium |
| TM-12 | Provider account compromise (Neon, Cloudflare, GitHub, registrar) | E8 | L × H = Medium | PT-11 → SEC-05, SEC-13; AU-10; N3 | L × H = Medium |
| TM-13 | Availability and cost abuse | E1–E4 | M × M = Medium | Edge cache, `stale-if-error` → AV-07; EX-06, OP-05 → SEC-12; EX-05 → PRIV-10; OP-10 → AV-01, AV-04; N4 | M × L = Low |

## New controls

| ID | Control | Threats | NFR | Check in |
| --- | --- | --- | --- | --- |
| N1 | Purge showcase URLs, `/api/showcase`, showcase index and `/sitemap.xml` from Cloudflare's cache on new version, trash, restore, delete, purge or delete my data; retry on failure; purge token is a new secret | TM-06 | SEC-11, AV-07, SEC-13 | Phase 4 |
| N2 | `npm ci` from lockfile; Actions pinned to commit SHA; new dependencies reviewed in PR; automated update PRs | TM-10 | SEC-14 | Phase 4 CI |
| N3 | MFA with offline recovery codes on GitHub and the domain registrar | TM-12 | SEC-13 | Before G4 |
| N4 | Edge rate limit on sign-in and owner write routes; Cloudflare usage notifications; Neon autoscaling maximum | TM-13 | AV-01, AV-04 | Phase 4 |
| N5 | Alert owner when the owner account is blocked more than once in 24 h | TM-01, TM-08 | AV-04, SEC-07 | Phase 4 |
| N6 | Public-content hint in every recipe editor (extends P5) | TM-05 | PRIV-14 | Phase 3 |
| N7 | Agent rules: no production secrets, database or console access; external text is data; production deploys only via manual approval | TM-11 | SEC-13 | Phase 4 |

## Residual risks (accepted by the owner at G2, Dec 15, 2026)

Nine risks remain after the controls; R9 records that SEC-15 was the owner's self-review.

| ID | Residual risk | From | Level | Revisit | SEC-15 verdict (self-review) |
| --- | --- | --- | --- | --- | --- |
| R1 | No second factor; stolen password = session until 7 days after last use | TM-01, TM-02 | Medium | Each gate; within one release of Neon MFA | Agreed, Medium: accept until Neon Auth ships MFA |
| R2 | Owner can be locked out 15 min at a time | TM-08 | Low | If N5 alerts often | Agreed, Low: accept |
| R3 | No private drafts: every saved recipe is public at once | T1, TM-05 | Medium | Post-MVP | Agreed, Medium: accept for one owner; private drafts and a redact-version action (EX-11) before real users |
| R4 | Neon console is recovery path and full data access; one person holds every admin account | TM-12 | Medium | Second admin or real users | Agreed, Medium: accept for one owner |
| R5 | Supply chain and agent changes reviewed by one person | TM-10, TM-11 | Medium | Before real users | Agreed, Medium: accept; same root as R9 |
| R6 | Neon Auth behaviour unverified (proxy, rate limits, sessions, rememberMe, deletion, trusted origins) | TM-01, TM-02, TM-07 | Medium | Phase 4 skeleton; fallback self-hosted Better Auth | Agreed, Medium: accept until the Phase 4 skeleton verifies it |
| R7 | Failed purge during DB outage: trashed recipe visible up to 7 days | TM-06 | Low | Phase 4, with N1 | Agreed, Low: accept |
| R8 | Request handling and metadata may leave the EU (Cloudflare) | All HTTP | Low | If commercial | Agreed, Low: accept; transfer mechanism recorded under PT-02 |
| R9 | No independent security or GDPR review: SEC-15 was a self-review by the owner | SEC-15, all | Medium | Independent security and GDPR review before real users or a commercial launch | New, Medium: accept for a showcase without real users |

## Out of scope

- Share links: a recipe link is its public URL; `/library/**` needs a session; demo links are fixed JSON (route list R3, US-19).
- Lost or shared owner device: covered by DI-16, DI-18, CK-05, EX-12, AU-03, AU-04; not rated.
- Insiders at Neon or Cloudflare: DPAs (PT-01, PT-02).
- Copyright of published cookbook recipes: legal question for real sharing.

## Changes to frozen docs (T1, applied Dec 14, 2026)

All edits below were applied to the live docs and their project snapshots on Dec 14, 2026, with matching fixes in US-07, US-25, PRIV-11, the export format, the route list's 404 rule and the roadmap. US-16 is now "Publish my library as the showcase", and the owner re-passed G1 for US-02 and US-16 the same day.

| Doc | Item | Change |
| --- | --- | --- |
| User stories | US-02 | "Private by default" → every saved recipe public, current version only |
| User stories | US-16 | Showcase shows every active recipe's current version; rewrite or retire |
| User stories | US-17, US-29 | "Public recipes" = all active; owner's copy starts public |
| Domain model | Recipe, principle 4, lifecycle, copy rules, invariants | Drop visibility; owner-only parts stay owner-only |
| Data model | `recipe.visibility`, partial index | Drop column; index `(library_id) WHERE state = 'active'` |
| Route list | `RecipeMetaPatch`, `Visibility`, `ShowcaseIndex` | Remove visibility; showcase filters on active. R7 unchanged |
| ADRs | ADR-003 | "Active, public, current versions" → "active recipes, current versions" |
| NFRs | SEC-11 | Showcase returns only active recipes' current versions, no notes, history, change notes, collections or trash |
| Checklist | RA-02, DI-05, DI-07, P5, PT-08 | Same change; all owner recipe text public; N6; privacy notice says recipes are public |
| Checklist | New items | Add N1–N7 |
| Personas | Yara | Others see the current version |

## Open points


- Phase 4: Cloudflare cache purge from the Worker (N1), plan rate-limit and usage-alert features (N4), Neon autoscaling cap.
- Phase 4 walking skeleton: Neon Auth proxy allowlist, forwarded headers, trusted origins (TM-07, R6).
- Phase 6 security review runs against this threat model.
