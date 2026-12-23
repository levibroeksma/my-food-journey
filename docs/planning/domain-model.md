# My Food Journey — Domain Model

> Snapshot of the live domain model doc, saved Dec 14, 2026. The live doc is the source of truth: https://claude.ai/artifact/LCkCLafAGdkMt5Jb8CPv8e
> Roadmap: Phase 1, activity 3 (Domain model), updated for the ingredient catalogue, the unit system and the MoSCoW freeze. Status: signed off at G1 (Dec 9, 2026). Amended Dec 14, 2026 by the public-by-default scope change (threat model, decision T1): every active recipe is public, current version only, and Recipe has no visibility. Amended Dec 15, 2026 (Phase 3 task 2, owner decision): Tool gains a need, essential (default) or optional; G1 re-passed for US-04 on Dec 19, 2026. The live doc has this change.

## Summary

Fourteen core objects, grouped around one rule: a Recipe is a stable identity, and everything you cook from lives in immutable Recipe versions. All 30 user stories (US-01 to US-30) are covered; the open points from the user stories and the roadmap's ingredients-and-units decisions are settled.

- Scope: domain level only. Storage, identifiers and the logical data model are Phase 2.
- Changes from the roadmap draft: Library added as the owning root, Source and Copied-from reference added, Dietary label split from Tag, trash state on Recipe, photo slot reserved, social objects named for the demo, shared ingredient catalogue and fixed unit list added.

## Modelling principles

1. What you cook from is versioned; how you organise it is not. Title, servings, times, ingredients, tools, steps, dietary labels, story and photo sit in a Recipe version. Tags, notes, source, copied-from, trash state and collection membership sit on the Recipe and change without a version.
2. Versions are full, immutable snapshots. Edit, restore and copy create a new version. The current version is always the newest.
3. Every recipe belongs to exactly one Library: the owner's account library or a visitor's browser library. Storage per kind is a Phase 2 adapter choice.
4. Recipes are public; owner-only parts stay owner-only. Every active owner recipe is public in its current version. Notes, version history, change notes, collections, copied-from and the trash never leave their library except in the owner's export; showcase, share links, demo data and copies never carry notes.
5. Minimal personal data: only the Account and free text a cook types (notes, source credit, story).
6. One shared ingredient catalogue. Ingredients are the only thing shared between libraries; a browser library can add entries of its own, which stay in that browser.
7. Amounts are stored as entered. Metric and imperial conversion happens only when a recipe is shown.

## Overview

Account —has 1→ Library —0..n→ Recipe; Library —0..n→ Collection (Should) —orders→ Recipe.
Recipe —0..n→ Tag, Recipe —0..n→ Note, Recipe —1..n→ Recipe version.
Recipe version —0..n→ Ingredient line, Tool, Step; 0..5 Dietary labels; reserved Photo.
Outside every library: Ingredient line —1→ Ingredient (shared catalogue, 1..n Ingredient names) and —0..1→ Unit (fixed list). The live diagram does not draw these two yet.

## Core objects

**Account** — the person who signs in; exactly one (the owner) in the MVP, no registration.
- Display name (required), sign-in identity (verification is Phase 2), created at, exactly one Library of kind account.

**Library** — root that owns everything; export and deletion work on one whole Library.
- Kind: account or browser (browser holds no personal data about the visitor); holder (Account or none); recipes 0..n incl. trashed; tags 0..n; collections 0..n; unit system metric (default) or imperial, display only; own ingredients 0..n (browser library only, never sent to the server).

**Recipe** — stable identity of one dish in one library.
- Library (fixed); versions 1..n numbered without gaps, current = highest; state active or trashed (an active recipe of the account library is public in the showcase); trashed at (final deletion 30 days later); source 0..1; copied from 0..1 (write-once); tags 0..n; notes 0..n; created at.

**Recipe version** — immutable snapshot of everything needed to cook.
- Number; created at; origin (created, edited, restored from N, copied); change note (optional; app sets "First version", "Restored from version N", "Copied from <title>"); title (required); servings (whole, ≥1); prep and cook time (optional whole minutes; total = sum); ingredient lines, tools, steps (0..n, ordered); dietary labels (0..5 of the fixed set); story (optional, collapsed); photo (reserved, always empty in MVP).

**Ingredient line** — position; quantity (optional, positive, entered as 2, 0.5, 1/2 or ½, stored as a number); unit (optional, one Unit from the fixed list, stored as entered); ingredient (required, one Ingredient from the catalogue, picked from suggestions; no match adds a new entry on save); note (optional; also holds a measure not on the unit list, such as "a handful").

