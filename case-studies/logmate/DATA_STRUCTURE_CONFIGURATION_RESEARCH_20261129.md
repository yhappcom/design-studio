# LogMate — Data Structure & User Configuration Research 02

Date: 2026-11-29 | CASE-STUDY SYNTHESIS / STUDIO ADVICE / NOT PRODUCT APPROVAL

## Authority and scope
Continuation of [Workflow Requirements](FLIGHT_LOGBOOK_WORKFLOW_REQUIREMENTS_20261129.md), [Flight Entry & Calculation](FLIGHT_ENTRY_CALCULATION_RESEARCH_20261129.md) and [OOOI Capture](ACARS_OOOI_CAPTURE_RESEARCH_20261129.md). Read product main MASTER blob ef8d3bcb3279455ac94605a9f95c03017e90d4ba, common-field e10730508bc843eb6a3c9a423adf9c3da909b9d5, record-domain 43602c30adb0b3093bb287ffc006effab114fbae, home/statistics 55dc91044d2a43ae63fb06b1a136f213054d48a0, logbook configuration 6ac193a625f7a1c475d45581ed5dffeea286858b, aircraft reference f85e15ed4bc5acfe9fc52c348df017862b0b550e, inventory e18d3e8165814241f0bbef1effdacd32085b9509 and targeted sync contract sections. Product repo read-only. Public guide research: 11 successfully accessed article bodies (field configuration, roles, settings, logbook, aircraft/types/airports/people and historical totals); two collection endpoints unavailable in web retrieval, video content not reviewed. Market research source references retained in research conversation; independent requirements only, no third-party visual assets, text or proprietary naming. No new Work ID, schema, UI approval, licensing clearance or production test.

## 1. Data authority
- Canonical FlightRecord and SimulatorRecord, immutable revision/history, owner UID, source evidence/current values and official checkpoints retain existing contracts. PreviousTotalBaseline and OpeningBalance are distinct; no fabricated historical Flight.
- KnownFieldKey 45 leaves and immutable KnownFieldDefinition registry; 35-item full Customize catalog is historical mock scope, not equivalent to 45 leaves or production completion. Route is a group of independent departure/arrival, not stored data; existing Standard nine items/ten columns retained.
- CustomFieldId stable opaque identity; Flight-only Text/Duration/Count. Kind immutable after creation; rename/order/hide never changes identity or value. Text not aggregate; only supported eligible numeric semantics. Same display names do not imply identity. Unknown/retired field or mismatched kind goes to review, no silent fallback.
- Hide/show and order are presentation changes, not deletion or aggregate membership. Reset only targeted configuration; no baseline, page-policy or canonical record reset.
- Existing narrow production Standard and Flight Custom configuration/local persistence and official totals are implemented per MASTER; full system-group UI, archive/delete lifecycle, Simulator Custom scope, interchange, distributed conflict and device acceptance remain OPEN. Custom Previous Total C-026 scoped CODE closed, W-007 still conditional.
- Preserve record-minute precision, existing clock/duration display and no manufactured zero. No formula custom fields, arbitrary calculated columns or new generic numeric types authorized.

## 2. Configuration boundaries and UX proposals
| Configuration | Authority / disposition |
|---|---|
| Entry fields/order | Existing compact/expanded Time preserved; broader role-based or per-field entry configuration ADVICE/OPEN |
| View Logbook | Existing View → Customize immediate apply, one catalog, visible/hidden, stable hidden order, at least one visible item; full implementation W-010 OPEN |
| Home | Existing 3 horizontal slots, 0–3 metrics, Metric+Scope unique, explicit empty; W-003 O18 local complete only |
| Overview Summary/Records | W-038/039 approved requirements; separate settings, no Home three-slot cap; exact sharing with View OPEN |
| Page policy | W-006 anchor/section model, default 15 range 3–100; separate preview/confirm reset, no column reset effect |
| App preferences | Theme and input convenience proposals; device-local vs shared classification to approve; no new policy from this note |

