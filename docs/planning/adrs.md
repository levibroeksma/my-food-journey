# My Food Journey — Architecture Decision Records

> Snapshot of the live ADR doc, saved Dec 15, 2026 (ADR-003 updated for the public-by-default scope change; ADR-003 and ADR-007 accepted with additions for G2; ADR-004 staging data decided Dec 14, 2026). The live doc is the source of truth: https://claude.ai/artifact/3dPPvYtCn7SavqyuXqXTye
> Roadmap: Phase 2, task 1 (Architecture ADRs). Inputs: roadmap, user stories US-01 to US-30 (frozen at G1), domain model, NFRs.

My Food Journey is one Nuxt (Vue 3 + TypeScript + Zod) app with offline reading, running on Cloudflare Workers, with Neon Postgres and Neon Auth in Frankfurt. Next Phase 2 tasks: logical data model, route list, privacy and security checklist, threat model.

## Decisions at a glance

| ADR | Decision | Status | Main NFRs |
| --- | --- | --- | --- |
| ADR-001 App type | Server-rendered web app with PWA; owner's recipes readable offline | Accepted | PERF-01, PERF-02, AV-07 |
| ADR-002 Frontend | Vue 3 + TypeScript + Zod, through Nuxt | Accepted | PERF-06, A11Y-01, PRIV-07 |
| ADR-003 Backend | Nuxt server routes; one data-access layer with browser and server adapters; Drizzle ORM | Accepted | SEC-11, SEC-12, SEC-13, PRIV-03, PRIV-06 |
| ADR-004 Database | Neon Postgres, Launch plan, Frankfurt (aws-eu-central-1) | Accepted | PRIV-02, PRIV-04, AV-02 |
| ADR-005 Authentication | Neon Auth (managed Better Auth), app-level session cap and sign-in throttle | Accepted | SEC-01 to SEC-07 |
| ADR-006 Hosting | Cloudflare Workers at foodjourney.levibroeksma.com, placed near Frankfurt | Accepted | PRIV-02 (amended), SEC-08, SEC-13 |
| ADR-007 Media storage | Deferred until photos enter scope; EU-pinned object storage | Accepted | PRIV-02 |

Accepted = decided by the owner: ADR-001, ADR-002 and ADR-004 to ADR-006 on Dec 9, 2026; ADR-003 and ADR-007 on Dec 14, 2026. All ADRs are reviewed with the privacy and security checklist before Phase 4 (SEC-15).

Architecture: Browser (PWA: SSR Vue pages, offline cache of recent owner recipes, visitor library in localStorage only) —HTTPS→ Cloudflare Worker (Nuxt SSR pages and API, auth proxy and throttle, daily trash purge, placed near Frankfurt, stores no data) —SQL / auth→ Neon Frankfurt (Postgres with recipes, versions, catalogue; Neon Auth in `neon_auth`; 7-day restore window). Photo storage (EU-pinned bucket) comes later.

## ADR-001 App type: server-rendered web app with offline reading

**Status:** Accepted (owner, Dec 9, 2026).

**Context.** Responsive web app, no native app. LCP 2.0 s on a mid-range phone (PERF-01); the showcase is part of a public personal website and should be readable by search engines and link previews. Kitchens often have weak connections; visitors already keep recipes in localStorage.

**Decision.** Nuxt SSR that hydrates into a SPA, installed as a PWA:
- Public showcase pages server-rendered; the owner's library the same way behind sign-in.
- Service worker caches the app shell, the ingredient catalogue and recently opened owner recipes, readable offline.
- Editing, version saves and catalogue changes need a connection; offline, the editor says so and keeps nothing half-saved.
- Visitor libraries and kitchen-mode state already live in the browser and work offline.
- Sign-out clears the owner's cached recipes and notes from the device.

**Alternatives.** Plain SPA + API (showcase not indexable, slower first view); full offline editing with sync (conflict handling, not worth it for MVP); online only (fails in the kitchen).

**Consequences.** Cached recipes on the owner's device (privacy notice; cleared at sign-out). Service-worker updates need a "new version available" flow. PWA offline tests added to Phase 6.

## ADR-002 Frontend: Vue 3, TypeScript and Zod through Nuxt

**Status:** Accepted (owner, Dec 9, 2026).

**Context.** Owner and AI agents work in Vue 3, TypeScript and Zod.

**Decision.**
- Nuxt (current major), Vue 3 SFCs, TypeScript strict.
- Zod schemas are the single definition of every domain shape; they validate forms, request bodies and localStorage data on load.
- The export's published JSON Schema (PRIV-07) is generated from the Zod export schema.
- Components only from the Phase 3 design system.

**Alternatives.** Server-rendered templates without a component framework (loses skills and shared components).