**Ingredient** — one entry in the shared catalogue, one list for the whole app.
- Names 1..n Ingredient names, at most one per language (English only in the MVP); density reserved for weight-to-volume conversion, always empty in the MVP; library none for a shared entry, the browser library for a visitor's entry; created at.

**Ingredient name** — the words for one ingredient in one language; a new language is added as rows without changing the Ingredient.
- Language (en in the MVP); singular and plural (plural defaults to the regular English form, owner can correct; mass nouns use the same word twice); match key (lowercase, accents and plural ending removed; unique per language).

Catalogue rules:
- Suggestions while typing, matched ignoring case, accents and plurals. A typed name whose match key equals an entry's links to it; no duplicate. No match → new entry on save.
- Owner's new entries join the shared catalogue. Visitors get it as read-only suggestions; their entries stay in their browser library.
- The line shows the singular with no unit and quantity ≤ 1 ("1 tomato", "½ onion"), otherwise the plural ("3 tomatoes", "1 can tomatoes").
- Owner keeps the catalogue in a simple admin list: correct a name or plural, merge two entries, remove an entry no recipe uses. Unused entries otherwise stay.
- Lines point to an entry, so a corrected name or merge shows in every version; this is the only change that reaches old versions.
- Export carries the entries its recipes use; deleting my data leaves the shared catalogue (ingredient names are not personal data).

**Unit** — fixed app-defined set; cooks cannot add to it. Each unit has a singular and plural form.

| Unit | Dimension | System | Converted for display |
| --- | --- | --- | --- |
| g, kg | Weight | Metric | To oz or lb |
| oz, lb | Weight | Imperial | To g or kg |
| ml, l | Volume | Metric | To fl oz or cup |
| cup (US, 240 ml), fl oz (US, 29.57 ml) | Volume | Imperial | To ml or l |
| tsp (5 ml), tbsp (15 ml) | Volume | Both | Never |
| piece, pinch, clove, can, bunch | Count | None | Never |

Conversion rules (display only, never changes what is stored):
- The library's unit system decides how amounts are shown; metric by default.
- Other-system weight and volume units convert within their own dimension; never weight ↔ volume (density reserved for that).
- Best-sized unit: g < 1,000 ≤ kg; ml < 1,000 ≤ l; oz < 16 ≤ lb; fl oz < ¼ cup ≤ cups.
- Imperial rounded to the nearest ¼ as fractions; metric to the nearest 5 g or ml, under 10 to the nearest whole. Examples: 20 oz → 565 g; 1,500 g → 3¼ lb.
- Amounts already in the library's system, tsp, tbsp and count units show as entered; the editor always shows what was entered.
- Scaling servings (Should, US-27) scales first, then converts.

**Tool** — position; name (required); note (optional); need (essential or optional, essential by default; versioned with the rest of the tool).

**Step** — position (= step number); instruction (required); timer (optional whole minutes ≥1).

**Tag** — label unique per library, compared without case or accents, shown as first typed; exists while at least one recipe (incl. trashed) uses it.

**Dietary label** — fixed app-defined set: nut-free, gluten-free, dairy-free, vegetarian, vegan. Picked per version; the cook's claim, not computed.

**Note** — text (required); created and updated at (date shown); written at version (context only; the note stays on the recipe).

**Source** (value on Recipe) — type (family, cookbook, magazine, website, person, own creation, other); title or URL (optional; URL for website); credit (optional).

**Copied-from reference** (value on Recipe, write-once) — original recipe (may point to nothing after deletion); original version number; original title and owner as at copy time; copied at.

## Supporting and later objects

| Object | Priority | Holds | Rules |
| --- | --- | --- | --- |
| Collection | Should (US-26) | Name, library, ordered recipes | Points to recipes, not versions. Trashed recipe hidden but keeps its place; final deletion removes it. |
| Share link | Demo only in MVP | Recipe, pinned version, mode (public/unlisted), created at, revoked at | Never shows notes. |
| Profile | Demo only | Display name | Public face of an Account. |
| Like | Demo only | Profile, recipe, created at | One per profile per recipe. |
| Follow | Demo only | Follower, followed, created at | No self-follow. |
| Comment | Demo only | Profile, recipe, text, created at | Public; never mixed with Notes. |
| Photo | Won't in MVP | Image reference, alt text | Fills the reserved slot; alt text required (WCAG 2.2 AA). |

"Copied by" is derived from Copied-from references, not an object.

## Lifecycles and rules

