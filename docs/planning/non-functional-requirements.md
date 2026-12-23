# My Food Journey — Non-Functional Requirements

> Snapshot of the live NFR doc, saved Dec 15, 2026 (updated after Phase 2 ADRs; SEC-11 and PRIV-11 updated for the public-by-default scope change; SEC-16 breach response added at G2 for checklist PT-10). The live doc is the source of truth: https://claude.ai/artifact/Jm6ud14RETNUuc7DfXKapB
> Roadmap: Phase 1, activity 4. Status: all values signed off by the owner at G1 (Dec 9, 2026); PRIV-02, SEC-02, SEC-03 and SEC-07 updated by owner decisions in Phase 2 (ADRs: https://claude.ai/artifact/3dPPvYtCn7SavqyuXqXTye).

## Summary

There are 57 NFRs in five areas, each with a target and a test. All must pass at G6. "p75" = 75% of page loads meet the target. "Test device" = a Moto G Power-class phone, or Lighthouse mobile emulation (4× CPU slowdown, 1.6 Mbps, 150 ms round trip). Every target value was signed off by the owner at G1.

Owner decisions: recipe view LCP ≤ 2.0 s first / ≤ 1.0 s repeat; WCAG 2.2 AA app-wide with AAA 7:1 contrast in the recipe view; 30-day trash; Neon instant restore window of 7 days (the Launch plan maximum), so data is gone ≤ 37 days after trashing; export as JSON with a schema version; Neon Auth, sessions end 7 days after last use on a trusted device, password now and MFA when Neon ships it; 99.5% monthly uptime.

Input for Phase 2: the owner has a Neon Launch plan and uses Neon Auth. The Phase 2 ADRs record that choice, with both in Frankfurt and hosting on Cloudflare Workers.

## Performance

| ID | Requirement | Target | Verified by |
| --- | --- | --- | --- |
| PERF-01 | Recipe view first visit LCP | ≤ 2.0 s p75, test device | Lighthouse CI per PR; field data after G7 |
| PERF-02 | Recipe view repeat visit | LCP ≤ 1.0 s p75 | Lighthouse CI warm cache |
| PERF-03 | First load after Neon scale to zero | PERF-01 still met; else turn scale to zero off (Launch allows) | Test against idle staging DB |
| PERF-04 | Taps (timer, units, story) | INP ≤ 200 ms p75 | Lighthouse CI; manual |
| PERF-05 | Layout stability | CLS ≤ 0.1 | Lighthouse CI |
| PERF-06 | Recipe view weight | ≤ 250 KB compressed, JS ≤ 150 KB | Bundle-size check in CI |
| PERF-07 | Search and filter (US-11, US-12) | ≤ 300 ms per keystroke, 500 recipes | Automated test |
| PERF-08 | Ingredient suggestions (US-22) | ≤ 300 ms p95, 2,000 entries | Automated test |
| PERF-09 | Timer accuracy (US-05) | Drift ≤ 1 s over 60 min, also in background tab | Mocked-clock test; manual run |

## Accessibility

| ID | Requirement | Target | Verified by |
| --- | --- | --- | --- |
| A11Y-01 | Every screen incl. showcase and demo | WCAG 2.2 AA | axe-core in CI (0 serious/critical); Phase 6 audit |
| A11Y-02 | Recipe view text contrast, light and dark | ≥ 7:1 (1.4.6 AAA) | Token check Phase 3; CI |
| A11Y-03 | Other text contrast | ≥ 4.5:1, large ≥ 3:1 | axe-core |
| A11Y-04 | Recipe view body text | ≥ 18 CSS px, line height ≥ 1.5 | Token review; check at 375 px |
| A11Y-05 | Icons, borders, focus indicators | ≥ 3:1 (1.4.11) | Manual Phase 3 and 6 |
| A11Y-06 | Touch targets | Recipe/cooking controls ≥ 44×44 px; others ≥ 24×24 px (2.5.8) | Component review; E2E |
| A11Y-07 | Keyboard | All functions, no traps, focus order = US-06 order, focus visible | Manual pass, five key flows |
| A11Y-08 | Screen readers | Five key flows with VoiceOver iOS Safari and NVDA Windows Chrome | Manual Phase 6 |
| A11Y-09 | Zoom and reflow | Nothing lost at 320 px or 200% text | Manual; E2E at 320 px |
| A11Y-10 | Timer end signal | Sound + on-screen + vibration where supported; not colour alone; live region | E2E; screen reader |
| A11Y-11 | Motion | Off when reduced motion is requested | Manual |

## Privacy

| ID | Requirement | Target | Verified by |
| --- | --- | --- | --- |
| PRIV-01 | Minimisation | Server holds only owner account, sign-in records and owner's typed text; nothing about visitors | Phase 2 data inventory |
| PRIV-02 | Location | DB, auth and restore history stored in EU (Neon Frankfurt). App requests run on Cloudflare Workers' global network and may be handled outside the EU; app stores no data there, logs hold no personal content (owner decision Dec 9, 2026; ADR-006). DPA per processor | Phase 2 ADR and privacy checklist; G7 check |
| PRIV-03 | Trash (US-08) | Deleted for good 30 days after trashing, daily purge within 24 h; emptying trash deletes at once | Moved-clock test; job monitored |
| PRIV-04 | Restore history | Neon instant restore window 7 days; no other server-side DB copies | Neon settings at G7 |
| PRIV-05 | Full erasure | Gone everywhere ≤ 7 days after deletion, ≤ 37 days after trashing | Follows PRIV-03/04; privacy notice |
| PRIV-06 | Delete my data (US-21) | Live DB rows gone ≤ 1 min; restore history ≤ 7 days; catalogue stays | Integration test |
| PRIV-07 | Export format (US-20) | One UTF-8 JSON file, `schemaVersion` (semver), published JSON Schema, whole library incl. trashed, versions, tags, notes, collections, unit setting, used catalogue entries | Schema validation in CI |
| PRIV-08 | Round-trip | Export A → import into empty library → export B; A = B except export timestamp | CI fixture covering every field and edge case |
| PRIV-09 | Old exports | Import accepts all earlier versions of the same major; new major ships with migration | CI import of each released version |
| PRIV-10 | Export speed | ≤ 10 s for 500 recipes × 10 versions | Automated test |
| PRIV-11 | Showcase (US-18, US-19, US-29, US-30) | No request sends visitor data; visitors only fetch the owner's active recipes (current versions) and the shared catalogue | E2E network inspection |
| PRIV-12 | Cookies | Only owner's strictly necessary sign-in cookie; no trackers; analytics cookieless and EU if added | Audit before G7 |
| PRIV-13 | Logs | No recipe text, notes or passwords; kept ≤ 30 days | Phase 6 review |
| PRIV-14 | Privacy notice | Published before G7 with data, location, 30/7-day periods, export and delete | G7 checklist |

## Security

| ID | Requirement | Target | Verified by |
| --- | --- | --- | --- |
| SEC-01 | Provider (US-01) | Neon Auth (managed Better Auth, data in own Neon DB); no app-stored passwords; sign-up off | ADR; test sign-up refused |
| SEC-02 | Trusted-device session | Until 7 days after last use, Neon Auth's fixed session lifetime (owner decision Dec 9, 2026; ADR-005); sign-out ends server session at once | Moved-clock test |
| SEC-03 | Untrusted-device session | Ends at browser close, max 12 h; 12 h cap enforced by the app (ADR-005) | Integration test |
| SEC-04 | Fresh sign-in | Export, delete my data, empty trash need sign-in within 10 min | Integration and E2E |
| SEC-05 | Password | ≥ 15 chars, unique, in a password manager (NIST SP 800-63B-4 single-factor minimum) | Owner checklist |
| SEC-06 | Second factor | Required within one release after Neon Auth ships MFA (roadmap: coming soon); checked at each gate | Gate checklist |
| SEC-07 | Guessing | Generic error; after 5 failures in 15 min, wait 15 min | Integration test of the app-level throttle, counted per account (ADR-005) |
| SEC-08 | Transport | HTTPS only, TLS ≥ 1.2, redirect, HSTS ≥ 1 year | G7 smoke test |
| SEC-09 | Cookies | Secure, HttpOnly, SameSite=Lax or stricter | E2E header check |
| SEC-10 | Headers | CSP without inline script, frame-ancestors none, nosniff, strict-origin-when-cross-origin | CI against staging |
| SEC-11 | Authorisation | Server-side owner check on every write; showcase returns only active recipes' current versions, never notes, version history, change notes, collections, copied-from or trash (scope change Dec 14, 2026) | Route tests |
| SEC-12 | Input | Text shown as text; parameterised queries; import schema-checked, ≤ 10 MB | Tests; threat model |
| SEC-13 | Secrets | Platform secret store; separate staging/prod keys; Neon Auth cookie secret ≥ 32 chars | CI secret scanning |
| SEC-14 | Dependencies | No known critical/high at release; critical fixed ≤ 7 days, high ≤ 30 days | CI dependency scanning |
| SEC-15 | Expert review | Qualified person reviews Phase 2 checklist before Phase 4 | G2 |
| SEC-16 | Breach response | Written owner runbook: contain (rotate secrets, revoke sessions), assess, record every breach, notify the authority within 72 h when required, inform affected people (added Dec 15, 2026, checklist PT-10) | Runbook reviewed at G7 |

## Availability and recovery

| ID | Requirement | Target | Verified by |
| --- | --- | --- | --- |
| AV-01 | Uptime | ≥ 99.5% per calendar month (≈ 3.6 h), maintenance counts | External check every 5 min incl. DB health route |
| AV-02 | RPO | ≤ 24 h | Restore test |
| AV-03 | RTO | ≤ 24 h after alert | Timed restore test |
| AV-04 | Alerting | Owner alerted ≤ 5 min after failed check and on unhandled errors | Test alert at G7 |
| AV-05 | Restore drill | Restore to a branch before G7 and after restore-setting changes; result recorded | G7 checklist |
| AV-06 | Rollback | ≤ 15 min after decision | Tried once on staging |
| AV-07 | Degraded mode | DB down: showcase and visitor browser recipes still work; owner sees clear message | E2E with DB unreachable |

## Traceability

US-01 → SEC-01 to SEC-07. US-05 → PERF-09, A11Y-10. US-06 → PERF-01 to PERF-06, A11Y-02, A11Y-04, A11Y-06. US-08 → PRIV-03, PRIV-05. US-11/12 → PERF-07. US-18/19 → PRIV-11, AV-07. US-20 → PRIV-07 to PRIV-10, SEC-04. US-21 → PRIV-04 to PRIV-06, SEC-04. US-22 → PERF-08. US-27/28 → PERF-04, A11Y-04, A11Y-06, A11Y-07, A11Y-10. US-29/30 → PRIV-11. Roadmap Phase 1 → PRIV-14, SEC-08, SEC-13.

## Open points and risks

The three Neon points open at G1 (session lifetime, rate limiting, region) are settled in the Phase 2 ADRs; every target value was signed off by the owner at G1.

Risks: a stolen password gives a session that lasts until 7 days after last use, because MFA isn't available yet (mitigated by SEC-04/05/06); 7-day restore window is short (trash and version history cover own mistakes; owner export as offline copy); cold starts (PERF-03); Neon chosen before Phase 2 (recorded with its trade-offs in ADR-004 and ADR-005).

These targets are requirements, not a compliance sign-off; a qualified person reviews them with the Phase 2 checklist (SEC-15).