**Consequences.** JS budget ≤ 150 KB (PERF-06) checked in CI from the walking skeleton; editor code loads only on editor routes. One language and schema library across browser, server and adapters.

## ADR-003 Backend: Nuxt server routes behind one data-access layer

**Status:** Accepted (owner, Dec 14, 2026), with database roles, showcase cache purge and the delete-my-data retry added.

**Context.** Versions, catalogue match keys, trash purge, export and import carry domain rules needing server code. Roadmap: one data-access layer with localStorage and database adapters.

**Decision.**
- API = Nuxt server routes (Nitro) in the same Worker as the pages. No separate backend.
- One `LibraryRepository` interface with a browser adapter (localStorage, visitors) and a server adapter (owner API). Demo social data behind the same interfaces real sharing will use.
- Server: Drizzle ORM over the Neon serverless driver; parameterised queries only (SEC-12); SQL migrations in the repo.
- Every route validates with the shared Zod schemas and checks the owner session on every write (SEC-11). Showcase routes return active recipes, current versions, without notes, version history, change notes, collections or copied-from (every active recipe is public; scope change Dec 14, 2026).
- Saving a version runs in one transaction.
- 30-day trash purge (PRIV-03) runs daily from a Cloudflare Cron Trigger, monitored.
- Database roles (OP-07): the app connects with a least-privilege role limited to the `app` schema that never writes `neon_auth`; a separate migration role runs schema migrations, and the app role cannot change the schema.
- Showcase cache purge (N1): every new version, trash, restore, delete, trash purge and delete my data purges that recipe's showcase URLs, `/api/showcase`, the showcase index and `/sitemap.xml` from Cloudflare's cache, with retry on failure. The purge token is a separate secret per environment (SEC-13).
- Delete my data (P1): one transaction deletes the library, account and throttle rows and writes a `pending_auth_deletion` marker holding only the auth user ID; then the Neon Auth user is deleted. The daily cron retries pending deletions and alerts the owner after 26 h; without an account row, sign-in is refused (PRIV-06).

**Alternatives.** Backend-as-a-service (Neon Data API + RLS: rules end up in database functions); separate API service such as Hono (second deployable, no gain).

**Consequences.** Owner owns all backend code, small and in one codebase. Nitro's Cloudflare preset, cron support and the Neon driver's transaction mode verified in the Phase 4 walking skeleton.

## ADR-004 Database: Neon Postgres in Frankfurt

**Status:** Accepted (owner chose Neon before Phase 2; recorded here), with staging data decided Dec 14, 2026 (PT-06).

**Context.** Strongly related data, queried across versions and tags. Owner has a Neon Launch plan; NFRs set a 7-day restore window and EU location.

**Decision.**
- Neon Postgres, Launch plan, one project in Frankfurt (`aws-eu-central-1`); region is fixed at project creation.
- Branches: `production`; `staging` as a separate root branch, reset from an invented seed snapshot, so it never holds owner data and AI agents and CI with staging secrets never reach personal data (PT-06, OP-09, N7). Short-lived preview branches for risky migrations are deleted within 24 h; a preview of production holds owner data and gets production-level access.
- Instant restore window 7 days (PRIV-04); no other server-side copies; owner export is the offline copy.
- Versions stored as full snapshots (logical data model is the next task).
- Scale to zero stays on unless PERF-03 fails against idle staging; then off.

**Alternatives.** Document store (weak for cross-recipe tag filters, catalogue merges, collections).

**Consequences.** Auth data in the same database, covered by restore and deletion. Frankfurt is the only EU Neon region with Object Storage and Functions. Restore drill before G7 (AV-05).

## ADR-005 Authentication: Neon Auth with app-level session cap and throttle

**Status:** Accepted (owner chose Neon Auth before Phase 2; session handling decided Dec 9, 2026).

**Context.** One owner, no sign-up, no app-stored passwords (SEC-01). Neon Auth = managed Better Auth, users and sessions in the `neon_auth` schema, runs in the database's region. No Vue/Nuxt SDK from Neon (added on demand).

**Decision.**
- Email and password; sign-up off and tested as refused.
- Vue app uses Neon's framework-agnostic auth client; a Nuxt server route proxies `/api/auth/**` to Neon Auth, so the session cookie is first-party (Secure, HttpOnly, SameSite=Lax; SEC-09).
- Trusted device: Neon's fixed session lifetime, ending 7 days after last use (SEC-02 amended from 30 days).
- Untrusted device: no "remember me" → cookie ends at browser close; app ends the session 12 h after start by checking its start time on every request (SEC-03).
- Fresh sign-in within 10 min for export, delete my data, empty trash, checked by the app (SEC-04).
- Guessing: auth proxy counts failed sign-ins per account and per client address in a database table; after 5 failures in 15 min, refuse for 15 min with the same generic error (SEC-07).
- MFA within one release after Neon Auth ships it (SEC-06).

