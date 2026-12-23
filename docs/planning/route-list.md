# My Food Journey — Route List

> Snapshot of the live route list doc, saved Dec 15, 2026 (public-by-default scope change applied; R10 and R11 added after the SEC-15 review). The live doc is the source of truth: https://claude.ai/artifact/7tHFCBMaSvmaMCoUSLrp2v
> Roadmap: Phase 2, task 3. Inputs: ADRs (claude/adrs.md), logical data model (claude/data-model.md), user stories US-01 to US-30 (frozen at G1), NFRs. Status: draft for G2.

## Summary

29 page routes, 44 server routes and one scheduled task, all in one Cloudflare Worker over Neon Frankfurt.

| Group | Routes | Auth |
| --- | --- | --- |
| Pages | 29 | public / owner |
| Auth proxy | 5 (4 proxied + `/api/me`); every other `/api/auth/**` path 404 | public / owner / fresh |
| Owner library API | 24 | owner; empty trash fresh |
| Catalogue | 1 public + 4 owner admin | public / owner |
| Showcase and demo | 6 (incl. `/sitemap.xml`) | public, GET only |
| Export, import, delete my data | 3 | fresh / owner / fresh |
| Health | 1 | public, details with monitor token |
| Daily purge | Cron Trigger, no HTTP route | scheduled handler |

| # | Point | Decision (owner, Dec 9, 2026) |
| --- | --- | --- |
| R1 | Page URLs | `/showcase/**` (SSR, indexable), `/my/**` (visitor browser library, client-only, noindex), `/library/**` (owner, SSR, signed in) |
| R2 | Showcase recipe URL | UUID + title slug; UUID decides; stale slug → 301; no new column |
| R3 | Demo social data | Read-only `GET /api/demo/**`, fixed JSON, no tables |
| R4 | Import | Owner session enough; no fresh sign-in (closes data model open point) |
| R5 | Daily purge | Cron Trigger only, Nitro task `purge:daily`; no HTTP trigger |
| R6 | Health | Public status only; details with monitor bearer secret |
| R7 | Showcase fields | Source public (plus tags, story); not copied-from, notes, collections, history, change notes |
| R8 | Version number in showcase | In JSON for visitor copies (US-29); not displayed |
| R9 | Recipe visibility | Removed (scope change Dec 14, 2026, threat model T1): no Visibility schema, RecipeMetaPatch carries source only, showcase filters on active recipes. R7 unchanged |
| R10 | Delete my data, partial failure (checklist P1) | DB transaction first (library, account, throttle rows + pending_auth_deletion marker with auth user ID only), then the Neon Auth user; daily purge retries, alerts owner after 26 h; no account row → sign-in refused |
| R11 | Password recovery (checklist P2) | No forgot-password route or email; reset through the Neon Console, protected by MFA on the Neon and Cloudflare accounts |

## Conventions

Auth levels: **public** (no session); **owner** (session user = `account.auth_user_id`; untrusted session refused 12 h after start; writes need same-origin `Origin`; 401 `unauthenticated`); **fresh** (owner + session created ≤ 10 min ago; 403 `fresh_sign_in_required`; UI → `/sign-in?reason=fresh&next=…`); **monitor** (`Authorization: Bearer <MONITOR_TOKEN>`); **cron** (scheduled handler, not HTTP).

