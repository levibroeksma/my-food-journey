# My Food Journey — Roadmap: Requirements to First Deploy

> Snapshot of the live roadmap doc, saved Dec 15, 2026 (G2 passed). The live doc is the source of truth: https://claude.ai/artifact/Rw7KdaUATxKvrNDaPM5PX5

The roadmap takes My Food Journey through seven phases, from requirements engineering to a first production deploy of a minimum viable product (MVP), with a clear exit gate at the end of each phase.

## Vision and assumptions

**Vision.** A personal recipe app that shows what a cook actually needs first: ingredients, tools and steps. Users can order, tweak and evolve their recipes over time, add tags and notes, optionally tell the story behind a dish, and share recipes with others. The story never sits between the user and the cooking information.

**Working assumptions**:

- One builder, developing agentically with AI coding agents. The roadmap therefore sets an order of phases and gates, not dates. The app also serves as a showcase on the builder's personal website, which is still in development.
- First release is a responsive web app usable on phone and desktop in the kitchen. No native app is planned.
- MVP = a working personal recipe library with versions. Only the owner's account uses a real database. Public showcase visitors get recipes stored in their own browser's localStorage, which keeps hosting costs near zero. Sharing and social features (likes, follows, comments) appear with dummy data only.
- The tech stack is still open. Phase 2 makes that choice with written decision records rather than fixing it up front.
- Built for growth: the MVP holds almost no personal data, because only the owner has an account and showcase data stays in the visitor's browser. The app must still extend to a real, possibly commercial, multi-user product with as little rework as possible, so privacy and GDPR are designed in from Phase 1, and all data is hosted in the EU.

## Roadmap at a glance

1. Requirements — stories, domain model, MoSCoW → **G1**
2. Architecture — stack ADRs, data model, privacy → **G2**
3. Design system — design artifact, shared components → **G3**
4. Foundation — repo, CI/CD, walking skeleton → **G4**
5. MVP build — four iterations: core recipe, organise, evolve, share → **G5**
6. Quality — tests and beta, alongside phase 5 → **G6**
7. First deploy — checklist, smoke tests, monitoring → **G7**

Planning (phases 1–3) is front-loaded so the build phases start from a frozen scope; quality work runs alongside the build rather than after it.

## Phase 1 — Requirements engineering

Phase 1 produces a prioritized, testable requirements set and a recipe domain model that every later phase builds on.

**Activities**

1. Stakeholders and personas: write 2–3 personas (for example a home cook who evolves family recipes, a cook who mostly follows shared recipes, a sharer who publishes).
2. Use cases and user stories in the form "As a … I want … so that …", each with acceptance criteria.
3. Domain model: name the core objects and how they relate.
4. Non-functional requirements: performance, accessibility, privacy, security, availability.
5. Prioritize with MoSCoW and freeze the MVP scope.

