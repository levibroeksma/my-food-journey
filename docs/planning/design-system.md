# My Food Journey — Design System (foundations)

> Snapshot of the live design system, saved Dec 15, 2026. The live design system is the source of truth: https://claude.ai/artifact/JvzXE5VsqYYPjGSZfLYPCr
> Roadmap: Phase 3, task 1 (foundations) and task 4 (public-content hint). Status: foundations approved by the owner on Dec 15, 2026. Inputs: roadmap Phase 3, NFRs A11Y-01 to A11Y-11 and PERF-06, domain model, user stories, checklist P5 and N6, ADR-002.

## Owner decisions (Dec 15, 2026)

| Point | Decision |
| --- | --- |
| Identity | Its own identity, separate from levibroeksma.com |
| Palette | Terracotta and olive, chosen from four warm options (tomato and cream, saffron and aubergine, terracotta and olive, raspberry and peach) |
| Typeface | One variable font: Atkinson Hyperlegible Next (SIL OFL), self-hosted from `@fontsource-variable/atkinson-hyperlegible-next`, Latin, 400–700, size checked under PERF-06 |
| Icons | Lucide (ISC) through `lucide-vue-next`, tree-shaken, stroke 2 |
| Light and dark | Follows the device; a System, Light or Dark choice in this browser only (`mfj:theme`), never sent to the server |
| Public-content hint | One `PublicHint` component with two texts: owner = public, visitor = this browser only |
| Hint visibility | Always visible; can't be dismissed or collapsed |
| Units | Every length in rem (type, spacing, hit areas, icons, borders, focus ring, radii, shadows), so the whole UI keeps its proportions when a reader sets a larger default font size. `html { font-size }` is never set; breakpoints in em; Lucide stroke unitless (2). px below = value at the default 16px |

## Colour (light / dark)

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| bg | #f7e9da | #211b12 | Page ground (clay / deep olive-brown) |
| surface | #fff8ef | #2f271b | Cards, ingredient card, fields |
| sunken | #eed5bc | #18130c | Wells, the hint, rules between ingredient lines |
| ink | #2e1d14 | #f8ead8 | Primary text |
| ink-muted | #543c2c | #e5cfb4 | Secondary recipe text |
| accent | #7a2112 | #f4c1a0 | Terracotta: links, primary action, quantities, step discs, recipe headings |
| on-accent | #ffffff | #211b12 | Label on accent |
| accent-tint | #f6d0bf | #55301f | Title band, selected tags, current step |
| herb / herb-tint | #364711 / #e2e7c3 | #cad88a / #333a1a | Olive: dietary labels, running timer, success |
| amber / amber-tint | #5c3900 / #f7dfa6 | #f5c46b / #43341a | Honey: timer finished, unsaved, offline |
| danger / on-danger / danger-tint | #a3111e / #ffffff / #f9dcd8 | #ff9e9e / #211b12 / #4a1c1a | Destructive actions only, always with `trash-2` and a verb (close in lightness to terracotta) |
| border | #8e705c | #a08b70 | Control borders (≥3:1) |
| divider | #e3cdb6 | #3d3324 | Decorative hairlines only |
| focus | #1d4ed8 | #9dbbff | 3px ring, 2px offset |

Checked by script: ink, ink-muted and accent are ≥7:1 on every ground and tint in both themes (lowest 7.1:1, accent in dark); herb and amber are ≥7:1 on grounds and their own tint; on-accent ≥10:1; danger ≥4.5:1 (not recipe text); border ≥3.1:1 and focus ≥4.6:1 on every ground and tint. The focus ring always sits outside the control, so it is never measured against an accent fill.

## Component treatment

Title block on an `accent-tint` band with olive dietary pills; recipe section headings in `accent`; ingredients in one `surface` card with quantities in `accent` in a fixed column; step numbers in `accent` discs; timer chips olive (running) and honey (done); one `accent`-filled primary button, others outlined. Shown in the `RecipeSample` specimen in the live design system.

## Type (Atkinson Hyperlegible Next, rem; px at default in the list)

