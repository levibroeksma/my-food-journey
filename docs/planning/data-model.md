# My Food Journey — Logical Data Model

> Snapshot of the live data model doc, saved Dec 15, 2026 (public-by-default scope change applied; `pending_auth_deletion` and purge retry added for P1 after the SEC-15 review). The live doc is the source of truth: https://claude.ai/artifact/M6CECZtepS22a9q7TwpfeL
> Roadmap: Phase 2, task 2. Inputs: ADRs (claude/adrs.md), domain model, user stories US-01 to US-30 (frozen at G1), NFRs. Status: draft for G2.
> Amended Dec 15, 2026 (Phase 3 task 2, owner decision, G1 re-passed for US-04 on Dec 19, 2026): `tool.need` added; export minor schemaVersion bump. The live doc has this change (Dec 19, 2026).
> Amendments made in this task: US-03, US-23 and domain principle 7 / Ingredient line now say quantities are stored as a number plus the unit entered (live docs updated Dec 9, 2026; the project snapshots claude/user-stories.md and claude/domain-model.md still show the old "stored exactly as entered" wording until their next refresh).

## Summary

22 Postgres tables in schema `app`: 8 for account, library and organisation; 5 for fully relational version snapshots; 4 for the shared ingredient catalogue; 2 fixed lists; 3 for operations. (The table-groups diagram in the live doc still shows 21 tables.) All owner data cascades from one `library` row. Visitors keep the same Zod domain shapes in localStorage; the export file uses those shapes too.

| # | Point | Decision (owner, Dec 9, 2026) |
| --- | --- | --- |
| Q1 | Version snapshot storage | Fully relational: version row + child tables for lines, tools, steps, dietary labels |
| Q2 | Primary keys | UUIDv7, created by the app (browser or server) |
| Q3 | Quantities | Number + unit as entered (1½ cup → 1.5 + `cup`); typed text not kept. Amends US-03, US-23, domain principle 7 |
| Q4 | Link to Neon Auth | Loose reference `account.auth_user_id`, unique, no FK into `neon_auth` |
| Q5 | Sign-in throttle | HMAC keyed hashes of email and client address; rows deleted after 24 h |
| Q6 | Search and tag filter | In the browser over one cached library index |
| Q7 | Import | Into an empty library only, keeping every ID |
| Q8 | Recipe visibility | No column: every active recipe is public, current version only (scope change Dec 14, 2026, threat model T1). Showcase index on (library_id) WHERE state = 'active' |

## Conventions

- Schema `app`; `neon_auth` never written directly. Drizzle SQL migrations in repo; triggers/checks as raw SQL in the same files.
- singular snake_case tables/columns; Drizzle `casing: 'snake_case'`.
- `id uuid` (UUIDv7, app-generated) for entities; ordered version children keyed `(recipe_version_id, position)`, position 1..n without gaps.
- All timestamps `timestamptz(3)` UTC.
- Small state sets: `text` + CHECK. Data-carrying sets (units, dietary labels): seeded lookup tables + FKs.
- Every free-text column has a length CHECK matching Zod; empty optional text is NULL.
- Library-owned data ON DELETE CASCADE; references to catalogue and fixed lists ON DELETE RESTRICT; copied-from link ON DELETE SET NULL.
- Join tables carry `library_id` with composite FKs to `(library_id, id)` on both sides (same-library guard).
- Zod is the source of truth for shapes; server adapter maps rows ↔ Zod shapes; CI checks limits and sets agree.

## Tables

**account**: id; auth_user_id text not null unique; display_name 1–80; created_at.

**library**: id; account_id unique FK account cascade; unit_system in (metric, imperial) default metric; created_at, updated_at. Kind is not a column (server rows are always kind account; Zod shape carries `kind`).

**recipe**: id (also unique (library_id, id)); library_id FK cascade; state in (active, trashed) default active (every active recipe is public; no visibility column); trashed_at not null exactly when trashed; source_type null or in (family, cookbook, magazine, website, person, own_creation, other); source_title 1–200; source_url ≤ 2,048, http(s); source_credit 1–200 (source fields null when type null); copied_from_recipe_id FK recipe ON DELETE SET NULL; copied_from_version_number ≥1, copied_from_title, copied_from_owner, copied_at (all or none); created_at, updated_at. Trigger makes copied-from value columns write-once. Current version = highest number (not stored).

