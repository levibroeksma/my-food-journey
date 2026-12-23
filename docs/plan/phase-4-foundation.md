# My Food Journey — Phase 4 Foundation Plan

> Snapshot of the live plan doc, saved Dec 19, 2026. The live doc is the source of truth: https://claude.ai/artifact/4RURSuN2bxGdRAViPJThZs
> Roadmap: Phase 4, task 1 (foundation and walking skeleton). Inputs: roadmap, ADR-001 to ADR-007, data model, route list, privacy and security checklist, threat model, NFRs (SEC, PERF-06, AV), design system. G3 passed Dec 19, 2026. Not a security sign-off: infrastructure and auth choices need the owner's validation; the independent review stays open (R9).

## Summary

Phase 4 ends at G4: a change merged to `main` in `levibroeksma/my-food-journey` reaches staging automatically with every CI check green, and the owner can sign in on staging through the Neon Auth proxy and see one empty library page. The build runs in a Claude Code cloud session opened by the owner, from the handoff prompt and the repo's `CLAUDE.md`; the agent holds dev values only and never deploys (N7). The first build step is the Neon Auth proxy spike; a failed must-pass check stops the agent and the owner decides on the ADR-005 fallback.

| # | Point | Decision (owner, Dec 19, 2026) |
| --- | --- | --- |
| F1 | Who builds | Claude Code cloud session opened by the owner, from this plan's handoff prompt and the repo's `CLAUDE.md`; the planning chat has no network access |
| F2 | Repository | Existing public repo `levibroeksma/my-food-journey`; trunk-based, short-lived branches |
| F3 | Pull-request review | `main` protected: PRs only, all required checks green, linear history, no force-push, no required approval; agents open PRs, only the owner merges after reading the diff |
| F4 | Staging access | Behind Cloudflare Access: owner by one-time PIN, CI by a service token; opening it to beta testers decided in Phase 6 |
| F5 | Local and agent database | One Neon `dev` branch, child of `staging` (invented data only), created by the owner; CI uses a throwaway Postgres container and holds no Neon API key |
| F6 | Production | Wired, not deployed: Worker, roles, secrets and the approval-gated deploy job set up and proven with a dry run; first real deploy in Phase 7 |
| F7 | MFA (N3, PT-11) | Done on GitHub; still needed on Cloudflare, Neon and the registrar before G4 |
| F8 | Spike fails a must-pass check | Agent stops and reports with evidence; owner decides; ADR-005 updated before any fallback code |
| F9 | Deferred G3 accessibility check | In Phase 4 on a dev-only components page; tests with cooks at the end of Phase 5 iteration 1; copy review once everything is built |

## What changed at Neon and Cloudflare since the ADRs

Neon still ships no server SDK for Nuxt, so the auth proxy is a hand-written Nitro route. Checked against vendor docs on Dec 19, 2026; the agent re-checks at the start of the spike.

| Topic | Finding | Effect on Phase 4 |
| --- | --- | --- |
| Name and version | Neon Auth is now documented as Managed Better Auth, running Better Auth 1.7.12; `@neon/auth` 0.8.1+ or a Better Auth client 1.7+. One older Neon page still says 1.4.18 | Pin the version Neon documents on the day; record it in ADR-005 |
| Server SDK | Only `@neon/auth/next/server` (Next.js) with `auth.handler()` and `NEON_AUTH_COOKIE_SECRET`. "Standalone frontend + backend" is coming soon, not supported | The Nitro proxy reproduces the Next.js handler (source in `neondatabase/neon-js`); main spike risk |
| Branches | Auth data lives in `neon_auth` and branches with the database; each branch has its own Auth URL; sessions don't cross branches | Auth enabled separately on `staging` and `production`; `dev` inherits staging's invented owner |
| MFA | Still "coming soon" | R1 unchanged; SEC-06 checked again at G4 |
| Server-side user management | Neon API and the Admin plugin listed as supported; deletion calls not specified | Spike check S4 |
| Trusted origins | "Trusted domains (redirect allowlist)" supported | Spike check S3 |
| Nuxt on Workers | Preset `cloudflare_module`, `nodejs_compat`, assets from `.output/public`; Nitro `scheduledTasks` generate Cron Triggers | Matches ADR-003, route list R5 |
| Secret scanning | GitHub push protection free and on by default for public repos | Turn it on; gitleaks in CI as a second layer |