Maintain zero-configuration first use and existing Standard. Do not impose new onboarding role selection. Candidate optional entry presets (airline captain/FO, user-defined) preview changes and preserve user adjustments or explicitly confirm replacing entry preferences; never change historical records, automatically grant PF/landing/PIC/SIC credit or silently fill hidden fields. Default role is draft suggestion only. Avoid duplicate Settings > Logbook entry for existing View customization. Entry and output field visibility independent. Shared semantics and accessible touch/keyboard controls; Mobile and Tablet adaptive layout may differ without changing meaning.

## 3. Aircraft reference and registration
Current W-011 flat lookup uses FAA JO 7360.1K snapshot per product reference spec: 2691 designators / 7409 manufacturer-model pairs; lookup only, offline, no automatic matching authority. Count is recorded source snapshot, not newly re-counted. Existing raw Flight type and registration are independent. W-040 official classification remains NOT STARTED / INSUFFICIENT EVIDENCE. Public access is not reuse permission; current source parity/redistribution rights and authority versions need separate verification.

ADVICE: owner-scoped recent aircraft reference suggestion keyed by registration and observed type, with provenance/effective time, never a new schema by implication. Suggest Type from prior verified association if user chooses registration; allow Type-only entry and unknowns under current entry policy. No inference from registration prefix. Same registration may be reassigned or association corrected; stale/contradictory suggestions reviewable. Reference editing cannot silently mutate old flights, baseline or totals. Explicit authorized historical record correction if desired, with affected-record review and canonical transaction. Exact identifier/alias lifecycle, dedup, merge, stable identity, Sync and history OPEN.

Rating / Family / Exact Model are scope hierarchy, not equivalent to ICAO designator. One designator can have multiple manufacturer/model entries and authority-specific ratings; do not assume prefix matching. B737 / NG / MAX examples are illustrative only, not official mapping. Preserve Unclassified and versioned authority, deduplicate same record within scope. Mapping change impact/reconciliation before historical aggregate changes. No separate arbitrary engine/class time columns: if future verified grouping exists, derive scope through approved classification and approved aggregate semantics.

## 4. Airports
Existing AirportRef preserves entered sourceCode + kind; verified IATA/ICAO aliases/version may be attached, never overwrite original. Offline Airport lookup is separate from aircraft reference. Candidate: local recent-airport suggestions, lookup by code, alternate display only when verified, unknown typed code retained/unresolved under existing entry policy. Example GMP / RKSS is illustration, not runtime fixture verification. Do not create false airport records from multi-sector strings; each actual leg has independent endpoints. Route group is presentation only. Do not infer timezone/coordinates from string or device location; W-043 Geo/Solar requires exact event date/UTC and verified coordinates with independent endpoint classification, never overwrite recorded Night or personal counts. Reference-update and fallback behavior OPEN.

## 5. Crew
Current CrewParticipant minimal foundation: name, optional raw role/position, raw duty code, operating/deadhead distinction; employee ID excluded. Flight ownership, stable snapshot identity/order/source linkage/history remain OPEN. Crew is not V1 generic selectable Known Field.
ADVICE: existing participant name history as lightweight local suggestions for Add Flight, later search per confirmed Crew association. Unicode, transliteration, case variants, homonyms and role changes: do not automatically merge by string. Candidate identity/reference and record-time participant evidence separate. Renaming a reference cannot silently alter historical crew facts. Do not collect employee ID, email, phone, photo, license details or third-party contact data without justified scope/approval. No assumption from repeated crew or default role, no automatic operating credit. Crew privacy, deletion/merge and cross-device scope review before implementation.

## 6. Previous Total and aircraft allocation
Preserve sparse baseline, cutoff stable anchor, original record/history and baseline counted exactly once. Overall-only valid; no requirement to reconstruct each historical flight. W-041 optional allocation relies on W-040 approved mapping. Each metric independently reconciled. If Overall Block=1500h, verified allocated scope A=900h and B=400h, Unallocated=200h; never add those 1300h on top of 1500h. Nested scopes must not exceed parent, rating-only value cannot be allocated to family/model by guess. Absent differs from explicit zero. Missing overall with child allocations, over-allocation, reconciliation, schema/codec/migration/backup/sync remain existing open decisions. No baseline apportioned into monthly/recent or currency/limit history. Flight vs FSTD separate. Do not infer PIC+SIC equals Block universally.

