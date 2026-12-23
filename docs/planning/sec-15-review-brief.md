# My Food Journey — SEC-15 review brief (G2)

> Snapshot of the live brief doc, saved Dec 14, 2026. The live doc is the source of truth: https://claude.ai/artifact/4D5AMijvpFpF8V8stB1D4u
> Roadmap: Phase 2, G2 preparation. Reviewer not yet chosen; brief written for a generalist, GDPR/legal and security items split.

## What we ask
Review the privacy and security checklist (109 items) and residual risks R1–R8 before Phase 4 (SEC-15, last G2 condition). G2 passes when no item is Open or Change needed (P6). Output: a status on every item, a verdict per residual risk, comments where you disagree. Not asked: legal sign-off or penetration test.

## How to review and mark
All 109 items get a status: 26 Key items judged in depth, 83 Check items spot-checked. Statuses (Agreed / Change needed) set in the live checklist; R1–R8 verdicts as comments in the live threat model. Owner and Claude process and resolve every comment. Agreed on a Check item = right control on paper; working is tested in Phase 4, Phase 6 and at G7.

## Key items (26)
- GDPR and legal (18): DI-03, DI-04, DI-07, DI-09, DI-13, DI-14, PT-01, PT-02, PT-04, PT-07, PT-08, PT-09, PT-10, EX-03, EX-09, EX-11, CK-04, CK-06
- Security design (7): AU-09, AU-10, RA-13, RA-17, OP-07, OP-10, PT-06
- Threat model control: N6

## Threat model controls N1–N7
N1 cache purge (TM-06) · N2 CI supply chain (TM-10) · N3 MFA on GitHub and registrar (TM-12) · N4 edge rate limit, usage alerts, autoscaling cap (TM-13) · N5 lockout alert (TM-01, TM-08) · N6 public-content hint, Key (TM-05, DI-07) · N7 AI agent rules (TM-11)

## Residual risks
R1 no MFA (Medium) · R2 lockout 15 min (Low) · R3 no private drafts (Medium) · R4 one admin, Neon Console recovery (Medium) · R5 one reviewer for supply chain and agents (Medium) · R6 Neon Auth unverified (Medium) · R7 failed purge, trashed recipe visible ≤7 days (Low) · R8 Cloudflare non-EU request handling (Low)

## Check items (83) — look first at
DI (13): DI-05, DI-06, DI-15 · PT (3): PT-05 · EX (10): EX-07, EX-08 · CK (9): CK-07, CK-08 · AU (13): AU-01, AU-13, AU-15 · RA (20): RA-02, RA-14, RA-22 · OP (9): OP-02, OP-09 · N (6): see above

## After the review
Process comments → reviewer re-checks Change needed items → owner accepts R1–R8 and passes G2 → Phase 3. Follow-ups: data model `pending_auth_deletion`, route list (P1, P2), ADR-004 staging data, privacy notice draft before G7.