## Step 0: owner setup before the agent starts

The owner does every console step (N7). The spike can start once items 1, 3 and 5 are done; items 2 and 4 are needed before the first staging deploy.

1. **MFA (N3, PT-11).** MFA with offline recovery codes on Cloudflare, Neon and the registrar (GitHub done).
2. **GitHub repo.** Secret scanning, push protection, Dependabot alerts and security updates, private vulnerability reporting on. Ruleset on `main` (F3) with the eight required checks. Workflow token read-only by default; Actions may not create or approve PRs; require SHA-pinned actions if offered (N2). Environments `staging` and `production` (both from `main` only; `production` requires the owner's approval).
3. **Neon (Frankfurt).** Create the `staging` root branch; enable Managed Better Auth on `staging` and `production`, sign-up off, email verification off; create the invented staging owner (unused mail alias, ≥ 15-char password); create `dev` as a child of `staging`. Once PR 3 lands, run `db/roles/bootstrap.sql` as `neondb_owner` on `staging` and `production`, then reset both role passwords on `dev`. Set the autoscaling maximum (N4); scale to zero stays on until PERF-03 is measured.
4. **Cloudflare.** Access application for `staging.foodjourney.levibroeksma.com` (owner by one-time PIN, a CI service token). CI deploy token: Account › Workers Scripts › Edit. Cache-purge tokens per environment: Zone › Cache Purge (N1). Usage notifications on (N4). Workers plan from skeleton CPU measurements (ADR-006).
5. **Claude Code cloud session environment.** Network reaching npm, GitHub and `*.neon.tech` (check its allowlist). Environment variables: `dev` values only.

## Step 1: Neon Auth proxy spike

Proves on a production build under `wrangler dev`, against `dev`, that a Nitro route can proxy Neon's auth with a first-party cookie. Branch `spike/neon-auth-proxy`; report `docs/spikes/neon-auth-proxy.md` with commands, status codes and headers (values redacted). Passing spike code becomes the skeleton's auth code.

| ID | Must-pass check | Pass when | Traces to |
| --- | --- | --- | --- |
| S1 | Proxy on Workers | Sign-in through the Nitro route works; only first-party cookies, `Secure`, `HttpOnly`, `SameSite=Lax`, `__Secure-` where allowed; `get-session` works on the next request and during SSR | ADR-005, SEC-09, CK-01 |
| S2 | Sign-up refused | Every `/api/auth/**` path outside the four allowed returns 404; sign-up straight at the Auth URL is refused by Neon | SEC-01, AU-01, RA-08 |
| S3 | Trusted origins | App `Origin` succeeds; a foreign `Origin` is refused by the proxy and by Neon | AU-12, TM-07 |
| S4 | Server-side user deletion | Worker code deletes a throwaway user on `dev` and its sessions stop working; record the credential needed and its reach | US-21, P1, PRIV-06 |

Record, don't stop: every cookie with lifetime and flags (CK-01, CK-02); whether "remember me" is recorded, else add `session_policy` (AU-04, SEC-03); lifetime after last use, sign-out revocation, change-password revoking other sessions, new token at sign-in (AU-03, AU-11, AU-14); hash algorithm and expired-session cleanup (DI-02, DI-03); which address Neon's rate limit sees (neon-js #275); interactive transactions over the WebSocket driver (ADR-003); the Nitro task under `wrangler dev --test-scheduled` (R5).

Stop rule: on a failed S-check, push the branch, write the report with evidence and the fallback's cost, open a draft PR and stop. The owner decides; ADR-005 is updated before any self-hosted Better Auth code.

## Repository layout and conventions

```
app/                      pages, layouts, middleware, Vue wrappers of design-system classes
  assets/design-system/   bundle.css and tokens copied from the live design system
server/
  api/auth/[...path].ts   Neon Auth proxy, allowlist of 4 paths
  api/me.get.ts           OwnerSession
  api/health.get.ts       HealthPublic / HealthDetail
  tasks/purge/daily.ts    purge:daily (skeleton: writes a job_run row only)
  utils/                  db, session, owner check, ApiError
shared/schemas/           Zod: the single definition of every shape
db/
  schema/                 Drizzle schema (casing: snake_case)
  migrations/             generated SQL plus raw SQL for checks and triggers
  roles/                  one-off role bootstrap SQL, run by the owner per branch
  seed/                   invented staging seed
tests/                    unit/, integration/, e2e/, a11y/
docs/                     plan/, spikes/, runbooks/
.github/                  workflows/, dependabot.yml
CLAUDE.md  README.md  nuxt.config.ts  wrangler.jsonc  drizzle.config.ts  .nvmrc  .env.example
```

- Current Node LTS pinned in `.nvmrc` and `engines`; npm with committed lockfile and `npm ci` (N2); TypeScript strict.
- `@nuxt/eslint` + Prettier; `vue/no-v-html` error (OP-03); no raw SQL outside `db/` (OP-04).
- Short-lived `feat/`, `fix/`, `chore/`, `spike/` branches; squash merge; PR template (dependencies, IDs touched, screenshots).
- UI only from `mfj-` classes, wrapped never restyled; Lucide pinned and names checked; font self-hosted (PT-05).
- Phase 4 tables: `account`, `library`, `job_run`; the other tables, the sign-in throttle (SEC-07) and the lockout alert (N5) come in Phase 5 iteration 1, before real recipes.

## CI pipeline and deploy workflows

`ci.yml` runs on every PR and push to `main` with no secrets; `deploy-staging.yml` runs after `ci.yml` passes on `main`; `deploy-production.yml` runs by manual dispatch after owner approval. Actions pinned by SHA, `npm ci` everywhere, read-only tokens by default (N2).

| Job (`ci.yml`) | What it runs | Fails when | Traces to |
| --- | --- | --- | --- |
| `lint` | ESLint, Prettier, actionlint and zizmor | Any error | OP-03, N2 |
| `typecheck` | `nuxi typecheck` | Any type error | ADR-002 |
| `test-unit` | Vitest | Any failure | Phase 6 base |
| `test-integration` | Vitest on a Postgres container: role bootstrap, migrations as migrator, tests as app role | Any failure, or the app role can run DDL or write the `neon_auth` stand-in | OP-07, SEC-12 |
| `build-size` | `nuxt build` (`cloudflare_module`) + size budget | Recipe-view JS > 150 KB or page > 250 KB compressed; Phase 4 measures `/sign-in` and `/library` | PERF-06 |
| `e2e-a11y` | Playwright on `wrangler dev`; axe-core on `/sign-in` and the components page | A failure, or any serious/critical axe issue | A11Y-01, RA-01, AU-01 |
| `deps` | `npm audit --audit-level=high`; dependency review on PRs | Known high/critical vulnerability | SEC-14, OP-08 |
| `secrets` | gitleaks (PR diff; full history on `main`) | Any finding | SEC-13, OP-06 |

All eight are required checks. Dependabot opens weekly npm and Actions PRs (N2).

`deploy-staging.yml` (environment `staging`): build → migrations on `staging` as migrator → `wrangler deploy --env staging` → smoke tests through Access: `/api/health` 200, sign-up 404, staging owner signs in and `/api/me` 200, security headers (SEC-08, SEC-10). Rollback (`wrangler rollback`, AV-06) tried in Phase 7.

`deploy-production.yml` (environment `production`, owner approval): same steps; in Phase 4 a dry run only (F6): approval, build, `wrangler deploy --env production --dry-run`, pending migrations listed, not applied.

## Environments and secrets

| Environment | Runs where | Neon branch | Reached at | Who can reach it |
| --- | --- | --- | --- | --- |
| Local and agent | Owner's machine or the cloud session | `dev` | `localhost` | The developer |
| CI | GitHub Actions | None; Postgres container | `wrangler dev` in the job | Nobody outside the job |
| Staging | Worker `mfj-staging` | `staging` | `staging.foodjourney.levibroeksma.com` | Owner and CI through Access |
| Production | Worker `mfj-production`, not deployed until Phase 7 | `production` | `foodjourney.levibroeksma.com` | Public from Phase 7 |

`wrangler.jsonc`: `env.staging` and `env.production`; `workers_dev` and preview URLs off so nothing bypasses Access; placement hint near `aws-eu-central-1` (ADR-006); logs 7 days, no Logpush (CK-09); purge Cron Trigger on both.

| Secret | Stored in | Set by | Environments | Arrives |
| --- | --- | --- | --- | --- |
| `DATABASE_URL` (app role, pooled) | Worker secret | Owner | staging, production | Phase 4 |
| `NEON_AUTH_URL` | Worker secret | Owner | staging, production | Phase 4 |
| `NEON_AUTH_COOKIE_SECRET` (≥ 32 chars) | Worker secret | Owner | staging, production | Phase 4 |
| `MONITOR_TOKEN` | Worker secret | Owner | staging, production | Phase 4 |
| User-deletion credential | Worker secret | Owner | staging, production | After S4 |
| `THROTTLE_KEY` | Worker secret | Owner | staging, production | Phase 5 iteration 1 |
| `CACHE_PURGE_TOKEN` | Worker secret | Owner | staging, production | Phase 5, with N1 |
| `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` | GitHub environment secret | Owner | staging, production | Phase 4 |
| `MIGRATION_DATABASE_URL` (migrator, direct) | GitHub environment secret | Owner | staging, production | Phase 4 |
| `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET` | GitHub environment secret | Owner | staging | Phase 4 |
| `SMOKE_OWNER_EMAIL`, `SMOKE_OWNER_PASSWORD` | GitHub environment secret | Owner | staging | Phase 4 |
| `dev` values | Git-ignored `.env` or cloud session variables | Owner | local and agent | Phase 4 |

No repository-level secrets; `ci.yml` gets none; `.env.example` lists names only. Leaks are handled by the SEC-16 runbook.

## Database roles and migrations

| Role | Owns or may | May not | Used by |
| --- | --- | --- | --- |
| `mfj_migrator` | Owns schema `app` and the migrations table; DDL in `app`; default privileges to `mfj_app` | Touch `neon_auth` | Deploy workflows, staging reset |
| `mfj_app` | `USAGE` on `app`; `SELECT`, `INSERT`, `UPDATE`, `DELETE` on its tables and sequences | `CREATE`, DDL, any right on `neon_auth` or `public` | The Worker |
| `neondb_owner` | Everything | — | The owner, once per branch, for `db/roles/bootstrap.sql` |

`dev` inherits both roles from `staging`; their passwords are reset on `dev`. CI proves the "may not" column.

1. Schema change = Drizzle schema edit + `drizzle-kit generate`; checks, triggers and partial indexes added to the same SQL by hand; SQL committed and reviewed.
2. Forward-only; destructive changes as expand, then contract.
3. CI applies all migrations to an empty container; staging on deploy; production after approval.
4. Risky migrations rehearsed by the owner on a short-lived production branch, deleted within 24 h; never given to agents (ADR-004).
5. `reset-staging.yml` (manual) empties `app` on `staging` and loads `db/seed/` (PT-06).

## Walking skeleton scope and build order

1. **Spike** (`spike/neon-auth-proxy`): continue only when S1–S4 pass.
2. **Scaffold**: Nuxt, TS strict, ESLint, Prettier, `CLAUDE.md`, `README.md`, `.nvmrc`, `.env.example`, PR template, Dependabot, `ci.yml` with `lint`, `typecheck`, `test-unit`, `deps`, `secrets`.
3. **Database**: Drizzle over the Neon serverless driver, `db/roles/bootstrap.sql`, migrations for `account`, `library`, `job_run`, the invented seed (links the staging owner's auth user ID to an `account` row), `test-integration`.
4. **Sign-in**: proxy (4 paths, else 404); `/sign-in` with "keep me signed in" and same-site `?next` (RA-01); `GET /api/me`; owner check (AU-02, same 401 for anyone else); sign-out with `Clear-Site-Data: "cache"`; `/` redirect; empty SSR `/library` with `noindex`, `private, no-store`, `Vary: Cookie` (AU-15).
5. **Edge and operations**: strict CSP with nonces or hashes (SEC-10), HSTS (SEC-08), 405 on wrong methods (RA-22), `/api/health` with monitor detail (RA-19), `purge:daily` writing `job_run`.
6. **Design system and accessibility**: `bundle.css`, tokens, font, Lucide, `mfj:theme`, dev-only components page, `build-size`, `e2e-a11y`.
7. **Deploy**: `wrangler.jsonc`, `deploy-staging.yml` with smoke tests, `reset-staging.yml`, `deploy-production.yml` dry run.

The empty `/library` page shows the AppBar, an empty state and Sign out from design-system components; its words wait for the copy review.

## Deferred G3 items

| Item | When | Where | Done when |
| --- | --- | --- | --- |
| Browser accessibility check of the components | Phase 4, PR 6 | Dev-only components page on `localhost` | Owner's manual pass at 320 px, 200% text and a 24px default font, light and dark: `danger` on `danger-tint`, focus, target sizes (A11Y-03, -05, -06, -09); axe clean; fixes in the live design system first |
| Tests with 3–5 cooks | End of Phase 5 iteration 1 | Real recipe screens, on staging (Access entries for the cooks) or on the owner's device | Notes recorded and triaged |
| Copy review | Once everything is built | All screens and components | Owner reviewed every text |

## G4 exit checklist

- [ ] MFA with offline recovery codes on GitHub, Cloudflare, Neon and the registrar (N3, PT-11)
- [ ] Spike report merged; S1–S4 passed; ADR-005 and the checklist updated (R6 revisited)
- [ ] `main` ruleset with eight required checks; secret scanning and push protection on; actions pinned by SHA (N2, OP-09)
- [ ] `mfj_app` proven unable to run DDL or touch `neon_auth`, in CI and on `staging` (OP-07)
- [ ] Staging reachable only through Access; no `*.workers.dev` address answers (F4)
- [ ] A trivial change merged to `main` reaches staging without manual steps; smoke tests pass
- [ ] Owner signs in on staging, sees the empty `/library`, signs out; sign-up returns 404 (SEC-01)
- [ ] Security headers and strict CSP verified on staging (SEC-08, SEC-10)
- [ ] Size budget measured on `/sign-in` and `/library`; font size recorded (PERF-06)
- [ ] Worker CPU per request measured; Workers plan chosen (ADR-006)
- [ ] Production dry run passed through the approval gate (F6)
- [ ] Component accessibility check done, findings fixed (F9)
- [ ] `claude/roadmap.md`, ADR-005 and this snapshot refreshed

## Open points and risks

| Risk | Why | Mitigation | Decide by |
| --- | --- | --- | --- |
| Cloudflare deploy token reaches both Workers | Tokens scope to an account, not one Worker | Environment secrets only on `main` workflows; only the owner merges; or a separate Cloudflare account for production | Before production secrets (PR 7) |
| User-deletion credential may reach every branch | If S4 needs a Neon API key, it reaches every branch | Hold it only in the production Worker; prefer a branch-scoped Admin plugin call | After the spike |
| Proxy rests on an unsupported setup | Standalone frontend + backend not yet supported by Neon | Pin versions; S1–S3 become staging smoke tests | Ongoing (R6) |
| One reviewer | Owner reviews every agent and Dependabot PR | Small PRs, required checks, `CLAUDE.md` (N7) | Accepted (R5) |

Open for later Phase 4 tasks: strict CSP with Nuxt SSR; uptime check Pro or Cron self-check (OP-10); edge rate limit on the chosen plan (N4); who reaches staging for cook tests and the Phase 6 beta.

## Sources

- Neon: About Managed Better Auth — https://neon.com/docs/auth/about.md
- Neon: Managed Better Auth roadmap — https://neon.com/docs/auth/roadmap.md
- Neon: Branching authentication — https://neon.com/docs/auth/branching-authentication.md
- Neon: Next.js server SDK — https://neon.com/docs/auth/reference/nextjs-server.md
- Cloudflare: Nuxt on Workers — https://developers.cloudflare.com/workers/frameworks/framework-guides/nuxt
- Nitro: Cloudflare provider — https://nitro.build/deploy/providers/cloudflare
- GitHub: Push protection — https://docs.github.com/code-security/secret-scanning/push-protection-for-repositories-and-organizations