**recipe_version**: id; recipe_id FK cascade; number ≥1, unique (recipe_id, number); origin in (created, edited, restored, copied); restored_from_number set exactly when restored; change_note 1–200 or null; title 1–200; servings 1–1,000; prep_minutes, cook_minutes null or 0–1,440; story null or 1–20,000; created_at.

**ingredient_line** PK (recipe_version_id, position): quantity numeric(10,4) null or > 0; unit_code null FK unit restrict; ingredient_id not null FK ingredient restrict; note 1–200 or null. Shown as common fractions (⅛ ¼ ⅓ ½ ⅔ ¾) within 0.005.

**tool** PK (recipe_version_id, position): name 1–100, note 1–200 or null, need text not null default 'essential' CHECK in (essential, optional).
**step** PK (recipe_version_id, position): instruction 1–2,000, timer_minutes 1–1,440 or null.
**recipe_version_dietary_label** PK (recipe_version_id, label_code), FK dietary_label restrict.

Immutability trigger: no UPDATE on recipe_version, tool, step, labels; ingredient_line allows only ingredient_id updates (catalogue merge). Rows leave only by cascade from recipe.

Saving a version (one transaction): request carries base version number; no change → no version; new catalogue entries created; insert version number base+1 and child rows; unique (recipe_id, number) conflict → editor told to reload. Restore and copy use the same path (origin restored/copied); copy writes a new recipe + version 1.

**ingredient**: id, created_at, updated_at. No owner/creator column.
**ingredient_name** PK (ingredient_id, language): language in (en); singular 1–80; plural 1–80.
**ingredient_match_key** PK (language, match_key): ingredient_id FK cascade (indexed); form in (singular, plural). One row per distinct key form, so no two entries can match the same word, irregular plurals included.
**ingredient_redirect**: from_id PK (no FK), to_id FK ingredient cascade, created_at. Written on merge.

Match key (shared TS function): NFKD, strip marks, lowercase, trim, collapse spaces, strip regular English plural (-ies→y, -oes→o, -es after s/x/z/ch/sh, else -s); typed name matched on bare and stripped forms.
Operations: new entry on save inside the version transaction (key clash → re-read and link); correct name replaces key rows; merge A into B = repoint lines, add redirect A→B and repoint redirects to A, delete A; remove refused by RESTRICT while any version uses it; admin count = count(distinct recipe) via ingredient_line index. Suggestions run in the browser over the cached catalogue. Density and photo added by migration when in scope (no empty columns now).

**unit** (seeded, mirrored as TS constant, CI equality test): code PK, dimension, system, base_factor (g or ml), converts, sort_order.
g 1 g; kg 1,000 g; oz 28.349523125 g; lb 453.59237 g; ml 1; l 1,000 ml; cup 240 ml (US legal); fl_oz 29.5735295625 ml; tsp 5 ml and tbsp 15 ml (never converted); piece, pinch, clove, can, bunch (count, never converted). Display words in language strings.
**dietary_label**: code PK (nut_free, gluten_free, dairy_free, vegetarian, vegan), sort_order.

**tag**: id; library_id FK cascade; label 1–40; label_key (lowercase, accents stripped); unique (library_id, label_key), unique (library_id, id).
**recipe_tag** PK (recipe_id, tag_id): library_id; composite FKs to recipe and tag, cascade; index tag_id. Tag deleted with its last link; daily sweep for orphans.
**note**: id; recipe_id FK cascade; text 1–5,000; written_at_version_number ≥1; created_at, updated_at.
**collection**: id; library_id FK cascade; name 1–60; name_key; unique (library_id, name_key), unique (library_id, id).
**collection_item** PK (collection_id, recipe_id): library_id; composite FKs cascade; position ≥1; unique (collection_id, position) deferrable; index recipe_id. Gaps allowed; trashed recipes hidden by query.

**auth_throttle** PK (kind, key_hash): kind in (account, address); key_hash bytea HMAC-SHA-256 with THROTTLE_KEY secret; window_start; failures; blocked_until; updated_at (indexed). Email trimmed+lowercased; address from CF-Connecting-IP, IPv6 cut to /64. Blocked → generic error without calling Neon Auth; 5 failures in 15 min → 15 min block; success deletes account row; rows purged after 24 h; delete my data removes all.

**job_run**: id, job, started_at, finished_at, ok, counts jsonb (no content). Health route reports last successful purge; none in 26 h alerts owner.