## 7. Configuration sharing
Existing W-042: same-UID Native/PWA Home/View/approved Overview configurations shared after Manual Sync, including explicit empty vs no saved config; local-first usable without network. Current MASTER also approves automatic+manual Delta for supported Native/running PWA, production Sync OPEN. Do not infer new configuration transport timing or conflict algorithm. Config Operation identity/replay, independent revisions/CAS, concurrent edit review, no record UTC LWW copied to config. Keep stable FieldRef including Custom definition dependency, no rename-based mapping; unsupported/retired references Review/Unavailable rather than silently replace. Device-specific UI presentation may differ; proposal keep camera permissions/hardware/cache state local, not synced; entry preferences and theme sync scope not approved by this note. Backup/restore includes approved configuration via existing contracts; preserve UID/generation/coverage and restore gate. No production sync claimed.

## 8. Acceptance matrix (PROPOSED / NOT RUN on product)
D01 rename Custom field, reorder, hide/show, reopen → identity/value/eligible aggregate intact.
D02 create same label with new ID → no collision or historical reassignment.
D03 type-change/delete attempt → no implicit coercion or loss; approved lifecycle only.
D04 reset View → Standard only, records/baseline/page policies unchanged.
D05 role/preset change → new drafts only, no prior value change or auto credit.
D06 entry hide vs View show → independently visible, stored value preserved.
D07 registration reused with incompatible type → review; no old record rewrite.
D08 unknown or ambiguous type → Unclassified; no fabricated rating/model.
D09 duplicate membership within one aircraft scope → count Flight once.
D10 verified/unverified airport alias → source retained, unknown not silently remapped.
D11 identical crew names / multilingual name / role change → distinct review, preserve historic roles.
D12 Overall 1500, A900 B400 → unallocated200; total1500, not2800.
D13 child>parent / overall absent / nested remainder → no unsupported allocation; hold for approved policy.
D14 explicit empty Home vs unconfigured → 0 slots vs default, persists after restart/sync when implemented.
D15 concurrent config changes across same UID, duplicate/replayed operation → preserve conflict/review, no generic LWW; wrong UID no write.
D16 missing/retired Custom dependency on remote → no silent replacement; review.
D17 exact same data and config Mobile/Tablet/PWA, 200% text, Unicode, keyboard/AT, reopen → semantic equivalence; actual runtime separate.
D18 camera/permission/OCR cache fail → manual input unchanged; no sync or canonical writes from scan settings.

## 9. Existing Work handoff (no new IDs)
W-010 Known/system-group View; W-011 reference input; W-007 Custom Previous Total; W-040 classification, W-041 allocation; W-042 configuration sync; W-043 Geo/Solar; W-038/039 statistics/overview; W-045 setup. Crew/reference history, entry preferences, reference correction, role presets require overlap/scope review; not approved by this research. W-008 manual/calculated state and OOOI scanner proposal remain separate.

## 10. RELATED DOMAIN CHECK
Existing AGENTS, global/five status, current application map and integration principles were reviewed in previous synthesis; reused those boundaries for this phase (not full independent reread of specialist bodies). Type: stable operational columns, no forced truncation/Unicode loss. Color: distinct visible/hidden, conflict/unavailable/selection state without color alone. Layout/Interaction: independent configuration scope, reset consequences, non-drag/reorder, keyboard focus, explicit apply vs immediate existing contract. Content: English truthful UI labels, role not credit, no ambiguous zero/missing, no claim of Sync without receipt. Web: managed EFB offline availability and config convergence tested separately from Native, actual physical device/AT OPEN. Existing evidence remains historical to source SHA. No duplicate static portfolio work.

## 11. HANDOFFS AND REMAINING RESEARCH
Engineering/owner: review D01–D18 and existing Work mapping; no new work authorization. Layout/Content: design settings taxonomy without duplicating View; entry preferences independent; no final UI menu approval. Type/Color: use same fixtures and long labels in light/dark. Web: same-UID config and device-local capability evidence. Reference research: validate official source rights, current mapping and historical correction policy before adoption. Next stage statistics/search/experience, then import/schedule/integrity, reports/backup/sync, final integration and distinctiveness review. Focused article review only, not full help corpus completion. No production execution or user tests performed.
