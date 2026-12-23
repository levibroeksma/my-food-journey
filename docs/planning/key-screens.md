# My Food Journey — Key screens

> Phase 3, task 2. Built Dec 15, 2026. Live design canvas: https://claude.ai/artifact/9Tvsyw7XZNZ483yX3RAigt
> Inputs: design system foundations (approved Dec 15, 2026), roadmap Phase 3, US-02 to US-07, US-11 to US-16, US-19, US-22, US-23, US-25 to US-30, NFRs A11Y-01 to A11Y-11, PERF-01, PERF-06. Status: G3 passed on Dec 19, 2026. Deferred by the owner: the browser accessibility check (320 px, 200% text, 24px default font) and tests with real cooks, once the app runs on localhost; the copy review, once everything is built.

## Screens on the canvas

Each screen is shown on phone (375 px) and desktop (1280 px), in light and dark. They use only the design system's tokens and component treatment.

| Page | Stories | Notes |
| --- | --- | --- |
| Recipe view | US-06, US-27, US-30, US-25, US-14 link | Servings scaler works in Play; dashed line marks the 375 × 667 fold |
| Kitchen mode | US-28, US-05, A11Y-10 | One step at a time, 64 px controls, ingredient ticks, several timers |
| Add a recipe | US-02 to US-05, US-09, US-22 | Stepped form in six steps; PublicHint owner and visitor variants on step 5; ingredient autocomplete open on step 2 |
| Edit and save a new version | US-07, US-13 to US-15 | Same stepped form as Add; changes marked in honey; step 6 lists changes, takes the optional change note and saves version 5; separate version history screen with View, Restore and Copy |
| Find a recipe | US-11, US-12, US-26 | Live search, tags combine with AND, one action clears |
| Share a recipe (demo) | US-19 | Version pick, sample link and social data, all labelled Demo |
| Shopping list and print (Dec 19, 2026) | US-30, US-28 | Sheet (phone) or dialog (desktop) from the recipe view: lines at the servings and units shown, Copy as text with a confirmation, Share, Print; nothing stored. Print: A4, black on white, title, ingredients, tools, numbered steps; no notes, story or buttons |
| Trash (Dec 19, 2026) | US-08, SEC-04 | Move to trash names the recipe; trash lists days left of 30; Restore, Delete for good; Empty trash asks and needs a fresh sign-in |
| Settings and your data (Dec 19, 2026) | US-23, US-20, US-21 | Units (metric default, all devices), appearance (this browser), links to trash and catalogue, export my data, delete my data (type DELETE, fresh sign-in) |
| Ingredient catalogue (Dec 19, 2026) | US-24 | Owner only: singular, plural, recipes using it; Edit, Merge, Remove (only when unused); merge dialog |
| Owner sign-in (Dec 19, 2026) | US-01, SEC-02, SEC-03, SEC-07 | No registration; one generic error for wrong details; a 15-minute wait after 5 failures; "Keep me signed in on this device" = trusted device (7 days after last use), off = ends when the browser closes |
| Collections (Dec 19, 2026) | US-26 | Create (unique name, case and accents ignored, inline error), rename, delete (recipes stay); collection order by drag or up/down buttons that work with the keyboard; add a recipe to collections from the recipe view; private |
| Showcase for visitors (Dec 19, 2026) | US-17, US-18 | Visitor library: own recipes labelled "This browser", owner recipes read-only with Copy to my recipes, browser-only notice, Delete all my showcase data with confirmation; visitor view of an owner recipe on phone |

## Owner decisions (Dec 15, 2026)

| Point | Decision |
| --- | --- |
| Recipe view order | US-06 unchanged: title block; ingredients; tools; steps; tags and notes; story (collapsed); history link. No scope change |
| Shopping list | Phone: button beside the "Ingredients" heading (owner change, Dec 15, 2026). Desktop: button right after the ingredient list |
| Tools | One list; each tool essential by default, optional ones labelled "Optional" as text. **Scope change**: US-04, domain model, data model (`tool.need`), export minor bump; G1 re-passed for US-04 on Dec 19, 2026 |
| Kitchen mode | "Start kitchen mode" beside the Steps heading |
| Less-used actions | Edit, Copy, Add to collection, Share (demo), Move to trash at the bottom, after the version history link |
| Add a recipe as a stepped form (Dec 19, 2026) | Six steps in US-06 order: 1 Basics (title, servings, times, dietary labels), 2 Ingredients, 3 Tools, 4 Steps, 5 Tags, source and story (PublicHint at the top of Source and story), 6 Review and save. Only the title is required; Next on Basics checks it and shows an inline error. Back keeps entries; the review lists each part with Edit; Save only on step 6. Phone: progress bar plus "Step N of 6"; desktop: a stepper that jumps back to visited steps. No scope change: no story fixes the form's layout |
| Desktop form width (Dec 19, 2026) | The stepped form uses the full page width and lines up with the header's left edge: stepper column 15rem, form fills the rest |
| Edit form (Dec 19, 2026) | Editing uses the same six-step form. It opens on Basics with every step reachable; changed steps are marked in the stepper and on review; step 6 holds the optional change note and "Save as version 5". No change → no version (US-13) |
| Cancel part-way (Dec 19, 2026) | Cancel asks first (US-07): "Discard this recipe?" or "Discard your changes?", with Keep editing as the primary action and a danger Discard button with the trash icon. When nothing was typed or changed yet, Cancel leaves at once without asking (owner decision Dec 19, 2026) |
| Desktop recipe view | Two columns: ingredients, shopping list and tools in a column that stays in view; steps beside it; the rest full width below. Reading and focus order stay US-06 |

## Open points


- Every Must and Should story now has a screen (Dec 19, 2026), including owner sign-in (US-01) and collections (US-26). The desktop header's "Collections" link still points to the library; point it at the Collections screen when the shared header becomes a component in task 3. The print preview uses plain black and white values, not theme tokens, because US-28 asks for black on white.
- Scrim: the design system now has a `scrim` token (`sunken` at 85%), the same value the screens use.
- Components for every repeated piece are in the design system (task 3, Dec 19, 2026). The screens still use their own inline styles; the build uses the components.
- Previews draw Lucide-style icons inline and load the font from Google Fonts; the app uses `lucide-vue-next` and a self-hosted font (PT-05).
- Not yet rendered and checked in a browser at 320 px or 200% text (A11Y-09); do this when the components are built.