- Plural kebab-case nouns, UUIDv7 IDs, `:number` for versions; no `/v1` prefix. GET reads, POST creates/actions, PATCH in place, PUT replaces a set, DELETE removes. Client-made IDs make creates idempotent. Owner SSR pages call the server adapter directly.
- `ApiError { code, message, issues? }`: 400 `invalid_json`, 401, 403, 404 `not_found` (also for trashed/others' IDs), 409 (`version_conflict`, `name_taken`, `match_key_taken`, `in_use`, `library_not_empty`), 413 `too_large`, 422 `validation_failed`, 503 `db_unavailable`. Throttled sign-in answers like a wrong password.
- Owner API `private, no-store`, except library index and recipe (private + ETag). Catalogue and showcase: ETag, `public, max-age=60, stale-while-revalidate=86400, stale-if-error=604800` (AV-07). Edge security headers everywhere; `noindex` on `/library/**` and `/my/**`.

## Page routes

General: `/` (302 → `/library` for owner, else `/showcase`); `/sign-in` (public, noindex, `?next`, `?reason=fresh`, "keep me signed in"; US-01); `/privacy` (PRIV-14).

Showcase (public, SSR): `/showcase` (US-17, 11, 12); `/showcase/recipes/:id-:slug` (US-17, 19, 23, 25, 27–30; copy into browser library); `/showcase/recipes/:id-:slug/cook` (US-28, 05); `/showcase/demo/share/:shareId`, `/showcase/demo/profiles/:handle` (US-19, noindex).

Visitor `/my/**` (browser adapter + `GET /api/catalogue`; nothing sent; works offline): `/my`, `/my/recipes/new`, `/my/recipes/:id`, `/my/recipes/:id/edit`, `/my/recipes/:id/cook`, `/my/recipes/:id/history`, `/my/recipes/:id/versions/:number`, `/my/trash`, `/my/collections`, `/my/settings`.

Owner `/library/**` (owner, SSR; signed out → `/sign-in?next=`): `/library`, `/library/recipes/new`, `/library/recipes/:id`, `/library/recipes/:id/edit`, `/library/recipes/:id/cook`, `/library/recipes/:id/history`, `/library/recipes/:id/versions/:number`, `/library/trash`, `/library/collections`, `/library/settings` (units, export, import, delete my data, change password), `/library/catalogue` (US-24).

Print and shopping list are print styles and a dialog, not routes. Static: `/sw.js`, `/manifest.webmanifest`, `/robots.txt`, `/schemas/export/1.json`.

## Server routes

Format: method path — auth — request → response — tables — stories — NFRs. "Version tables" = recipe_version, ingredient_line, tool, step, recipe_version_dietary_label. "Catalogue writes" = ingredient, ingredient_name, ingredient_match_key inserts in the version transaction.

### Auth proxy
- POST `/api/auth/sign-in/email` — public — `SignInInput` → `OwnerSession` + cookie; 401 `invalid_credentials` — auth_throttle, account, neon_auth — US-01 — SEC-01–03, 05, 07, 09, PRIV-01
- POST `/api/auth/sign-out` — owner — → 204, `Clear-Site-Data: "cache"` — neon_auth — US-01 — SEC-02, PRIV-12
- GET `/api/auth/get-session` — public — → Better Auth session or null — neon_auth — US-01 — SEC-02, 03
- POST `/api/auth/change-password` — fresh — `ChangePasswordInput` → 204 — neon_auth — US-01 — SEC-04, 05
- any `/api/auth/**` other (incl. sign-up) — 404 — SEC-01
- GET `/api/me` — owner — → `OwnerSession` — account, library — US-01, 23 — SEC-03, 04

Sign-in: HMAC hashes of email and address (IPv6 /64); blocked → generic 401 without Neon Auth; 5 failures/15 min → 15 min block; success deletes account row; non-owner user signed out with same 401.

### Owner library API (owner)
- GET `/api/library` → `LibraryIndex` (ETag) — library, recipe, recipe_version, labels, recipe_tag, tag, collection, collection_item — US-11, 12, 16, 26 — PERF-07, AV-07
- Every version save, version restore, trash, restore from trash and `DELETE /api/trash` purges the showcase cache (US-16, threat model N1).
- PATCH `/api/library/settings` `LibrarySettingsInput` → `LibrarySettings` — library — US-23
- POST `/api/recipes` `RecipeCreateInput` → 201 `RecipeDetail` — recipe, version tables, catalogue writes — US-02–05, 22, 25
- GET `/api/recipes/:id` → `RecipeDetail` (ETag) — recipe, version tables, ingredient_name, recipe_tag, tag, note, collection_item — US-06, 09, 10, 25, 29
- PATCH `/api/recipes/:id` `RecipeMetaPatch` (source) → `RecipeDetail` — recipe — US-07
- POST `/api/recipes/:id/copy` `CopyInput` → 201 `RecipeDetail` (public, version 1 origin copied) — recipe, version tables — US-29
- POST / DELETE `/api/recipes/:id/trash` → `RecipeState` — recipe — US-08 — PRIV-03
- GET `/api/recipes/:id/versions` → `VersionHistory` — recipe_version — US-14
- POST `/api/recipes/:id/versions` `VersionSaveInput` → 201 `VersionSaveResult` / 200 unchanged / 409 `version_conflict` — version tables, catalogue writes, recipe — US-07, 09, 13, 22, 25
- GET `/api/recipes/:id/versions/:number` → `RecipeVersion` — US-14, 29
- POST `/api/recipes/:id/versions/:number/restore` `RestoreInput` → 201 `VersionSaveResult` — US-15
- PUT `/api/recipes/:id/tags` `RecipeTagsInput` → `RecipeTags` — tag, recipe_tag — US-09
- POST `/api/recipes/:id/notes` `NoteCreateInput` → 201 `Note`; PATCH `.../notes/:noteId` `NoteUpdateInput` → `Note`; DELETE → 204 — note — US-10
- POST `/api/collections` `CollectionCreateInput`; PATCH `/api/collections/:id` `CollectionRenameInput`; DELETE `/api/collections/:id`; POST `/api/collections/:id/items` `CollectionItemAddInput`; DELETE `/api/collections/:id/items/:recipeId`; PUT `/api/collections/:id/order` `CollectionOrderInput` → `Collection` — collection, collection_item — US-26. Trashed items keep their positions on reorder.
- GET `/api/trash` → `TrashList` — US-08
- DELETE `/api/trash` (fresh) → `PurgeResult` — recipe cascade, orphan tags, copies' link set null — US-08 — PRIV-03, 05, SEC-04

### Catalogue
- GET `/api/catalogue` (public) → `Catalogue` (ETag; entries + redirects) — ingredient, ingredient_name, ingredient_redirect — US-22, 18, 03 — PERF-08, PRIV-11, AV-07
- GET `/api/admin/catalogue` → `CatalogueAdminList` — + ingredient_line count — US-24
- PATCH `/api/admin/catalogue/:id` `IngredientNamesInput` → `Ingredient`; 409 `match_key_taken` — ingredient_name, ingredient_match_key — US-24
- POST `/api/admin/catalogue/:id/merge` `IngredientMergeInput` → `IngredientMergeResult` — ingredient_line, ingredient_redirect, ingredient* — US-24
- DELETE `/api/admin/catalogue/:id` → 204; 409 `in_use` — US-24

### Showcase and demo (public, GET)
Showcase routes return every active owner recipe at its current version (SEC-11); notes, collections, copied-from, history, change notes and trashed recipes never leave the server.
- `/api/showcase` → `ShowcaseIndex` — account, library, recipe (partial index on active), recipe_version, labels, recipe_tag, tag — US-17, 11, 12, 16 — SEC-11, PRIV-11, AV-07
- `/api/showcase/recipes/:id` → `ShowcaseRecipe` (incl. hidden `versionNumber`, slug); 404 when trashed or unknown — US-17, 25, 27–30
- `/sitemap.xml` — US-17
- `/api/demo/recipes/:id/social` → `DemoSocial`; `/api/demo/share-links/:shareId` → `DemoShareLink`; `/api/demo/profiles/:handle` → `DemoProfile` — no tables — US-19 — PRIV-11

### Export, import, delete my data
- GET `/api/export` (fresh) → `ExportFile` attachment — all library tables + used catalogue entries — US-20 — PRIV-07, 08, 10, SEC-04
- POST `/api/import` (owner) `ExportFile` ≤ 10 MB → 201 `ImportResult`; 409 `library_not_empty`; 413; 422 — all library tables, catalogue — US-20 — PRIV-08, 09, SEC-12
- DELETE `/api/account` (fresh) `AccountDeleteInput` → 204, `Clear-Site-Data: "cache", "cookies"` — library cascade, account, auth_throttle, pending_auth_deletion (marker, removed on success), neon_auth user — US-21 — PRIV-04–06, SEC-04. If the Neon Auth call fails, the daily purge retries it (R10).

### Purge and health
- cron `0 3 * * *` UTC, task `purge:daily` → `PurgeJobCounts` in job_run — recipe (trashed > 30 d), orphan tags, auth_throttle > 24 h, pending_auth_deletion (retry Neon Auth user deletion, delete on success, alert after 26 h), job_run > 30 d — US-08 — PRIV-03, 05, 13, SEC-07. Tests via `wrangler dev --test-scheduled`.
- GET `/api/health` — public `HealthPublic` / monitor `HealthDetail` (DB latency, last purge, `purgeOverdue` after 26 h, version); 200/503, no-store — job_run — AV-01, AV-04, PRIV-03

## Zod schemas (59, `shared/schemas`)

common: Uuid, UnitSystem, UnitCode, DietaryLabelCode, Source, ApiError · version: VersionContentInput, IngredientLineInput (`ingredient` = `{id}` or `{newEntry}`), ToolInput, StepInput, RecipeVersion, VersionHistory, VersionSaveInput, VersionSaveResult, RestoreInput · recipe: RecipeCreateInput, RecipeMetaPatch, RecipeDetail, RecipeSummary, RecipeState, CopyInput, CopiedFrom · library: LibraryIndex, LibrarySettingsInput, LibrarySettings, TrashList, PurgeResult · organise: Tag, RecipeTagsInput, RecipeTags, NoteCreateInput, NoteUpdateInput, Note, CollectionCreateInput, CollectionRenameInput, CollectionItemAddInput, CollectionOrderInput, Collection · catalogue: Catalogue, CatalogueAdminList, Ingredient, IngredientNamesInput, IngredientMergeInput, IngredientMergeResult · showcase: ShowcaseIndex, ShowcaseRecipeSummary, ShowcaseRecipe (picked from owner shapes, so owner-only fields can't be added by accident) · demo: DemoSocial, DemoShareLink, DemoProfile (`demo: true`) · transfer: ExportFile, ImportResult, AccountDeleteInput · auth: SignInInput, ChangePasswordInput, OwnerSession · ops: HealthPublic, HealthDetail, PurgeJobCounts.

## Open points

- Untrusted-device flag for the SEC-03 12 h cap: `session_policy` table if Neon Auth doesn't record `rememberMe` (Phase 4 spike).
- Better Auth trusted-origin check behind the proxy.
- Worker CPU for export (PRIV-10) and 10 MB import parse.
- Interactive transactions over the Neon WebSocket driver.

- Optional `POST /api/csp-report` if SEC-10 testing needs it.
