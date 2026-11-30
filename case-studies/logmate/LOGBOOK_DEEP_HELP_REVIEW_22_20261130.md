# LogMate — Deep Help Review 22: Reference identity, qualification, calendar projection and review coverage
2026-11-30 | STUDIO ADVICE / NOT PRODUCT APPROVAL

## Scope and authority
Reopened application map 15 (cdd1227ec5f45b0e1ae9e447a504629629286c64), review 21 (ca83180c06d1d6db7d1ec62c0d077c4f901bf4f5), AGENTS, global/five specialist status records and research/Interaction indexes. Existing 169 primary-assigned findings unchanged; no new H/DH IDs or Work authorization. MASTER last directly checked in review 20, not independently refreshed here. Targeted evidence closure, not all manual pages.

## Source register
CrewLounge PILOTLOG user guide https://crewlounge.aero/files/help/crewlounge.pilotlog.userguide.pdf : indexed lines 738–770 (registration and deactivation), 848–891 (previous time), 1235–1248 (pilot identity), 2176–2218 (selected import identity and merging), 2608–2730 (qualification), 2732–2826 (selected expenses/allowance). Visually checked physical PDF pages 38 and 117 (zero-based screenshot indices 37 and 116); printed labels match these two physical positions. Do not infer an offset from the TOC or assert all pages checked. 
Other official primary documentation:
- https://support.crewlounge.aero/support/solutions/articles/24000034168-how-to-re-use-the-same-registration-for-another-aircraft
- https://support.crewlounge.aero/support/solutions/articles/24000033764-self-and-my-name-showing-double
- https://pilotlog.crewlounge.aero/download/ (desktop-centric description of companion mobile apps; version/platform-specific actual runtime not tested)
- https://docs.nc-software.com/display/apdldocs/crosscheck
- https://docs.nc-software.com/display/APDLDOCS/Calendar%2BIntegration
- https://docs.nc-software.com/display/apdldocs/calendar
- https://docs.nc-software.com/display/APDLDOCS/Settings%2BChecklist
- https://docs.nc-software.com/display/APDLDOCS/First%20Time%20Setup
- https://docs.nc-software.com/display/apdldocs/settings
- https://docs.nc-software.com/display/APDLDOCS/Schedule%2BImporter%2BSettings
- https://docs.nc-software.com/display/APDLDOCS/Crewmembers
- https://docs.nc-software.com/display/apdldocs/general
- https://docs.nc-software.com/display/APDLDOCS/Reconfigure%2BAPDL%2Bwhen%2BI%2BChange%2BAirlines
APDL online documentation retrieved (several are dated 2017–2019). Not a fresh APDL PDF page read, no current runtime verification.

