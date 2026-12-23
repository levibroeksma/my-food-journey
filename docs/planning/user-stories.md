# My Food Journey — User Stories

> Snapshot of the live user stories doc, saved Dec 14, 2026. The live doc is the source of truth: https://claude.ai/artifact/R72aeBavKsgj5ukc4gv533
> Roadmap: Phase 1, activity 2 (Use cases and user stories). Status: frozen at G1 (Dec 9, 2026). Scope change of Dec 14, 2026 (threat model, decision T1): every active owner recipe is public, current version only; US-02, US-07, US-16, US-17, US-25 and US-29 are updated for it, and the owner re-passed G1 for US-02 and US-16 on Dec 14, 2026. Scope change of Dec 15, 2026 (Phase 3 task 2, owner decision): each tool is marked essential (default) or optional; US-04 updated; the owner re-passed G1 for US-04 on Dec 19, 2026. The live doc has this change. Aligned with the domain model (https://claude.ai/artifact/LCkCLafAGdkMt5Jb8CPv8e), including the ingredient catalogue and unit system. Targets referenced here are quantified in the NFRs (https://claude.ai/artifact/Jm6ud14RETNUuc7DfXKapB).

Twenty-four Must stories and six Should stories (US-25 to US-30) cover the MVP scope frozen at G1, each with testable acceptance criteria. Personas: Marleen (evolver), Sam (follower), Yara (sharer); "owner" is the single real account.

## Overview

| ID | Story | Persona | MoSCoW item | Iteration |
| --- | --- | --- | --- | --- |
| US-01 | Sign in and out as the owner | Owner | Owner sign-in | Phase 4 skeleton |
| US-02 | Create a recipe | Marleen | Create recipes | 1 Core recipe |
| US-03 | Add ingredient lines | Marleen, Sam | Ingredients | 1 Core recipe |
| US-04 | Add tools | Sam | Tools | 1 Core recipe |
| US-05 | Add steps with optional timers | Sam | Steps | 1 Core recipe |
| US-06 | Cook from the recipe view | Sam, Marleen | Ingredients, tools, steps first | 1 Core recipe |
| US-07 | Edit a recipe | Marleen | Edit recipes | 1 Core recipe |
| US-08 | Delete a recipe | Marleen | Delete recipes | 1 Core recipe |
| US-09 | Tag a recipe | Sam | Tags | 2 Organise |
| US-10 | Add a personal note | Marleen | Personal notes | 2 Organise |
| US-11 | Search by title | Sam | Search | 2 Organise |
| US-12 | Filter by tag | Sam | Filter | 2 Organise |
| US-13 | Save a change as a new version | Marleen | Versions with change note | 3 Evolve |
| US-14 | View version history | Marleen | Versions | 3 Evolve |
| US-15 | Restore an earlier version | Marleen | Versions | 3 Evolve |
| US-16 | Publish my library as the showcase | Owner | Showcase mode | 4 Share |
| US-17 | Browse the owner's showcase recipes | Sam (visitor) | Showcase mode | 4 Share |
| US-18 | Keep my own recipes in my browser | Sam (visitor) | Showcase on localStorage | 4 Share |
| US-19 | See sharing and social features as a demo | Yara (visitor) | Sharing and social with dummy data | 4 Share |
| US-20 | Export my data | Owner | GDPR export | 1 Core recipe |
| US-21 | Delete my data | Owner | GDPR deletion | 1 Core recipe |
| US-22 | Pick ingredients from the shared catalogue | Marleen, Sam | Ingredient catalogue with autocomplete | 1 Core recipe |
| US-23 | Switch between metric and imperial | Sam | Metric and imperial units | 1 Core recipe |
| US-24 | Keep the ingredient catalogue tidy | Owner | Ingredient catalogue with autocomplete | 1 Core recipe |
| US-25 | Read the story behind a dish | Yara, Marleen | Should: optional story | 4 Share |
| US-26 | Group recipes in collections | Marleen, Sam | Should: collections with manual ordering | 2 Organise |
| US-27 | Scale servings | Sam | Should: scale servings | 1 Core recipe |
| US-28 | Cook in kitchen mode and print | Sam, Marleen | Should: kitchen mode and print styles | 4 Share |
| US-29 | Copy a recipe | Sam, Marleen | Should: copy within a library | 3 Evolve |
| US-30 | Export ingredients as a shopping list | Sam, Marleen | Should: one-recipe shopping-list export | 4 Share |

## Owner access

**US-01 Sign in and out as the owner.** As the owner, I want to sign in securely so that only I can change my real recipe library.
- Valid credentials → own recipe library. Wrong credentials → one generic error.
- No public registration; only the owner account exists in the MVP.
- Trusted identity provider or hashed passwords (Phase 2), HTTPS only.
- Sign-out ends the session and shows showcase mode. Idle sessions expire (value in NFRs).

## Core recipe

**US-02 Create a recipe.** As Marleen, I want to enter a recipe with its basics so that every trusted recipe lives in one place.
- Title required; servings whole number ≥ 1; prep and cook time optional, in minutes.
- Public once saved: visitors see its current version in the showcase (US-16); notes, version history, change notes, collections and copied-from stay owner-only. Starts as version 1 with note "First version".

**US-03 Add ingredient lines.** As Marleen and Sam, I want to list ingredients with quantity and unit so that I can see at once what I need.
- Quantity, unit, ingredient, optional note; quantity and unit optional ("salt, to taste").
- Ingredient from the shared catalogue (US-22); unit from the fixed list: g, kg, oz, lb, ml, l, tsp, tbsp, cup, fl oz, piece, pinch, clove, can, bunch.
- A measure not on the list ("a handful") goes in the note, unit empty.
- Quantity accepts 2, 0.5, 1/2, ½ and is saved as a number, the unit as entered; the editor shows the number, as a common fraction where it is one, with the unit entered.
- Add, remove, reorder; saved order is shown order.

**US-04 Add tools.** As Sam, I want to list the tools a recipe needs so that I know before I start whether I can make it.
- Name and optional note; add, remove, reorder. No tools → tools block hidden.
- Each tool is essential or optional, essential by default; one list, no grouping. The recipe view, kitchen mode and print label only optional tools, with the text "Optional" (not colour alone); an unlabelled tool is essential. (Scope change Dec 15, 2026.)

**US-05 Add steps with optional timers.** As Sam, I want numbered steps with timers so that I can follow along with messy hands.
- Instruction and optional timer in minutes; auto-numbered, reorderable.
- Tapping a timer in the view starts a countdown that signals when it ends.

**US-06 Cook from the recipe view.** As Sam and Marleen, I want ingredients, tools and steps first so that nothing stands between me and cooking.
- Order: title/servings/time; ingredients; tools; steps; tags and notes; story (collapsed); history link.
- Nothing but the title block above ingredients. First ingredients visible without scrolling at 375 px.
- Meets load-time and WCAG 2.2 AA targets.

**US-07 Edit a recipe.** As Marleen, I want to change any part of a recipe so that it matches how I actually cook it.
- All fields from US-02 to US-05 editable; saving an edit to these fields creates a new version (US-13), the previous version unchanged. Tags, notes and source change in place, without a new version. Unsaved changes need confirmation to discard.

**US-08 Delete a recipe.** As Marleen, I want to delete a recipe I no longer use so that my library stays clean.
- Confirmation naming the recipe; the recipe moves to the trash.
- In the trash it is gone from library, search and showcase; restorable with all versions, tags and notes for 30 days.
- After 30 days, or when the trash is emptied, it is deleted for good.

**US-22 Pick ingredients from the shared catalogue.** As Marleen and Sam, I want ingredients suggested while I type so that each ingredient is spelled one way and I type less.
- Matching entries suggested while typing, ignoring case, accents and plurals ("Tomatoes" finds "tomato").
- Picking a suggestion, or typing a name that matches an entry, links the line to that entry; no duplicate.
- A name with no match becomes a new catalogue entry when the recipe is saved.
- Line shows the singular with no unit and quantity ≤ 1 ("1 tomato"), otherwise the plural ("3 tomatoes", "1 can tomatoes").
- Ingredient names are English in the MVP.
- Showcase visitors get the shared catalogue as suggestions but cannot change it; ingredients they add stay in their browser.

**US-23 Switch between metric and imperial.** As Sam, I want amounts shown in the unit system I cook with so that I don't convert in my head.
- A setting switches metric/imperial; a new library starts on metric.
- The owner's setting applies on every device; a visitor's is kept in their browser.
- Weight converts only to weight, volume only to volume; tsp, tbsp and count units never change.
- US cup (240 ml). Best-sized unit (565 g, 1.2 kg, 3¼ lb).
- Imperial rounded to the nearest ¼; metric to the nearest 5 g or ml, under 10 to the nearest whole.
- Switching never changes the stored recipe: the editor shows the stored amount in the unit entered, switching back shows the original amounts.

**US-24 Keep the ingredient catalogue tidy.** As the owner, I want to correct and merge catalogue entries so that the shared list stays clean.
- Admin list shows every entry with singular, plural and number of recipes using it.
- Correcting a singular or plural shows in every recipe and version that uses it.
- Merging two entries points every line of the removed entry to the kept one.
- An entry no recipe uses can be removed; an entry in use cannot.
- Only the owner can open the admin list.

## Organise

**US-09 Tag a recipe.** As Sam, I want to tag recipes so that I can find them again in seconds.
- Several free tags (cuisine, season, anything); suggestions while typing; case-insensitive.
- Dietary labels come from a fixed group (nut-free, gluten-free, dairy-free, vegetarian, vegan), picked from a list, shown on card and at top of the view.
- Dietary labels belong to a recipe version, so restoring a version restores its labels. Free tags belong to the recipe and are not versioned.

**US-10 Add a personal note.** As Marleen, I want private notes so that I remember what worked and why.
- Add, edit, delete, dated; never in showcase, share link or demo; kept across versions.

**US-11 Search by title.** As Sam, I want to search by title so that I can open a recipe without scrolling.
- Partial, case- and accent-insensitive; live results; clear empty state.

**US-12 Filter by tag.** As Sam, I want to filter by tags so that I see only recipes that fit tonight.
- Multiple tags = AND; combines with search; one action clears; any recipe found in under 10 seconds.

## Evolve (full snapshot per version)

**US-13 Save a change as a new version.** As Marleen, I want each change saved as a new version with a note so that I remember why.
- Prompts for a short change note, which is optional; new version becomes current, earlier unchanged; no change → no new version.

**US-14 View version history.** Newest first with number, date, note; earlier versions read-only and marked not current; linked from the view.

**US-15 Restore an earlier version.** Confirmation; creates a new version "Restored from version N"; nothing deleted or changed.

## Showcase

Signed-out visitors see the current version of every active recipe in the owner's library and can add their own, stored only in their browser.

**US-16 Publish my library as the showcase.** As the owner, I want every active recipe to appear in the showcase automatically so that sharing my cooking takes no extra step.
- Every active owner recipe appears in its current version only; no private/public setting.
- A new version replaces the shown one, and a trashed or deleted recipe disappears, at the next page load (edge cache purged, threat model N1).
- Notes, version history, change notes, collections, copied-from and the trash never appear in the showcase.
- Every recipe editor shows a hint that the recipe is public, next to source credit and story (threat model N6).

**US-17 Browse the owner's showcase recipes.** Visitors see the current version of every active owner recipe with view, search and filter; no edit or delete; notes, version history, change notes, collections and copied-from never shown.

**US-18 Keep my own recipes in my browser.** Visitors use the US-02 to US-15 flows; data survives reload; localStorage only, nothing sent to server; notice that data lives in this browser; one action deletes all showcase data; own recipes labelled apart from the owner's; shared ingredient catalogue offered read-only, own ingredients and metric/imperial setting stay in this browser.

## Sharing and social

**US-19 See sharing and social features as a demo.** Sample share link with version pick, nothing published; sample likes, follows, comments, "copied by"; "Demo" label; no network calls that store or send data; served through the same interfaces as future real features.

## Privacy

**US-20 Export my data.** One machine-readable file with all recipes, versions, tags, notes, unit setting and the catalogue entries the recipes use; re-importable without loss (tested in Phase 6).

**US-21 Delete my data.** Confirm by typing a word; nothing of the owner's left in the database; the shared ingredient catalogue stays (not personal data); backups age out within 7 days, Neon's restore window (NFR PRIV-04).

## Should items

The six Should items were frozen at G1 with full acceptance criteria. They ship in the MVP unless the build runs out of room; dropping one needs the owner's decision.

**US-25 Read the story behind a dish.** As Yara and Marleen, I want to add the story of a dish so that its origin is kept without getting in the way of cooking.
- Optional story per recipe version: plain text with paragraph breaks; editing it creates a new version and restoring a version restores its story.
- In the recipe view it sits below tags and notes, collapsed behind "Read the story" every time the recipe opens; opening it never moves anything above it.
- No story → no control.
- Shown in the showcase with the current version; never shown in kitchen mode, print or the shopping list.

**US-26 Group recipes in collections.** As Marleen and Sam, I want ordered collections such as "Weeknight" so that a set of recipes I cook together is one tap away.
- Create, rename and delete a collection; name required and unique in the library, ignoring case and accents.
- A recipe can be in any number of collections; add or remove it from the recipe view or the library list.
- Manual order by drag or by move up and move down controls that work with the keyboard; the saved order is the shown order.
- The library can be filtered by one collection; this combines with search and tag filters.
- Deleting a collection never deletes its recipes. A trashed recipe is hidden but keeps its place; final deletion removes it.
- Owner's collections are private and never shown in the showcase. Visitors keep their own collections in their browser library.

**US-27 Scale servings.** As Sam, I want to change the number of servings so that the amounts match how many people I cook for.
- A servings control next to the servings in the recipe view: whole numbers from 1 to 100, one step per tap.
- Every quantity is multiplied by new servings ÷ recipe servings, then converted to the unit system (scale first, then convert). Lines without a quantity stay as they are.
- Scaled amounts follow the conversion rounding of US-23; count units, tsp and tbsp round to the nearest ¼.
- A scaled view says "Scaled from N servings" and one action resets it. Times and timers are not scaled.
- Scaling never changes the stored recipe and creates no version; it resets when the recipe is opened again.
- Kitchen mode, print and the shopping list use the servings shown.

**US-28 Cook in kitchen mode and print.** As Sam and Marleen, I want a cooking view that stays on and reads from a distance so that I can cook with messy hands without losing my place.
- Kitchen mode opens from the recipe view; one action closes it.
- The screen stays awake while it is open (Screen Wake Lock where the browser supports it; otherwise a short notice says the screen may lock).
- One step at a time in large type (at least 24 CSS px), with previous and next controls of at least 64×64 px, swipe and arrow keys; ingredients and tools one tap away from every step.
- Ingredients can be ticked off; the ticks and the current step survive a reload or screen lock for 12 hours, kept in this browser only.
- Step timers from US-05 keep running when moving between steps; several can run at once.
- No tags, notes or story in kitchen mode.
- Printing the recipe view gives title block, ingredients at the servings and unit system shown, tools and numbered steps; no navigation, buttons, notes or story; black on white; fits A4 and US Letter.

**US-29 Copy a recipe.** As Sam and Marleen, I want to copy a recipe and change only my copy so that the original stays as it was.
- The owner can copy any of their own recipes. A visitor can copy a showcase recipe or one of their own browser recipes into their browser library.
- The current version is copied by default; any earlier version can be copied from the version history.
- The copy is a new recipe in the copier's library: version 1 holds the chosen version's content with the note "Copied from <title>"; it takes over the source, gets a copied-from reference, has no tags, notes or collections; an owner's copy is public at once, like every owner recipe.
- The copy's view shows "Copied from <title>, version N" with tags and notes; after the original is deleted it reads "original no longer available".
- The original never changes. A visitor's copy stays in their browser and nothing is sent to the server.
- Copying another user's shared recipe stays a demo (US-19).

**US-30 Export ingredients as a shopping list.** As Sam and Marleen, I want to take a recipe's ingredients to the shop so that I don't retype them.
- A "Shopping list" action in the recipe view and in kitchen mode.
- The list holds the recipe title and servings, then one line per ingredient line in recipe order, at the servings and unit system shown, with the line's note in brackets ("2 cloves garlic (crushed)"). Lines without a quantity show the ingredient name only.
- Actions: copy as plain text (with a confirmation), share through the device's share sheet where supported, and print.
- Nothing is stored and no recipe data is sent to the server.
- One recipe at a time; merging several recipes and managed shopping lists are Won't for this release.
