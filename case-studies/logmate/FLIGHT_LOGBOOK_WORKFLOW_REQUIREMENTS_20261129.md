# LogMate — Flight Logbook Workflow Requirements and Validation Framework

Date: 2026-11-29
Status: CASE-STUDY SYNTHESIS / STUDIO ADVICE / NOT PRODUCT APPROVAL
Authority: [LogMate MASTER](https://github.com/yhappcom/logmate/blob/main/MASTER.md), observed main MASTER blob `ef8d3bcb3279455ac94605a9f95c03017e90d4ba`. Product repository is read-only for this study. Current product contracts and owner approval prevail over this document.

## 1. Purpose and authorship

Define airline-pilot logging tasks, workflow outcomes, implementation dependencies and acceptance criteria in LogMate's own terminology. Paper Logbook First; accurate recorded data, predictable offline workflows, clear data ownership, progressive disclosure, independent Mobile/Tablet composition, English product-authored UI, arbitrary-language user/source content. Do not import third-party screen layouts, wording, assets, proprietary implementation assumptions or menu taxonomy. This is an independent product requirement synthesis informed by general domain and market research, not an assertion of original invention or a reproduction of external documentation. No external product behavior is represented as a verified LogMate capability.

Evidence levels: CONTRACT = approved product policy as read; ADVICE = independent design proposal; OPEN = unresolved decision or execution evidence. No runtime, human, device, legal-compliance or release PASS is asserted. Research area names below are not new menu labels or Work IDs.

## 2. Preserve current contracts

- Firebase UID account-required; verified owner readiness; offline local access for established unlocked owner. Welcome locked; actual visual acceptance deferred to final Figma.
- Initial setup: four approved paths (Start a new logbook, Enter Previous Total, Import existing logbook, Restore from backup file); current implementation of three paths is distinct from fourth path's approval. No completion on pick/staging alone. See MASTER §0. Previous Total custom typed input/replacement has scoped CODE evidence per 2026-11-24; remaining package/acceptance gates remain.
- Automatic bidirectional Delta on supported Native and running PWA plus explicit Manual Sync approved 2026-11-05; production Sync remains OPEN. OS-suspended execution is not guaranteed; lastSyncAt is successful authenticated explicit Manual Sync only. Native conditional automatic Backup approved separately. Older Manual-only/three-path statements in 2026-11-07 studio evidence map are historical and superseded for these specific policy topics.
- Canonical FlightRecord and SimulatorRecord independent; source evidence/current value separate; future plans and external duty observations must not enter actual totals automatically. Non-flight duty model beyond present scope is ADVICE/OPEN.
- Operational UTC clock with explicit signed dayOffset, integer minutes and record LocalDate; no device-zone inference. Block = IN–OUT; Actual = ON–OFF; missing values are not zero. No new calculation or credit policy by implication.
- Home fixed 3 horizontal slots, default Total Block | + | +, 0–3 selection, Metric+Scope uniqueness, explicit empty state, supported typed metrics only. No unverified aircraft classifications or unsupported credit totals. W-003 complete O18 local scope only. Existing Home Figma direction unchanged.
- Activity 7/28/90 inclusive local-current-calendar-day windows, Flight Operational Date, excludes baseline; Calendar Month/Year/Custom separate. Overview Summary/Records table-first. Retain authoritative time display contract; any leading-zero revision requires owner approval.
- PreviousTotalBaseline and OpeningBalance distinct; baseline once only, sparse absent ≠ zero, stable anchor; optional aircraft allocation approved requirements but schema/classification OPEN. Preserve overall-only normal usage; do not allocate historical totals into months or recent currency.
- Standard ledger columns, shared horizontal offset and page policies remain owned by existing contracts. Search, wider stats, production Import, Sync, final UI and physical EFB acceptance have independent existing work boundaries. No user Restore/Trash in V1 per 2026-11-16; internal same-ID restore is not user-facing recovery.

## 3. Workflow requirements and disposition

| ID | Pilot job / independent requirement | Disposition / boundary |
|---|---|---|
| WF01 | Begin or migrate a logbook with comprehensible setup paths, verify owner and distinguish cumulative history from individual historical records. | CONTRACT; follow setup/baseline/restore gates; do not invent a fifth route. |
| WF02 | Record actual sector with date, identifier, route, aircraft, supported times, relevant crew and remarks. | CONTRACT; use existing typed known/custom catalog and input authority. |
| WF03 | Reduce repeated typing via eligible defaults or continuation from last confirmed sector. | ADVICE; draft only; preview carried fields; clear actual times, landings and flight-specific evidence unless explicitly entered; no silent save. |
| WF04 | Show only relevant input/display fields, with independent visibility from underlying stored values. | CONTRACT for supported scope; broader input configuration/role presets ADVICE; hiding never deletes records. |
| WF05 | Compute supported durations and explain original, calculated, user-confirmed values without overwriting evidence. | CONTRACT for deterministic approved relationships; auto-fill and persisted override semantics OPEN; avoid new schema without review. |
| WF06 | Inspect career totals, recent activity, month/year/custom summaries and trace figures to eligible source records. | CONTRACT / existing work; baseline contribution separately explainable; no advanced saved groups in V1 by implication. |
| WF07 | Find flights by identifiers, airport/route, crew, aircraft, date and remarks; return from detail preserving query and context. | CONTRACT intent; Search runtime OPEN; counts/summary only with validated aggregation. |
| WF08 | Import external historical data with source detection, field mapping, candidate review and safe commit. | Existing roster/Import track; exact format evidence required; no source-only canonical write. |
| WF09 | View prospective roster separately from recorded actuals; detect changes and conflicts. | ADVICE / existing calendar research; identity, timezone, duty classification and canonical promotion OPEN. |
| WF10 | Identify potential inconsistent records and give user a targeted review path. | ADVICE: independent Logbook Integrity capability; no new Work approval; never silently repair. |
| WF11 | Produce page-faithful official output and interoperable data export while keeping full backup separate. | CONTRACT intent; supported profile evidence, final renderer and print/export acceptance separate. |
| WF12 | Confirm local persistence, sync status and recoverable backup through truthful actionable messages. | CONTRACT intent; distinguish saved locally, synced and backed up; production activation and EFB gates OPEN. |
| WF13 | Review qualification expirations, recent experience and flight/duty limits, including optional projections. | ADVICE / DEFERRED candidate; no operational compliance claim; jurisdiction/operator/source/date/time and missing-history requirements first. |
| WF14 | Learn actual shipped tasks through a concise app-owned guide and richer web help. | Initial Setup Help already DEFERRED release-readiness; other help structure ADVICE; use shipped UI, verified workflows and synthetic examples only. |

## 4. Logbook Integrity — proposed evaluation rules

Classify: blocking input errors only where approved invariants demand them; review candidates for plausible anomalies; accepted exceptions with a reason; unknown/not evaluated for incomplete evidence. An anomaly is not a confirmed error. Do not label a partially entered or intentionally sparse record as invalid merely because information is missing.

Candidate checks (each needs a defined eligible record kind, input completeness, rule authority and reproducible fixture):
- Negative or contradictory supported OOOI interval, including valid midnight crossings and signed day offsets.
- Potential duplicate by contextual identity, with same route/identifier recurring sectors as false-positive controls; never merge by weak key alone.
- Recorded role/time incompatibility only under confirmed field semantics; distinguish PIC/SIC, credited and raw time. Night/IFR/instrument semantics must not be conflated.
- Aircraft type or airport data unavailable: preserve entered source value and flag unresolved mapping only when meaningful.
- Simulator vs actual-flight separation; future/positioning/standby source events cannot be assumed actual legs.
- Checkpoint/baseline mismatch or missing authority: fail closed through existing recovery contract, not generic edit.
- Field-level source conflicts: surface source/current and uncertainty, never reclassify or alter order silently.

Candidate UI (not approved): access a review list from a contextually relevant Logbook/Settings entry point after actual feature support; show record identity, rule reason, consequence, review action and permissible dismiss/exception control. No persistent alarming Home badge by default. Separate technical integrity recovery from ordinary record review.

## 5. Import and roster dependency

Reuse [roster integration handoff](market-research/roster-systems/LOGMATE_ROSTER_INTEGRATION_ENGINE_HANDOFF.md) and [readiness gates](market-research/roster-systems/IMPLEMENTATION_READINESS_20261107.md). No modification to their automation, corpus or readiness status.

Historical actuals and prospective planned schedules have different authority and lifecycle. Detect format and source, retain evidence and parser version, normalize only confirmed semantics, hold uncertain local/base/UTC, operating/positioning role, identity and duty classification. Review before any authorized canonical mutation, preserve no-write on cancel/error. Repeated snapshots must not create duplicate flights or change approved historical ordering. Batch reversal only if separately supported by authorized revision and policy; not V1 user Trash/Restore. Direct calendar transport evidence does not establish correct parsing, production promotion or schedule synchronization.

## 6. Design application

Home: retain existing composition and 3-slot contract; no new navigation or dashboard modules approved. Do not display planned totals as actuals; a prospective monthly value requires verified schedule coverage and an explicitly approved surface.
Add Flight: prioritize essential fields, predictable entry order, contextual reuse of draft values, non-destructive field visibility, discoverable save/error recovery. Do not derive actual landing or role credit solely from PF or default role.
View Logbook / Overview: shared field meanings, stable numeric and column axes, calendar period vs rolling distinction, drill-down and preserved read position. Keep ledger geometry and established projection authority.
Search: query, results, empty/error and offline are different states; late results must not replace newer queries. No results does not imply local data missing.
Settings: distinguish display configuration, calculation preferences, data transfer and storage/recovery; avoid duplicate actions and destructive ambiguity.
Tablet/EFB: adapt layout instead of enlarging mobile chrome; preserve touch/keyboard focus, standalone/offline behavior and both supported orientations per exact surface contract.

## 7. Acceptance scenarios (proposed, NOT RUN)

| Test | Scenario | Acceptance / failure |
|---|---|---|
| VT01 | Setup four paths; cancel, restart, wrong UID, restore staging | Only authorized durable terminal state completes; no mutation on cancel/wrong owner. |
| VT02 | Same-day multi-sector draft continuation | Route carry is explicit, actual times/landings/source identity not duplicated, no save before confirmation. |
| VT03 | Hide/reveal field; rename custom field | Underlying value and stable identity preserved; no aggregation drift. |
| VT04 | UTC day rollover, absent vs zero, manual correction | Exact minute outputs; no implicit timezone conversion; approved source/current distinction preserved. |
| VT05 | 7/28/90 and calendar month across boundary, baseline and FSTD | Correct eligible records; baseline exactly once in official totals, never in period activity; FSTD separate. |
| VT06 | 0/1/2/3 Home metrics, duplicate scope, reorder without drag, reopen | No duplicates; confirmed config persistence; actual values from official checkpoints. |
| VT07 | Search A→B, late A, zero/error, detail→Back | Latest query wins; correct state, preserved context and no misleading aggregate. |
| VT08 | Ambiguous import, duplicate candidate, cancel, authorized commit | Evidence retained; zero unauthorized writes; exact committed set reflected after reopen. |
| VT09 | Changed and unchanged schedule snapshots | Correct identity and candidate diff; unchanged idempotent; actual ledger unchanged without authorization. |
| VT10 | True anomaly, legitimate exception, missing data | Rule-specific results, actionable review, no automatic fix; uncertainty retained. |
| VT11 | Report vs export vs backup restore | Accurate scope, supported formats only, backup independent and exact owner/recovery receipt. |
| VT12 | Offline save, close/reopen, reconnect, conflict and failed sync | Persistence state truthful, authorized convergence only; no lost/duplicate changes. |
| VT13 | Mobile/Tablet Light/Dark, narrow/large-text, Unicode, keyboard/AT | Semantic order and value axes preserved; accessible equivalent actions; runtime and human evidence separately recorded. |
| VT14 | Help task walkthrough against exact shipped build | Every step, screenshot and stated capability matches release; no unsupported format or compliance promise. |

## 8. Priority and integration sequence

Use existing W/CMD inventory; no new Work IDs, scope promotion or start authorization.
1. Immediate design application: WF01/02/04/06 and state truth, current Home/Add Flight/Overview contracts.
2. Parallel existing engineering dependencies: WF05/07/08/11/12 and exact existing acceptance boundaries; parser research separately.
3. Candidate review: WF03/09/10; first confirm overlap with existing Work, approve scope, define schema/authority and fixtures before implementation.
4. Deferred candidate/release: WF13 only after regulatory and data-coverage validation; WF14 on actual completed release surfaces. Do not enlarge V1 simply to reach feature parity.

## 9. RELATED DOMAIN CHECK

Checked studio AGENTS, research index, global and five specialist statuses, [current application evidence map](PRODUCT_APPLICATION_EVIDENCE_MAP_20261107.md) and [integration principles](INTEGRATION_PRINCIPLES_20260919.md). Reused existing T090, C121, L112/I108, W121 and CD127 boundaries as summarized in current status/application map; individual underlying study bodies not independently reread for this synthesis. No new specialist maturity claim.
- Type: operational monospaced values/axes, Unicode fallback and actual rendering stress.
- Color: focus, invalid, pending, success, offline and recovery need independent visual/non-color meaning.
- Layout/Interaction: task flows, non-drag alternatives, reversibility only where authorized, narrow/large text and actual focus/recovery.
- Web: installed PWA offline/storage/keyboard/AT, managed physical EFB evidence remains OPEN.
- Content: object/state/action/consequence/recovery truth; English UI; preserve source language; approved copy versus suggested taxonomy.
- Cross-cutting: workload, comprehension, representative airline-pilot testing remain OPEN. Reuse rather than duplicate existing static candidate work; material new workflow/state tests only.

## 10. HANDOFFS TO OTHER SPECIALISTS

- Product owner/engineering: compare WF03/09/10/13/14 against approved inventory; authorize any new model, UI or Work separately.
- Layout/Interaction + Content: current Home unaffected; apply task/state mapping to upcoming Add Flight, Search and Overview; actual labels require review.
- Type + Color: use same synthetic fixture for numeric geometry and state meaning in all themes.
- Web: collect physical managed EFB and installed-PWA evidence with exact build provenance; no test PASS transferred from earlier snapshots.
- Parser: preserve existing source review/readiness gates; no change to hourly workflow.
- Help content: prepare own documentation structure only; publish real shipped behavior with original screenshots after release readiness.

## 11. Research boundaries

This is a first-pass workflow synthesis, not an exhaustive external help corpus audit, a code audit or a new product specification. No Figma edit, source-code write, automation modification, regulatory determination or executable test was performed. Keep research provenance separate from product/implementation deliverables; do not misrepresent attribution or remove historical evidence. Reassess on latest MASTER before implementation.