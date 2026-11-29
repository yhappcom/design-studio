# LogMate — Integrated Flight Logbook Research 03–06
2026-11-29 | CASE-STUDY SYNTHESIS / STUDIO ADVICE / NOT PRODUCT APPROVAL

## 0. Authority, evidence and reading order
Read-only product authority: [MASTER](https://github.com/yhappcom/logmate/blob/main/MASTER.md) blob ef8d3bcb3279455ac94605a9f95c03017e90d4ba; [Work inventory](https://github.com/yhappcom/logmate/blob/main/docs/operations/logmate-unified-work-inventory.md) e18d3e8165814241f0bbef1effdacd32085b9509 (46 existing Works, 8 complete / 5 in progress / 33 not started at recorded 2026-11-24 inventory; not percentage of product completion). Domain specs read: Home/statistics 55dc91044d2a43ae63fb06b1a136f213054d48a0; Import ac5b87213dda6f342be7f5b1904f0af56fa7b271; Output a759667a330feb4730170562d58239fada0fd64f; Backup 8900eb5c199a23e7b008d3c1eaf9db29fabc3e52; Sync 569b4b14a72045e6a374adc0a8558865d1955388. Blob IDs identify read content, not tested executable source commits. Older draft/history statements are interpreted through current MASTER.

Earlier studies (retained as detailed module authorities for advice, not new product specs):
- [Workflow requirements](FLIGHT_LOGBOOK_WORKFLOW_REQUIREMENTS_20261129.md) (85d096eb0931cff7882e77e21cc7cd0ad8c76852)
- [01 Flight Entry & Calculation](FLIGHT_ENTRY_CALCULATION_RESEARCH_20261129.md) (2ab1d8600fa75bd084bf5e6695c0dab829cb5376)
- [02 Data Structure & Configuration](DATA_STRUCTURE_CONFIGURATION_RESEARCH_20261129.md) (3e8fc5a68968226755f5234a1889c1ef0df8bef7)
- [Live OOOI Scanner](ACARS_OOOI_CAPTURE_RESEARCH_20261129.md) (43453c755be2d9b88c8e3cb10a69c52c539de193)
- [Roster integration handoff](market-research/roster-systems/LOGMATE_ROSTER_INTEGRATION_ENGINE_HANDOFF.md) ad943d16bc32b305b93119a53cfacad656a88a83; [readiness](market-research/roster-systems/IMPLEMENTATION_READINESS_20261107.md) and revalidation queue consulted selectively. No change to parser research statuses, source corpus or automation.

Market discovery: 217-entry public user-guide index checked; 23 relevant distinct article body sections successfully retrieved in this combined phase (6 statistics/navigation, 5 import/review, 3 sync/export/backup, 9 report/audit/editing); 5 article URLs initially failed in one retrieval method and were recovered through alternate text retrieval. Three collection URLs unavailable through primary retrieval; index available. Public app release notes reviewed, including October 2026 expansion of regional monitoring presets and import. This is targeted coverage, not full article-by-article corpus review or actual competing application operation. Detailed source links/citations in research conversation, separate from product-facing requirements; no claim of independent invention. No external screenshots, copy, UI hierarchy, assets, template source code or proprietary names included here. No private source files read in this phase. Product repo read-only; no Figma, CI, test build, production or legal/regulatory approval.

Evidence labels: CONTRACT current approved product semantics; ADVICE candidate for owner review; OPEN unverified implementation/decision; SYNTHETIC executed illustrative research only. No new Work ID or start permission.

# 03 Statistics, Search and Experience

## 3.1 Shared semantic query, separate read authorities
Use owner-scoped current canonical ledger, approved field catalog and existing checkpoint/aggregate services; share filters/field identities and typed quantities where semantics coincide. Never introduce a single generic sum that bypasses official paper totals, baseline cutoff, date or record kind. No UI-owned formulas. Query snapshots use a defined owner/data-generation/revision context and are revalidated after mutation; exact query indexes/caches and performance targets OPEN.

| Surface | Rule |
|---|---|
| Home Totals | CONTRACT: exactly 3 logical horizontal slots, 0–3 selected, Total Block + two empty initially, explicitly saved empty distinct, unique Metric+Scope. Official supported Known/Custom duration/count only; FSTD separately All Simulators. W003 O18 complete local scope only. |
| Home Activity | CONTRACT: local-current-date inclusive 7/28/90 calendar days; Flight Operational Date, Flight-only, baseline excluded. Not 168/672/2160 rolling hours. |
| Flight Hours | ADVICE: planned month as distinct schedule-derived figure when scope/coverage verified; recorded month separate, never add planned and actual without explicit overlap/exclusion contract. Numeric monthly history (6–12 months) and drilldown, preserve current Figma direction. |
| Overview Summary | CONTRACT requirements W038/039: calendar month/year/custom, 12 months + year total, default Month/Legs/Block; supported selectable typed metrics, independent FSTD option default excluded; no Home slot limit. |
| Overview Records | CONTRACT intent: canonical order, matching record set, no page renumber or baseline changes, return to original View position where possible. Field/config sharing OPEN. |
| Search | CONTRACT intent W024/025: offline personal record lookup; query/ranking/UX OPEN. |
| Reports | Separate output snapshot, scope and eligible fields, not write authority. |

Date semantics: on 2026-11-29 rolling 7/28/90 inclusive begins 2026-11-23/11-02/09-01. Calendar November begins 11-01; month and rolling 28 differ. Calendar-quarter/year and consecutive-hour intervals are distinct. Use calendar-date math for local-day queries, not device current UTC or fixed elapsed milliseconds across DST. Operational UTC clock vs record LocalDate and Simulator SessionDate separate. No baseline assigned to calendar periods, recent currency or limits. Historical cumulative context may be incomplete; do not label missing baseline as zero or certified career total. Raw/credited/FOM generic Total remains OPEN. Explicit zero duration shown 00+00, absent blank; no-flight Block period dash, existing flights all missing blank, partial entered values sum as approved. Do not claim full history from a partial scope.

## 3.2 Search UX candidate
Search by complete flight identifier, date/range, departure/arrival (including direction-specific filter), verified airport alias, aircraft type/registration, Crew and remarks; supported Custom Text search requires separate scope approval. Tokenization/case/Unicode handling must retain source value and not equate unrelated homonyms. Suggestions local and privacy-scoped; no network query requirement; no generic source upload. Exact ID and code matching vs fuzzy text should be distinguishable; no silent approximate selection or merge. Results show identity, date, route, type, Block and matched reason when useful; optional totals only over exactly matching eligible records with same query generation and explicit scope. Filtered matches count and legs count not equivalent across kinds. No permanent saved period preset in V1 (MASTER excludes). Ad hoc query/filter service can support later saved criteria only after separate approval. No new primary nav decision.
Interaction: query A then B cancels/discards late A; distinguish not searched, loading, empty, failure, locked/wrong owner and partial history. Back from detail restores query/filter/scroll; edits revalidate current results, not blind stale return. Accessible non-color state, keyboard/touch equivalents and local latency measurement.

## 3.3 Monitoring/qualification — deferred candidate, not compliance service
Functional distinction: descriptive experience/statistics (what recorded), qualification/currency (events sufficient under authority over time), flight/duty/rest limit (remaining capacity with validated rules), planned projection (forecast only). Latest market preset expansion demonstrates value of reducing rule setup, not correctness of any rule or permission to replicate rule library. Do not copy numerical regional limitations from external help into product. Each rule needs regulator/operator, jurisdiction, applicability, publication/effective version, metric, event/interval boundaries, TZ, data completeness, exceptions/credit, independent oracle, review and version migration. No green/legal-current status when historical coverage missing, unresolved approach/landings, duty gaps, planned vs actual or unverified mapping. Planned prediction uses verified roster only, labels coverage/as-of; never operational authorization, never replaces operator-approved compliance systems. Certificates/expiry reminders, saved criteria, pay, career forms deferred research; not additions to current V1. Optional structured approaches must search all eligible attempts, not one position-dependent free-text slot. Never infer actual event from scheduled entry, role or baseline.

# 04 Import, Schedule and Integrity

## 4.1 Source authority and review
Preserve manual-first, optional local import and source-specific adapter boundaries. Common Candidate/Review/Commit coordinator W016; W017 actual source adapters; W018 same setup/normal import engine. Four setup choices approved; no fake completion at pick/preview. File detection and source profile version → structural admission/resource limits → normalized typed candidates + field locator/provenance → identity/coverage/semantics checks → duplicate/conflict review → explicit selection and confirmation → atomic authorized canonical commit/receipt/checkpoint → reopen/review. Parser has no canonical write authority. Distinguish detected rows from accepted records, filtered/skipped, held, errors and exact committed count; cancel/failed save never report import completed. Batch selection, before/after and retry idempotency require approved policy; no V1 user Trash/Restore or universal undo by implication.

| Source | Authorized boundary |
|---|---|
| Company actual Excel | Validated source mappings only; review, no guessing. fltDat/fltTime, bt, at, ntTme, instTme, personal counts per Import contract; missing Ramp In may derive through shared engine; Actual alone cannot recover both endpoints. |
| CrewConnex PDF/verified TSV | Existing-record-only crew/BLH enrichment/cross-check; same-owner unique active match plus evidence review, not standalone flight creation; zero/multiple matches HOLD. Date +/-1 is candidate comparison, no auto-correction. |
| CrewConnex ICS / other schedules | Separate live roster research; planned/duty/unknown never actual ledger or automatic updates/deletes. No product scope approval yet. |
| Generic CSV/XLS/XLSX | Advanced semantic mapping to Known or stable Custom identity, explicit format/timezone/units and review. Exact exported Record ID strong, not authorization to overwrite. Unknown/ambiguous field stays unmapped. No blind arbitrary import. |
| OOOI live scan/photo | Candidate to Add/Edit draft; verified identity, explicit timezone/dayOffset, user review, actual Save separate. No full photo retention or network upload by default. |
| Internal same-UID Sync Delta | Separate authenticated operation/receipt/generation rules, not import and not external-source LWW. |

Generic actual import zero/one/many candidate match: review new/review existing/HOLD respectively subject to source contract; no silent commit. Distinguish duplicate external evidence, same operation replay, two independent manually created records and reference entity homonyms. Never collapse legitimate same-date/flight-number sectors. Current Sync contract preserves independent canonical IDs and counts each eligible record once. No silent correction or overwrite of manually retained value. Production uniqueness/matching keys and batch recovery OPEN.

## 4.2 Live schedule
Reuse H01–H10 roster handoff, not duplicate parser automation. Transport feasibility transferred from prior user/device reports: native HTTPS ICS download, 123 events, iOS and Android simulator, iOS device, source snapshot study. This combined run did not reacquire the private ICS originals, reproduce reported S1/S2/S3 changes or test actual Dart. Handoff explicitly HOLD production release, actual source/authority and classification verification; do not turn reported transport into parser acceptance. Prior source observations preserved; no false claim S1/S2/S3 independent check in this run.
Feed Client TLS, owner-scoped secret URL, normal redirect/auth safety, bounded timeout/retry/size, MIME/VCALENDAR validation, last good preservation; byte unfolding before UTF-8 decode; distinguish UTC/TZID/floating/all-day, recurring identity/version, source-specific duty/flight classification. Snapshot comparison stable source identity, changed content, coverage window movement, incomplete fetch; absence is not cancellation. Separate planned store. No token/URL in logs, PWA payload or backup by default. Direct native transport does not prove PWA CORS; owner-scoped token-free normalized schedule sync is proposal only; exact roster schema/retention/security/Sync scope OPEN. Do not add to approved canonical Sync implicitly. Planned values must not backfill recorded hours or flight duty conclusions without validated scope.
Other roster systems: market documents demonstrate CSV, PDF, spreadsheet and file-based acquisition across systems; specific deployment, format and current support need original samples and tests. File-guide staff-assisted conversion is not proof of app-local parser. Use existing tier priorities rather than adopting commercial support claims as LogMate readiness.

## 4.3 Logbook Integrity proposal (not approved new scope)
Four layers: input hard validation, source admission and mapping, repository integrity/owner/CAS/checkpoint, optional whole-logbook record review. Rule registry proposal: stable rule identity, semantic scope and severity, source authority/version, exact reason, affected record/field, remediation and review/exception decision; not schema. W008 hard-invalid calculation boundaries, W016/017 import gates and W044 technical checkpoint recovery remain independent. Whole-logbook review not a generic error popup or forced automatic fix.
| Candidate check | Treatment |
|---|---|
| Explicit negative endpoint span or >=1440 minute Block/Actual span/duration | hard invalid under existing contract; no auto rollover |
| Supplied vs derived difference >=1 minute | mismatch warning and existing confirm/retain |
| Possible duplicate | review only; no merge on weak identity |
| Missing type/time/field | unresolved when required for specific task; sparse optional data not blanket invalid |
| Seat-time/Night discrepancies | review only under verified same-scope rule, never universal PIC+SIC=Block or auto seat allocation |
| Flight/Simulator or planned/actual classification conflict | hold unsupported mapping; never silently convert |
| Unresolved reference | original preserved, no invented class/rating |
| Checkpoint or owner corruption | fail closed and approved recovery, not ordinary record correction |
Proposed Review list with status (needs review / accepted exception / resolved / not evaluated), original/current comparison, contextual action, optional reason and review version. Exceptions tied to rule and record/revision, invalidate when evidence materially changes; no permanent blanket dismissal. Do not repurpose a custom field as audit exclusion. Bulk edits/reference merges deferred until independent preview exact target set, owner/ID/CAS, impact on page/baseline/aggregates, atomic failure/recovery and approved reversal policy. No irrevocable automatic merge.

# 05 Output, Backup, Restore and Sync

## 5.1 Three distinct user intents
Report = readable presentation/printing; Export = interoperable selected or full semantic tabular data; Backup = recoverable supported whole-ledger snapshot. Report/export are not full backup. Backup does not prove cloud recovery or Sync. A generated/download-requested file is not verified saved file.
Current output W026 canonical roundtrip, W027 selected profile Excel/PDF/Print. Seven tracked profile families are research evidence, not seven implemented renderers. Confirmed logbook Standard projection and paper page policies separate from report selection. Proposed primary output default LogMate-owned generic layout; profile selection as output only; final LOGBOOK-001 OPEN. Scope date/record kinds/field identities/format shown before generate; explicit option for filtered report vs full ledger; PDF page size/portrait/landscape/repeated headers/readable columns, no unverified regulatory label/signature claim. No HTML/JS user-authored report engine or downloaded third-party scripts in V1 by implication. Typed declarative templates candidate if needed; separate trust/sandbox review.
Page Total/Previous Total/New Total follow approved continuous pages and stable anchors; active page displays Previous Total only; completed page all three; blank presentation rows not records. Filtered export/report must not masquerade as canonical page/previous/new chain; use separate labeled period totals or explicitly approved projection context. Profile-specific generic Total/PICUS/SPIC/IFR/Actual Instrument cannot be substituted by nearby values. Blank/unresolved remains blank; original recorded duration and credits separate. Do not calculate totals in renderer. Respect scope and exact source snapshot, user-authorized data sharing, PWA actual browser file/print acceptance. Professional output fidelity and rights checked separately; no copied templates, screenshots, fonts or commercial layouts.

## 5.2 Interoperability
Current Excel roundtrip direction: Logbook, Field Definitions, Instructions; stable Record ID and semantic/Custom ID, type/units, blank vs zero and full Unicode. Exact workbook schema OPEN. Version/typed mapping, no display-name-only identity or guessed field. No auto-import summary rows, formulas/cached results or hidden rows as facts without profile validation. Export must distinguish raw/current and derived values where approved; roundtrip never rewrites IDs/revisions without review, no duplicate commits. Escape spreadsheet formula-injection strings safely, preserve legitimate user text and verify reimport semantics. CSV/TSV interchange candidate per supported scope; no unsupported migration claim.

## 5.3 Backup and Restore
Current W013 IN PROGRESS / CONDITIONAL; W012 bounded B1 fresh-destination proof complete; W014 transfer, W015 scope/decision, W046 Native conditional writer open. Existing .lbk exact supported registry/digest, UID, schema, snapshot, canonical values/revisions/history/config/baseline/anchors/pending/receipts/coverage per actual supported format; no invented attachments/certificates or raw company source. Manual Backup supported product direction all platforms. Native automatic backup only after successful automatic or Manual Sync, ledger changed since last successful backup, authorized destination and other approved conditions. PWA manual-only backup. Backup-relevant dirty predicate, persistent permissions/provider durability, file publication and physical EFB remain OPEN. User chooses destination, warn of unencrypted personal data per current contract; do not overwrite last good backup until verified new save where adapter can enforce, independent cancel/request/failure/save states. No promise of generic file provider atomicity. No new mandatory cloud full snapshot service.
Restore: user chooses file, verify owner/digest/schema/coverage, preview replacement and risk to pending changes, staging and atomic activation per approved contract, preserve old ledger before verified replacement. No auto merge or destructive operation on pick/preview/cancel. Initial recovery on new/lost device is distinct from intentional global Restore replacement; matching UID/generation and actual snapshot/delta coverage required. Event/manifest/receipt metadata does not deliver bytes. Offline restore only under approved owner/recovery conditions. Internal same-ID Flight restore is not V1 user Trash/Restore. No product acceptance from synthetic or old SHA. W013/031 storage/activation and W034 actual physical device acceptance remain separate.

## 5.4 Sync
Current MASTER approves automatic bidirectional Delta on supported Native and running PWA + explicit Manual Sync (2026-11-05), not old Manual-only. Local-first established unlocked owner, no OS-suspended guarantee. Successful user-initiated authenticated Manual Sync contact alone updates lastSyncAt, not background/automatic/Head/backup. UI differentiate Saved locally / pending / syncing / review / failed / synced as verified authority; download or server receipt not necessarily local Apply. No misleading live progress or time. Existing approved Sync contract: general Record UTC LWW with OperationId tie; Owner/Generation before exchange, immutable revision/operation, exact idempotency, contiguous cursor only after durable handling, ACK unknown retry same ID, tombstone/history and conflict retention; config and structure independent revisions/Review, no generic record LWW for settings. Restore event requires explicit replacement and actual snapshot, no cross-generation upload/apply; preserve old pending data. No automatic source overwrite, no ordinary Delta ad popup. Production Sync not implemented. W020–023, W042, W031/034/036 retain separate acceptance. Native and PWA must show comparable truthful state despite different lifecycle. EFB browser eviction, quota, actual process restart, permission/MDM and no internet not solved by Sync; manual local/approved external file recovery required. New roster/scan data classes not automatically synced.

# 06 Integrated product application and originality gate

## 6.1 Decisions by user task
| Task | Disposition |
|---|---|
| Initial use | Existing four setup paths; no mandatory configuration or competitor layout picker. W045 integration + W035 real shipped Help/Preview. |
| Record flight | Existing manual-first Add/Edit, W008 calculation-state closure, independent FSTD W009, field/references W010/011. Proposed repeated-sector draft and role preferences reviewed separately. |
| Rapid actual time entry | Live OOOI Scanner candidate: foreground user-initiated camera, stable candidate auto-stop, no still file by default, manual fallback, Native iOS/Android + EFB PWA. Device camera availability owner-reported, PWA origin/offline and OCR precision NOT VERIFIED. |
| Daily Home | Preserve current 3 slots, Recent, Activity, current design direction; planned/monthly history contingent on approved roster/data availability. Do not add monitoring tab or redesign based on external app. |
| Retrieve/analyze | W024/025 Search + W038/039 Overview; common filters with separate authorities, no premature saved groups. |
| Transfer and validate | W016–018 local candidate review and existing parser track, optional integrity review candidate, no silent writes. |
| Reports and migration | W026/027, own presentation, verified schema and file/reimport semantics. |
| Data safety | W013–015, W020–023, W042, W044, W046 + platform acceptance. |
| Future qualification/monitoring | authority-versioned model and representative-pilot validation before consideration; deferred, no compliance claim. |

Current fixed design/product constraints win: English authored UI; Unicode source/remark; existing time-format contract (HH+MM min two hour digits, no thousands comma) unless owner explicitly revises; Paper Logbook First; mobile/tablet adaptive not scaled mobile; no new nav/brand/theme/Figma approval. Distinguish existing requirements from feature candidates. No Work counts/status changes; official inventory remains sole authority. Current 2026-11-07 studio map historical three-path and Manual-only statements superseded by current MASTER as already recorded. No attempt to remove source/historical evidence.

## 6.2 Proposed priorities (not Work start order)
A: Apply existing contracts to in-progress Home/next Add Flight UI; keep current navigation, precise numeric axes, clear source/recorded/planned distinctions. Continue existing approved development sequencing.
B: Reuse existing Search/Overview, reference and import Works. Parallel isolated scanner feasibility and roster transport/parser tests only after approval; no new Work ID. Document user workflow verification before visual finalization.
C: Complete output, backup/restore, sync and real managed EFB acceptance under existing Work gates; these data-safety features are foundational, not optional marketing extras. No reorder of approved Work dependencies.
D: Candidate review repeated entry, integrity review, saved filters, qualification/limits, advanced report builder. Only after scope and evidence; do not expand V1 by feature parity.

## 6.3 Research validation (26/26 executed toy cases, not product)
Reproducible model: local date supplied as ISO date; Gregorian date-label arithmetic via UTC midnight solely as synthetic date representation (not production timezone conversion). Rolling includes today and previous N−1 dates. Filter Flight only; count each eligible row; sum present integer minutes, null when no present. Baseline added once to illustrative cumulative result. Candidate router checks owner/coverage/semantics, then nonactual stays roster-only, CrewConnex existing-record-only vs generic actual 0/1/many. No writes in model by construction. Inputs below synthetic.
Fixture today 2026-11-29: a Flight Nov02 60, b Flight Nov29 95, c Flight Nov01 20, d Flight Nov29 absent, e Simulator Nov29 120, f planned Nov29 180, g Flight Nov30 80, h Flight Nov29 0. 28-day eligible a,b,d,h -> 4 legs, 155 minutes.
| Check | Expected = observed |
|---|---|
| 7 / 28 / 90 start (3) | Nov23 / Nov02 / Sep01 |
| rolling start included, prior day excluded, today included, future excluded (4) | true/false/true/false |
| leap day and year boundary (2) | 2024-02-29 / 2025-12-31 |
| Activity eligible (1) | 4 / 155 |
| empty / missing / zero (3) | 0/null, 1/null, 1/0 |
| cumulative / allocation (2) | 90155 min on illustrative baseline 1500h; 200h unallocated of 1500−900−400 |
| foreign owner / coverage absent / ambiguous semantics (3) | HOLD each |
| planned / duty (2) | ROSTER_ONLY each |
| CrewConnex zero/one/many match (3) | HOLD / REVIEW_EVIDENCE_ONLY / HOLD |
| generic actual zero/one/many (3) | REVIEW_NEW / REVIEW_EXISTING / HOLD |
26 checks, 26 matched. No actual data, no parser correctness, production Dart, local DB, timezone/MDM/AT, concurrency, sync/backup or device PASS. Earlier 24/24 calculation oracle is separate evidence; do not combine into product score.

## 6.4 Proposed cross-surface acceptance (NOT RUN)
I01 7/28/90 vs calendar month, DST/leap/year boundary, future excluded.
I02 absent vs zero/no Flight, partial entered, FSTD separate, no baseline period allocation.
I03 Home 0–3 slots, stable scope/field ID, duplicate reject, reopen/config sync when supported.
I04 Overview monthly → Records → original View location; no page mutation; exact totals.
I05 Search A/B race, offline, empty/error, owner change, detail edit and Back.
I06 Qualification with insufficient history, planned events or unresolved authority → unknown, no compliant claim.
I07 Import malformed file, hidden/formula row, duplicate source, unsupported units/timezone → hold, no write.
I08 same-owner unique vs zero/many CrewConnex candidate → evidence only/hold, current record unchanged.
I09 generic actual candidate new/update/skip, cancel, commit failure, exact retry/receipt/reopen.
I10 repeated ICS same/changed/coverage-shift/partial/failed → preserve last good; no automatic actual write or deletion.
I11 OOOI stable live capture / wrong glyph / glare / prior message / missing asset / cancel; explicit review, no photo/ledger write by default.
I12 record anomaly true/legitimate exception/missing context, rule revision and record edit invalidate outdated review.
I13 report vs canonical page, output subset, field mapping, page-size/Unicode; no misleading totals or source substitution.
I14 Excel semantic-ID roundtrip, rename/hide and explicit blank/zero, unsupported type hold; no duplicate operation.
I15 backup request/cancel/provider fail/verified save/readback; previous last-good preserved under supported adapter.
I16 correct/incorrect UID, corrupted/unsupported snapshot, pending old changes, cancel/activation crash and reopen, preserve old active.
I17 manual vs automatic Sync, zero delta, ACK loss and idempotent replay, cursor gap/owner or generation mismatch; truthful status.
I18 concurrent config conflict, retired Custom ID, offline restart; no record LWW fallback.
I19 Native/installed PWA actual offline/restart, quota/eviction, approved managed EFB camera/permission/worker/cache; device test required.
I20 exact shipped build help and original screenshots, English clarity, keyboard/AT and representative-pilot task accuracy; no mock advertised.

## 6.5 Originality and evidence gate
This document defines user tasks, semantic constraints, outcomes and validation, not copied implementation. Keep competitor names/marks, feature-specific nomenclature, screens, explanatory text, copied templates/code and third-party assets out of LogMate design/development material. Preserve conventional aviation terms and existing approved LogMate labels. Keep external evidence attribution separate; do not erase existing research history or disguise copied material. Text-term scan of newly authored integration doc plus prior module docs and index required; does not prove visual independence or legal clearance. Final Figma comparison/design authoring, original help screenshots, source licensing review, human/user comprehension and exact-build runtime remain OPEN. No claim of exhaustive 217 body coverage.

## 6.6 RELATED DOMAIN CHECK / HANDOFFS
Reuse preceding research's AGENTS, specialist status and application map; current synthesis checked current product contracts, previous modules and roster handoff, not full individual specialist-study reread. Type: operational mono axes, no semantic truncation, Unicode fallback; Color: separate focus/invalid/mismatch/pending/offline/success, no color-only status; Layout/Interaction: reflow/dense ledger, direct query/return, explicit import/restore confirmation, no hidden mutation; Content: state/authority/recovery truthful English; Web: actual managed EFB installed/offline/storage/cache/permission lifecycle. Representative pilot usability and AT remain OPEN.
Engineering: existing inventory mapping and I01–I20, no start permission. Design: current Home unchanged; use latest actual data contract for Activity/Overview/Search and scan candidate; no new template approval. Roster: reuse source-only and live-feed handoff, no schedule change. Web/help: W035 release-readiness, publish only real supported workflow. Owner: scope review for new optional candidates separately. 