**Recipe domain model** (final, with fields, rules and the story check: [My Food Journey — Domain Model](https://claude.ai/artifact/LCkCLafAGdkMt5Jb8CPv8e))

| Object | Holds | Priority in the recipe view |
| --- | --- | --- |
| Account | Display name, sign-in identity; one owner in the MVP | Not shown |
| Library | Kind (account or browser); owns recipes, tags and collections | Not shown |
| Recipe | State (active or trashed; every active recipe is public, current version only), source, copied-from reference, tags, notes, versions | Organisation |
| Recipe version | Number, origin, change note; title, servings, prep and cook time, ingredients, tools, steps, dietary labels, story, reserved photo | Primary (current version) |
| Ingredient line | Quantity, unit from a fixed list, ingredient from the catalogue, optional note | Primary |
| Ingredient | One shared catalogue entry per ingredient (unique name); density field reserved for later | Suggested while typing |
| Tool | Name, optional note (for example "cast-iron pan") | Primary |
| Step | Order, instruction, optional timer | Primary |
| Dietary label | Fixed set per version: nut-free, gluten-free, dairy-free, vegetarian, vegan | Primary (top of the view) |
| Tag | Free label from the library's vocabulary | Secondary |
| Note | Owner-only remark, dated, kept across versions | Secondary |
| Story | Optional narrative in the version, collapsed by default | Tertiary |
| Collection | Ordered set of recipes (for example "Weeknight") | Organisation |
| Share link, social | Link to one version; likes, follows, comments; demo data only in the MVP | Sharing |

**Final MoSCoW for the MVP (frozen at G1)**

- **Must:** owner sign-in; create, edit and delete recipes with ingredients, tools and steps; tags; personal notes; search and filter by title and tag; recipe versions with a change note; showcase mode, where visitors' recipes live in their browser's localStorage; sharing and social features shown with dummy data; ingredient catalogue with autocomplete (existing ingredients offered while typing, new ones added on the fly, one entry per ingredient); metric and imperial units, metric by default and switchable, converted within weight and within volume.
- **Should:** optional story, collapsed; collections with manual ordering; scale servings; kitchen mode plus print styles; copy a recipe within a library (the owner's own recipes, and visitors copying showcase recipes into their browser); export one recipe's ingredients as a shopping list (copy, share, print). Each has a user story (US-25 to US-30).
- **Could:** import a recipe from a URL.
- **Won't (this release):** working social features and real sharing (dummy data only in the MVP), visitor accounts, copying another user's shared recipe (demo only), meal planning, managed shopping lists and lists merged from several recipes, native apps, photos (the data model reserves room for them), conversion between volume and weight (a density field per ingredient is reserved for it).

**Non-functional requirements to quantify**

- Recipe view loads quickly on a mid-range phone over mobile data (set a target, for example under 2 seconds).
- Readable at arm's length in a kitchen; meets WCAG 2.2 AA.
- GDPR: data minimization, a privacy notice, export and deletion of a user's own data.
- Security: hashed passwords or a trusted identity provider, HTTPS only, no secrets in the code repository.

**Exit gate:** user stories with acceptance criteria for every Must item, a reviewed domain model, and quantified non-functional requirements.

## Phase 2 — Architecture and technical decisions

Phase 2 picks the stack and hosting, and records each choice in a short Architecture Decision Record (ADR) so it can be revisited later.

**Decisions to make**

| Decision | Options to compare | What decides it |
| --- | --- | --- |
| App type | Server-rendered web app; single-page app plus API; progressive web app (PWA) | Offline use in the kitchen, your existing skills |
| Frontend | A component framework you already know, or a server-rendered template approach | Learning curve against speed of delivery |
| Backend | A full-stack framework, or a backend-as-a-service | How much backend code you want to own |
| Database | Relational (recipes, versions and collections are strongly related); document store | Querying across versions and tags |
| Authentication | Managed identity provider; framework's built-in auth | Security effort, GDPR, cost |
| Hosting | Platform-as-a-service; container hosting; serverless | Cost at low traffic; must offer an EU region |
| Media storage | Object storage, added after the first deploy | Reserve a photo field in the data model now |

**Design work**

- Logical data model from the Phase 1 domain model, including how a version is stored (full snapshot per version is the simplest to build and to show as history).
- API or route list mapped to user stories.
- Privacy by design: which personal data is stored, where (EU hosting), for how long, and how a user exports or deletes it.
- Threat model: a short list of what could go wrong (account takeover, leaked share links, injection) and the control for each.

**Storage built for growth.** All reads and writes go through one data-access layer with two storage adapters: localStorage for showcase visitors and a database for the owner's account. Moving to real multi-user storage later should mean adding or swapping an adapter, not rewriting the app. Keep the dummy social data behind the same interfaces that real social features will use.

**Ingredients and units.** The ingredient catalogue is one shared table in the database, with each ingredient stored once under a normalized name (case, accents and plurals matched). The owner's new ingredients go into it; showcase visitors get it as read-only suggestions, and ingredients they add stay in their browser. Units come from a fixed list, each with a dimension (weight, volume or count). Quantities are stored as entered and converted only for display, following the cook's metric or imperial setting (metric by default).

**Exit gate:** ADRs written for each decision above, a data model, and a privacy and security checklist. Have a person with security or privacy expertise review the checklist before Phase 4. SEC-15 was an owner self-review on Dec 14, 2026; an independent security and GDPR review follows before real users or a commercial launch (threat model R9).

## Phase 3 — Design system and components

Phase 3 creates a living design artifact: a design system plus the components the MVP needs, which the build then uses as its single source of truth.

**Recipe view priority (top to bottom)**

1. Title, servings, total time.
2. Ingredients, with a servings scaler.
3. Tools needed.
4. Steps, numbered, with timers where set.
5. Tags and personal notes.
6. Story, collapsed behind a "Read the story" control.
7. Version history link.

**Activities**

1. Create the design artifact with the foundations: colours (light and dark), type scale readable at arm's length in a kitchen, spacing, radius and icons.
2. Design the key screens directly in the artifact: add a recipe, cook from a recipe (kitchen mode), tweak and save a new version, find a recipe, share a recipe.
3. Build the first component set from those screens: recipe card, ingredient line, tool chip, step with timer, tag, note, collapsible story, version entry, buttons and form fields.
4. Put a public-content hint in every recipe editor, next to source credit and story: every saved recipe is public (checklist P5, N6).
5. Extract shared components as patterns repeat: when a piece appears on a second screen, it moves into the design system as a reusable component with its variants and usage notes.
6. Check the components against WCAG 2.2 AA (contrast, focus states, touch target size).
7. Show the key screens to 3–5 people who cook and adjust.

**Exit gate:** a design artifact with foundations, the key screens and a first reusable component set that covers every Must story.

## Phase 4 — Foundation

Phase 4 sets up the repository, pipeline and environments so that every later change ships the same safe way.

- Code repository with a short README, a branching convention (trunk-based with short-lived branches suits a small team) and pull-request reviews.
- Continuous integration: lint, type checks and tests on every push.
- Three environments: local, staging, production. Staging mirrors production settings.
- Continuous deployment to staging on every merge to the main branch; production deploy by a manual approval step.
- Secrets in the hosting platform's secret store, never in the repository.
- Database migrations under version control.
- A "walking skeleton": sign-in plus one empty page, deployed all the way to staging.

**Exit gate:** a change merged to main reaches staging automatically, with tests passing.

## Phase 5 — MVP build in iterations

Phase 5 delivers the Must scope in four short iterations, each ending with a working, demoable increment on staging.

| Iteration | Scope | Done when |
| --- | --- | --- |
| 1. Core recipe | Create, view, edit and delete a recipe with ingredients, tools and steps; ingredient autocomplete; metric and imperial switch; scale servings | You can enter and cook from three of your own recipes |
| 2. Organise | Tags, personal notes, search and filter; collections with manual ordering | You can find any recipe in under 10 seconds |
| 3. Evolve | Versions with change notes, version history, restore an earlier version, copy a recipe | A tweak creates a new version and the old one is still viewable |
| 4. Share | Optional story; kitchen mode and print styles; shopping-list export; showcase mode on localStorage; sharing and social features with dummy data | A showcase visitor can add a recipe, reload the page and still find it |

Each iteration follows the same loop: plan the stories, build with components from the design system, test, deploy to staging, use it in your own kitchen, note what to change. When the build produces a new shared piece, extract it into the design system as a reusable component before the iteration closes.

## Phase 6 — Quality and testing

Phase 6 runs alongside Phase 5 and ends with a release candidate that passes every acceptance criterion.

- Unit tests for domain logic (scaling quantities, unit conversion, ingredient matching, creating versions).
- Integration tests for data access and sign-in.
- End-to-end tests for the five key flows from Phase 3.
- Accessibility check against WCAG 2.2 AA, with an automated checker plus a manual keyboard and screen-reader pass.
- Security checks: dependency vulnerability scanning in CI, and a review against the Phase 2 threat model.
- Privacy check: the owner can export and delete their data, and the showcase sends no visitor recipe data to the server.
- Beta: 5–10 friends use staging and report issues.

**Exit gate:** all Must acceptance criteria pass, no open critical or high issues, and beta feedback triaged.

## Phase 7 — First deploy

Phase 7 puts the release candidate into production with monitoring and a tested way back.

**Release checklist**

- [ ] Production environment, domain and HTTPS certificate in place
- [ ] Production secrets set; staging and production keys are different
- [ ] Database backups scheduled, and one restore tested
- [ ] Privacy notice (drafted from checklist PT-08) and terms published; cookie consent only if non-essential cookies are used
- [ ] Breach runbook written, incl. notifying the authority within 72 h when required (checklist PT-10)
- [ ] Error tracking and uptime monitoring active, with alerts to you
- [ ] Basic, privacy-friendly usage analytics (if wanted)
- [ ] Rollback plan written and tried once on staging
- [ ] Smoke test list ready for right after deploy

**Deploy day**

1. Deploy the release candidate to production through the pipeline.
2. Run the smoke tests: sign in as the owner, add a recipe and save a version; then, as a signed-out visitor, add a recipe in the showcase and reload.
3. Watch errors and performance for the first 24–48 hours.
4. Hold a short retrospective and write the post-MVP backlog.

**Exit gate:** the app runs in production, the smoke tests pass, and monitoring shows no critical errors after 48 hours.

## Milestones and gates

Each gate must pass before the next phase starts; the order matters, not the dates. Tick each gate as it passes.

- [x] **G1 Scope frozen**: user stories, domain model and MoSCoW signed off; re-passed for US-02 and US-16 on Dec 14, 2026 after the public-by-default scope change; re-passed for US-04 on Dec 19, 2026 after the Dec 15, 2026 tool-need scope change (essential or optional per tool)
- [x] **G2 Architecture agreed**: ADRs, data model, privacy and security checklist reviewed; passed Dec 15, 2026 after the owner's SEC-15 self-review (Dec 14, 2026), with PT-10 fixed and residual risks R1–R9 accepted
- [x] **G3 Design system ready**: design artifact with key screens and reusable components, shown to real cooks; passed Dec 19, 2026 by the owner with the key screens (https://claude.ai/artifact/9Tvsyw7XZNZ483yX3RAigt) and the component set. Deferred by the owner: the browser accessibility check and tests with real cooks run once the app runs on localhost; the copy review waits until everything is built
- [ ] **G4 Walking skeleton live**: sign-in deployed to staging through the pipeline
- [ ] **G5 MVP feature-complete**: four iterations done on staging
- [ ] **G6 Release candidate**: tests, accessibility and beta feedback cleared
- [ ] **G7 First production deploy**: smoke tests pass, 48 hours stable

## Open decisions, risks and next steps

**Open decisions**

- When to commission the independent security and GDPR review (threat model R9); at the latest before real users or a commercial launch.

**Risks and mitigations**

| Risk | Mitigation |
| --- | --- |
| Scope creep from social features | Hold the Won't list until after G7 |
| Version history gets complex | Start with full snapshots; optimise later only if needed |
| Personal data handled incorrectly | Privacy checklist in Phase 2, self-reviewed by the owner at G2, independent review before real users (R9); export and delete tested in Phase 6 |
| Fast agentic builds drift from the design system | Build only from design-system components; extract new shared pieces before an iteration closes |

**Next steps this week**

- [x] Write the personas
- [x] List the first 15–20 user stories against the Must items
- [x] Finalise the domain model
- [x] Update the domain model and user stories for the ingredient catalogue and the unit system
- [x] Freeze the MoSCoW list, write the Should stories and pass G1
