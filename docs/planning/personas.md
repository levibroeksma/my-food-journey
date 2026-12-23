# My Food Journey — Personas

> Snapshot of the live personas doc, saved Dec 14, 2026 (Yara's publishing goal updated for the public-by-default scope change). The live doc is the source of truth: https://claude.ai/artifact/MyAJNazMKBwy3np1fMa748
> Roadmap: Phase 1, activity 1 (Stakeholders and personas).

## Purpose

Three personas with equal weight: Marleen the evolver, Sam the follower, Yara the sharer. Each leads with one role, but most real users play two or three roles at once, so each also lists secondary roles.

- Equal weight: no persona outranks another; conflicts are decided per user story.
- Fictional composites built from the owner's vision and light desk research; they describe no real person.
- Proto-personas, to be checked with the 3–5 cooks who review key screens in Phase 3.
- User stories name the persona they serve. Accessibility and dietary traits feed the Phase 3 design system.

## Marleen, the family-recipe evolver

"Mum's stew is the base. My version has more thyme and no celery, and I want to remember why."

- Roles: leads as evolver; also a sharer within her family.
- Context: 52, cooks most evenings. Recipes spread over her mother's handwritten cards, cookbooks, magazine clippings and bookmarks. Reads from a propped phone or tablet.
- Sources: handwritten family cards (shorthand, margin notes); cookbooks and magazines; her own unwritten inventions.
- Goals: one place for every trusted recipe; adjust over time (seasonal vegetables, spice balance, remove disliked ingredients) without losing earlier versions; remember why she changed something; keep the family story out of the way while cooking; turn the ingredients of the Sunday recipe into a shopping list.
- Frustrations: scribbled changes become unreadable; recipe sites bury ingredients under stories and ads; fear of losing years of recipes.
- Constraints: low vision — reduced near vision, no reading glasses at the stove; needs large type, strong contrast, readable at arm's length (detailed in Phase 3). Reduces salt for her partner.
- Typical moment: swaps nutmeg for smoked paprika in her mother's pumpkin soup, notes "autumn version, less sweet", compares versions next year.

## Sam, the recipe follower

"I just want the ingredients and the steps. Then I'll make it nut-free."

- Roles: leads as follower; also an evolver of recipes he copies.
- Context: 31, weeknight cook, dinner in under 45 minutes. Finds recipes via search, social media and friends. Cooks from a propped phone with wet or messy hands.
- Sources: food blogs and recipe sites; recipes from friends; other users' shared recipes.
- Goals: ingredients, tools and steps at once, no story first; copy someone else's recipe and change his copy while the original stays untouched; find recipes again in seconds by tag; scale servings; export the ingredients of one or more recipes to a shopping list, scaled to the servings he cooks.
- Frustrations: stories, pop-ups and ads before the recipe; losing his adapted version; checking every ingredient for nuts.
- Constraints: partner has a tree-nut allergy, so swaps must stay visible; one hand free at most; screen must not lock or lose his place.
- Typical moment: copies a shared pesto pasta, swaps pine nuts for sunflower seeds, tags it "nut-free"; the original is unchanged.

## Yara, the sharer

"I love telling where a dish comes from. Just not before you've seen what you need."

- Roles: leads as sharer; also evolver of her own dishes and follower of other cooks.
- Context: 38, invents and refines dishes; friends ask her for recipes. Edits on a laptop, cooks from a tablet.
- Sources: her own inventions; dishes from friends and travel; adapted cookbook recipes she wants to credit.
- Goals: publish with one link, others always see its current version; credit sources; see when others copy and adapt her recipes without touching her original; add an optional, collapsed story.
- Frustrations: recipes sent as photos and messages get lost; no credit when copied; choosing between full story and quick recipe.
- Constraints: daughter has coeliac disease, so most dishes are gluten-free and clearly labelled. Real sharing is post-MVP; in the MVP she appears only through the showcase with dummy data.
- Typical moment: publishes a gluten-free lemon cake with a collapsed Sicily story; later sees two copies, one dairy-free.

## Role overlap

| Persona | Evolver | Follower | Sharer | Shared need across roles |
| --- | --- | --- | --- | --- |
| Marleen | Lead | Occasional | Secondary (family) | Versions with change notes; record the source |
| Sam | Secondary | Lead | Rarely | Copy a recipe and change only his copy |
| Yara | Secondary | Secondary | Lead | Credit the source; see copies of her recipe |

## Implications for later tasks

| Point | Raised by | Proposed handling | Where it lands |
| --- | --- | --- | --- |
| Copying another user's recipe is central to all three personas, but "fork someone else's shared recipe" is a Could in the draft MoSCoW | All | Review its priority at the MoSCoW freeze; in the MVP it can be shown with dummy data in the showcase | Phase 1, task 5 |
| Exporting ingredients to a shopping list is wanted by the owner, but shopping lists are on the draft Won't list | Sam, Marleen | Decide at the MoSCoW freeze: a simple export of a recipe's ingredients (copy, share or print) could be a Should or Could, while a managed shopping list stays Won't | Phase 1, task 5 |
| Low vision and reading at arm's length | Marleen | Large type scale, high contrast, kitchen mode | Phase 3 foundations |
| Wet hands, one hand free, screen must stay on | Sam | Large touch targets, screen kept awake in kitchen mode | Phase 3 key screens |

Publishing recipes adapted from cookbooks raises a copyright question. It matters only once real sharing exists (post-MVP) and needs validation by someone with legal expertise.

## Research basis (checked Dec 9, 2026)

- Food-blog readers complain about stories and pop-ups before the recipe (Product Hunt poll).
- One blogger's reader survey split evenly between wanting the story and only the recipe (Kitchen Treaty).
- Handwritten family cards carry shorthand and personal notes found nowhere else (AOL).
- Users of an established recipe app report frustration at phone-only editing and at losing stored recipes (r/foss thread, ComplaintsBoard).
- Reviewers praise small kitchen touches such as tap-a-time-to-start-a-timer (Product Hunt reviews of Crouton).

Sources are anecdotal, not representative; personas stay provisional until real cooks review them in Phase 3.