**Alternatives.** Self-hosted Better Auth in the Worker on the same Neon database (same APIs and schema, full session control, owner runs and patches it). Fallback if the Neon Auth proxy fails the Phase 4 spike.

**Consequences.** SDK is beta and documented for Next.js; the proxy is the first thing the walking skeleton proves. A reported SDK issue can sign an active user out 7 days after sign-in; fails safe, watched. Owner signs in at least weekly.

## ADR-006 Hosting: Cloudflare Workers, placed near Frankfurt

**Status:** Accepted (owner, Dec 9, 2026), with PRIV-02 amended.

**Context.** App at foodjourney.levibroeksma.com, domain already on Cloudflare. Low cost at low traffic. Workers run on Cloudflare's global network; EU pinning of execution and logs (Data Localization Suite) is an Enterprise add-on.

**Decision.**
- Nuxt app (pages, API, static assets) as one Cloudflare Worker on the custom domain; separate staging and production Workers.
- Placement hint `aws:eu-central-1` runs server code in the Cloudflare data centre closest to Neon (PERF-01).
- Secrets in Cloudflare's secret store, different per environment (SEC-13). HTTPS only, HSTS and security headers at the edge (SEC-08, SEC-10).
- PRIV-02 amended: data at rest (database, auth, restore history) in the EU at Neon Frankfurt; request handling and Cloudflare request metadata may be processed outside the EU under Cloudflare's DPA. The Worker stores no data.
- App logs hold no recipe text, notes or passwords; kept ≤ 30 days (PRIV-13).

**Alternatives.** EU-region PaaS behind Cloudflare DNS (meets original PRIV-02, second provider, usually more costly at low traffic).

**Consequences.** Privacy notice names Cloudflare and possible non-EU request handling; SEC-15 reviewer checks this transfer. SSR may exceed the Workers Free plan's CPU limit; plan chosen from walking-skeleton measurements. Upgrade path if commercial: Data Localization Suite or an EU platform, no code change.

## ADR-007 Media storage: deferred, EU-pinned object storage when photos arrive

**Status:** Accepted (owner, Dec 14, 2026), with photo visibility and metadata rules added.

**Context.** Photos are Won't for the MVP; photo slot (reference + required alt text) reserved on each recipe version.

**Decision.** No media storage in the MVP. When photos enter scope: Cloudflare R2 with EU jurisdiction or Neon Object Storage in Frankfurt, chosen then on cost, deletion and backup. Photos deleted with their recipe (PRIV-03, PRIV-06) and included in the export.
- Photos follow recipe visibility: a photo on a recipe's current version is public with it; photos on older versions are owner-only and served only to the owner's session.
- Location (GPS) and other metadata are stripped from every photo on upload, before it is stored.

**Consequences.** Nothing to build now; photos later = a new storage adapter plus an upload route.

## Neon points from the NFRs (settled)

| Point | Finding | Decision |
| --- | --- | --- |
| Session lifetime (SEC-02, SEC-03) | Not configurable: sessions end 7 days after last use; API, CLI and Console have no setting (neon-js #288) | Accept 7 days on trusted device; app caps untrusted at browser close / 12 h |
| Rate limiting (SEC-07) | Neon Auth limits per client address, not per account; behind a proxy it sees the server's address (neon-js #275) | App-level throttle: 5 failures per account in 15 min, then 15 min wait |
| Same EU region | Neon Auth runs in the database's region; project in Frankfurt | Confirmed |

Session and rate-limit findings rest on Neon issue reports and developer tests, not Neon docs; rechecked in the Phase 4 walking skeleton.

## Changes to the NFRs

- PRIV-02: data at rest in the EU; request handling may run on Cloudflare's global network under its DPA.
- SEC-02: trusted-device session ends 7 days after last use, not 30 days.
- SEC-03, SEC-07: enforced by the app; Phase 2 checks done.

## Open points

- Prove the Neon Auth proxy on Nuxt and Workers early in Phase 4; fallback self-hosted Better Auth.
- Confirm strict CSP without inline script (SEC-10) works with Nuxt SSR via nonces or hashes.
- Choose the Workers plan from walking-skeleton CPU measurements.

## Sources

- Neon: Managed Better Auth best practices — https://neon.com/docs/neon-auth/best-practices
- Neon: Managed Better Auth roadmap — https://neon.com/docs/auth/roadmap.md
- Neon: Regions — https://neon.com/docs/introduction/regions
- neon-js issues #288, #275, #234 — https://github.com/neondatabase/neon-js/issues
- Cloudflare: Workers placement — https://developers.cloudflare.com/workers/configuration/placement/
- Cloudflare: Data Localization Suite — https://www.cloudflare.com/data-localization/
- Cloudflare: Data Localization product compatibility — https://developers.cloudflare.com/data-localization/compatibility