**pending_auth_deletion** (P1, DI-11): auth_user_id text PK, created_at, attempts integer, last_attempt_at. Written in the delete-my-data transaction, removed once the Neon Auth user is deleted. Holds no other personal data.

## Daily purge (Cloudflare Cron Trigger)

1. Delete recipes trashed > 30 days ago (cascade; copies keep copied-from text, link set null).
2. Delete orphan tags. 3. Delete throttle rows > 24 h. 4. Delete job_run rows > 30 days. 5. Retry the Neon Auth user deletion for every pending_auth_deletion row; delete the row on success; a row older than 26 h alerts the owner (EX-08, AV-04).
Unused catalogue entries stay. Empty trash = step 1 for the owner's library with no age limit (fresh sign-in). Delete my data = one transaction deleting library (cascade), account and throttle rows and writing a pending_auth_deletion row; then the Neon Auth user via Neon Auth, and the row is removed. If the Neon Auth call fails, step 5 retries it; with no account row every sign-in gets the generic 401. Catalogue stays.

## Browser adapter (localStorage)

Stores the export-format Zod shapes: `mfj:meta` (schemaVersion), `mfj:library` (id, kind browser, unitSystem, tags, collections with ordered recipe IDs, own ingredients), `mfj:recipe:<id>` (one recipe: state, source, copied-from, tag IDs, notes and all versions), `mfj:kitchen:<recipeId>` (step and ticks, 12 h expiry). Same UUIDv7 IDs, numeric quantities, positions, version rules. Zod-validated and migrated on load; failing keys kept and flagged. Lines point to shared entries or own entries; on catalogue refresh redirects are followed, own entries whose key now exists in the shared catalogue are absorbed, vanished shared entries become own entries. Search/filter via in-memory index (same code as owner). Trash purged on load. Delete all showcase data removes every `mfj:` key. Owner's offline copy is in the service worker cache, not localStorage.

## Export and import

One UTF-8 JSON file: schemaVersion (semver), exportedAt, account {displayName, email}, library {id, unitSystem, tags, collections, recipes [state, trashedAt, source, copiedFrom, tagIds, notes, versions [number, origin, title, …, ingredientLines {quantity, unit, ingredientId, note}, tools, steps, dietaryLabels]]}, ingredients [id, names]. JSON Schema generated from the Zod export schema; the browser adapter uses the same library shape.
Export: ~10 queries filtered by library; includes trashed, all versions, notes, tags, collections, unit setting, used catalogue entries; stable order (IDs, numbers, array order for positions); ISO 8601 UTC ms timestamps; fresh sign-in.
Tools carry {name, note, need}; adding `need` is a minor schemaVersion bump, and importing an earlier minor sets every tool to essential (PRIV-09).
Import (one transaction): ≤ 10 MB; empty library only; same major → migrate forward, other major refused; Zod + invariants; ingredients follow redirect, else match by key, else insert with file ID; all other IDs kept; dangling copiedFrom.recipeId → null; trashedAt kept so the 30-day clock continues. A = B holds while the used catalogue entries are unchanged; CI fixture runs on a fresh database.

## Indexes

account unique auth_user_id; library unique account_id; recipe (library_id, state), partial (library_id) WHERE state = 'active' (showcase: current version only, never notes, version history, change notes, collections or copied-from), partial (trashed_at) WHERE trashed, copied_from_recipe_id, unique (library_id, id); recipe_version unique (recipe_id, number); ingredient_line ingredient_id; ingredient_match_key ingredient_id; ingredient_redirect to_id; tag unique (library_id, label_key) and (library_id, id); recipe_tag tag_id; note recipe_id; collection unique (library_id, name_key) and (library_id, id); collection_item unique (collection_id, position) deferrable, recipe_id; auth_throttle updated_at; job_run (job, started_at). No search indexes (search runs in the browser).

## Open points

- Neon Auth server-side user deletion for US-21 (Phase 4 spike; fallback self-hosted Better Auth).
- Whether Neon Auth sessions record "remember me" for the SEC-03 12 h cap; else add a `session_policy` table.
- Interactive transactions need the Neon serverless driver over WebSockets in the Worker (walking skeleton, ADR-003).

- Drizzle `numeric` ↔ number mapping with 4 decimals; covered by the round-trip fixture.
- Export CPU on Workers for the PRIV-10 case; measure with the Workers plan choice.