| Action | Effect on the Recipe | New version? |
| --- | --- | --- |
| Create | New, active and public (shown in the showcase) | Version 1, "First version" |
| Edit a versioned field | — | Yes, origin edited; no change → no version |
| Edit tags, notes or source | Changed in place | No |
| Restore version N | — | Yes, "Restored from version N" |
| Move to trash | State trashed, trashed at set; everything kept; gone from the showcase | No |
| Restore from trash | Active, exactly as it was, and public again | No |
| Delete for good | After 30 days or emptying the trash: recipe, versions, notes removed; unused tags disappear | — |

**Copy rules.** A copy is a new Recipe in the copier's library. Its version 1 holds the content of the chosen version of the original, with origin copied. It takes over the Source, gets a Copied-from reference, and starts with no tags, no notes and no collections; an owner's copy is public at once, like every owner recipe. The original is never changed by a copy. In the MVP copying is a Should (US-29) and stays within one library kind: the owner copies their own recipes, and a visitor copies a showcase recipe or their own recipe into their browser library. Copying another user's recipe waits for real sharing.

**Derived views.** Scaling servings (US-27) and the shopping-list export (US-30) are worked out when shown and add no object or stored data. Kitchen mode's current step and ticked ingredients (US-28) are view state kept only in the browser, not domain data.

Invariants: every recipe has ≥1 version, versions never change or are deleted on their own; current = highest number; tags come from the recipe's own library; a trashed recipe appears only in the trash; showcase = every active recipe of the account library, current version, no notes, version history, change notes, collections, copied-from or trash; visitors cannot change the owner's recipes and their browser library is never sent to the server; export holds one whole Library (trashed marked) with its unit system and the catalogue entries its recipes use, and re-imports equal; deleting my data removes the Account and its Library, the shared catalogue stays; every ingredient line points to exactly one Ingredient (shared, or of its own browser library); match keys unique per language; conversion never changes stored quantities or units.

Story check for US-16 (Publish my library as the showcase): covered by the showcase invariant; there is no visibility field.

## Decisions

| Point | Decision |
| --- | --- |
| Source on Recipe | Optional value on Recipe (type, title or URL, credit); not versioned |
| Copied-from reference | Optional, write-once, with original title and owner as at copy time |
| Trash state | Recipe state active/trashed with trashed at; final deletion after 30 days or emptying; restore as it was |
| Dietary labels | Fixed set of five, per version, apart from free tags (restoring a version restores its labels) |
| Reserved photo | Slot on Recipe version, empty in MVP |
| Notes | Belong to the Recipe, record the version written at |
| Free tags | Belong to the Recipe, not versioned |
| Library as root | Kind account or browser; Phase 2 maps each to a storage adapter |

**Ingredients and units**

| Point | Decision |
| --- | --- |
| Ingredient catalogue | One shared catalogue, one entry per ingredient, matched without case, accents or plurals; autocomplete; unknown names added on save |
| Language | English only in the MVP; names in Ingredient name rows per language, so languages can be added without reshaping |
| Name on the line | Entry's singular or plural, chosen by quantity |
| Catalogue upkeep | Owner only, simple admin list: correct names, merge duplicates, remove unused entries |
| Visitors | Shared catalogue as read-only suggestions; own entries stay in the browser library |
| Export and deletion | Export carries entries its recipes use; deleting my data leaves the shared catalogue |
| Units | Fixed list of 15 units with a dimension; other measures go in the line's note |
| Unit system | Metric or imperial on the Library, metric by default |
| Conversion | Display only, within weight and within volume; US cup; tsp/tbsp never converted; best-sized unit; ¼ fractions imperial, nearest 5 metric |

## Story check

All stories covered. US-07 and US-09 wording aligned; US-22 to US-24 rest on Ingredient, Ingredient name and Unit. US-03, US-18, US-20 and US-21 mappings now include the catalogue and units. US-25 rests on the version's story, US-26 on Collection, US-29 on the copy rules; US-27, US-28 and US-30 are derived views. (Per-story mapping for US-01 to US-24 in the live doc.)

## What later tasks take from this model

| Task | Takes over |
| --- | --- |
| Task 4, NFRs | 30-day trash retention as a privacy rule; export must round-trip a whole Library |
| Phase 2, logical data model | Identifiers, snapshot storage, storage adapter per Library kind, exact quantity storage, trash purge job, shared catalogue with match keys and name rows, unit list with conversion factors |
| Phase 2, privacy by design | Personal data limited to Account and typed free text; EU hosting; backup retention for US-21 |