## Findings and crosswalk
1. CrewLounge enforces unique registration and documents suffix workarounds for reused registrations, company transfer and operational variants; referenced aircraft can be deactivated rather than deleted. Independent stable entity ID, historical association, display identity and current selector eligibility are different; archive must not make old records unretrievable. No fabricated suffix as canonical identity or retroactive historical operator rewriting. Existing H04/15/20/36/44/66/67/85/97/98/119/124/127/163; W011/040/041. Effective-dated history UI remains candidate, not approved schema.
2. CrewLounge hardcoded self and name/employee-ID matching can create duplicate self/crew entities after roster import. APDL uses role/company filters and linked flight history. Stable owner and person IDs, employer-scoped source identifiers, no name-only auto merge; role/time/actual complement not inferred from contact identity. Keep prior crew discoverable; no unnecessary phone/email collection. W011/016/017/024/025, existing reference/import families.
3. CrewLounge distinguishes expiry-date certificates from event-derived proficiency; several airport/approach/autoland predicates ignore PF/PM. Treat event counts, personal role, evidence coverage and rule applicability separately. Forward expiry prediction requires complete qualifying event history, not only last event. No numeric vendor threshold adoption. Previous experience night allocation example allocates by PIC then SIC then Dual; do not infer intersection from marginal totals. Existing clock and deferred qualification families. W008/009/040/041; no new qualification engine.
4. APDL Crosscheck only scans recent one year for performance and links each finding to common Leg editor. Review coverage (range and evaluated count), issue criterion/version, unresolved/excluded state, result generation and record revision explicit. No finding does not mean complete clean history; optional missing values not blanket error. Candidate read-only review; existing H11/12/59/73/74/82/86/100/106/145/169, W008/016/028/037.
5. APDL Calendar Integration warns same destination enabled across devices creates duplicate events; calendar preferences can filter types, scheduled times replaced by actual, completed event details include personal flight metadata. Calendar settings distinguish delete/resync scope, OS calendar sync horizon, permission. External export projection distinct from inbound roster and canonical delta. Potential future export requires source event identity + destination identity + owner, idempotent upsert/deletion, version/coverage and permission gates, privacy preview, no calendar deletion of unrelated events. Provider API capability and concurrency not verified, toy key not production design. H07/08/09/139/166/168 and sync family. V1 no calendar export approval; existing direct ICS feed research separate.
6. APDL checklist can import fleet/crew and rerun, recommends extensive setup/defaults; default approach and regulation fallback can imply facts not independently observed. Keep current LogMate four setup paths and progressive optional preferences; no new mandatory setup or automatic role/event credit. Schedule import settings distinguish whether supplied tail is included and duty adjustment assumptions; actual vs planned source semantics retained. APDL General states forwarding may stop on possible aircraft/crew change; suggestion only, never automatic credit. W004/005/008/011/016–018/045.
7. CrewLounge official download page describes mobile as desktop companion; not proof of all current mobile functions or future limitations. LogMate native-first and managed EFB PWA requirement remain; no desktop dependency for core ledger.
8. CrewLounge allowance rules can retrospectively change calculation, manual expenses and attachments distinct; do not derive payroll from block alone or add finance features. If ever considered, use versioned terms and effective dates, separate source and projection. Deferred.

## Synthetic checks executed (not product)
10/10 toy checks: active selector excludes archived A, historical f1 resolves Old, two distinct IDs with same display registration remain two; in-memory projection map keyed by owner/destination/event replays once, higher revision updates, distinct destination separate, owner isolation; partial review returns partial, full scoped no findings returns no issues in scope, full with issue returns attention. No persistent provider, concurrent cross-device, real calendar permission, schema, app, parser, audit or legal tests. 
Proposed NOT RUN: historical aircraft reassignment/rename, crew identity collision, retired references still searchable, missing PF/PM in qualification, old record outside review, optional missing field, stale review revision, calendar export replay across devices, revoked permission, provider horizon mismatch and delete only app-owned events, planned-to-actual update without duplicate. No operational compliance claims.

## RELATED DOMAIN CHECK
AGENTS/global and five specialist statuses, research index and Interaction README reopened. Prior T090/C121/I108/L112/W121/CD127 evidence reused, not a full peer-study reread. Typed stable field labels, numeric/date fit, noncolor states, review scope and actionable route, real EFB execution remain requirements. No new maturity claim.
## HANDOFFS TO OTHER SPECIALISTS
Engineering: stable references, source identity, review coverage, no silent mutation. Interaction/Content: optional setup, scoped review, explicit permission and privacy. Type/Layout/Color: labels/long identity strings and accessible status. Web: exact managed EFB runtime gates. No product edits.
## Remaining and closure
Selected core references/qualifications/Crosscheck/calendar/settings now covered at documentation level; no all-page manual claim. Prior 245/246 LogTen access conditional. Tranches 16/17 archival and consolidated semantic deduplication remain open. Next bounded pass: comparative gap audit and provenance recovery; final pass: screen-specific advice/acceptance and Work crosswalk. Non-core payroll, weather, hiring and actual competitor runtime separately deferred; no new user material request now. Product repo, Figma and automation unchanged.