recipe-title 32/1.2 700 · recipe-heading 24/1.25 700 · recipe-body 18/1.5 400 · recipe-emphasis 18/1.5 600 (tabular) · recipe-meta 18/1.5 400 · kitchen-step 28/1.45 500 · kitchen-timer 48/1.1 700 (tabular) · ui-title 24/1.25 700 · ui-heading 20/1.3 700 · ui-body 16/1.5 400 · ui-label 16/1.25 600 · ui-caption 14/1.45 400 (editors only, never in the recipe view).

## Spacing, radius, sizes

- Spacing (0.25rem base): 0.25, 0.5, 0.75, 1, 1.5, 2, 3, 4rem (`space-1` to `space-8`).
- Radius: sm 0.375rem, md 0.625rem, lg 1rem, pill 999rem (pills only for tags, dietary labels and tool chips).
- Hit areas: 1.5rem (admin), 2.75rem (recipe and editor controls), 4rem (kitchen mode). Icons 1.25 / 1.5 / 2rem, stroke 2 (unitless). Borders 0.0625 and 0.125rem. Focus ring 0.1875rem, offset 0.125rem. Text measure 40rem.
- Shadow: `shadow-raised` (rem offsets) only for sheets, dialogs and the floating timer bar.
- Motion: 150 ms and 250 ms ease-out; set to 0 when reduced motion is requested.

## Component set (Phase 3 task 3, Dec 19, 2026)

Nineteen components plus PublicHint and the RecipeSample specimen, each with a live preview and guidelines in the live design system. All are plain HTML and CSS classes in `components/bundle.css` (prefix `mfj-`); the Vue build wraps them and never restyles them.

| Group | Components |
| --- | --- |
| Actions | Button (primary, secondary, ghost, danger, icon-only, kitchen size) |
| Forms | TextField (help, required, error), Choice (checkbox, radio, choice pills), FormSteps (phone progress, desktop stepper, Back/Next bar), PublicHint |
| Recipe | TitleBand (with servings scaler), IngredientList, ToolChip, StepItem, TimerChip, KitchenTimer, Tag, Note, StoryToggle, RecipeCard |
| Evolve | VersionEntry, ChangedMark |
| Feedback | StatusMessage (success, unsaved, error), Dialog (phone sheet, desktop dialog, scrim) |
| Navigation | AppBar (phone, desktop) |

Token and rule changes made with it (approved by the owner on Dec 19, 2026, with the component set and the key screens; copy to be reviewed later):
- New colour token `scrim`: `sunken` at 85% (light `rgba(238,213,188,0.85)`, dark `rgba(24,19,12,0.85)`), behind sheets and dialogs only.
- `danger` now also marks error messages, always in words: a field error in `danger` text, a form or sign-in error as `ink` on `danger-tint` with a `danger` edge. Before, `danger` was for delete flows only.
- Free tags in the recipe view are `surface` with a `border` edge, as the brand book says; the key screens drew them on `sunken` and follow the component when built.

## PublicHint (P5, N6)

Once in every recipe editor, at the top of "Source and story", linked with `aria-describedby` from source credit, source title/URL and story. Static (not a live region), `sunken` with `border`, never amber or danger.
- Owner (`globe`): "**Public once saved.** Anyone can see this recipe, including the source credit and story. Only name people who agreed to it."
- Visitor (`laptop`): "**Saved only in this browser.** Nothing is sent to our server."

## Open points

- Check the Lucide icon names against the version pinned in Phase 4 (the design artifact previews use lucide@0.460.0).
- Measure the font subset size against PERF-06 in the walking skeleton.
- The design artifact's previews load the font from Google Fonts; the app never does (PT-05).
- Phase 6 accessibility pass: also test the recipe view at a 24px default font size, not only at 16px and 200% zoom.
- Settled Dec 15, 2026 (Phase 3 task 2, see claude/key-screens.md): the recipe view keeps US-06 order; Shopping list sits beside the "Ingredients" heading on phone and right after the ingredients on desktop, Start kitchen mode beside the Steps heading, less-used actions last. The `RecipeSample` specimen in the live design system follows this since Dec 19, 2026, with a Tools section (optional tools: dashed border and "· Optional").
- Buttons are as wide as their label plus padding and never stretch (owner comment, Dec 19, 2026).
- Copy (all screen and component text) to be reviewed with the owner later.
- G3 passed Dec 19, 2026. Deferred until the app runs on localhost: accessibility check of the components (contrast of `danger` on `danger-tint`, focus states, target sizes), in a browser at 320 px and 200% text.
